# SearXNG MCP 修复实录：从连接失败到引擎熔断的三层排查

## 1. 问题背景

Claude Code 配置了一个本地 SearXNG MCP 服务（`mcp-searxng`），用于替代不可用的 Web Search 工具。架构如下：

```
Claude Code (MCP stdio)
    └── mcp-searxng (uv tool 安装, httpx 客户端)
            └── http://127.0.0.1:37891 (Docker: searxng/searxng:latest)
                    ├── redis (熔断/限流状态)
                    └── mihomo 代理容器 (出口)
```

Docker Compose 部署在本地数据盘的 `DOCKER_DEPLOY/searxng-docker-compose/` 目录下，三个容器（searxng、redis、mihomo 代理）常驻运行。

但在 Claude Code 里调用 `mcp__searxng__search` 时，始终返回错误，搜索功能完全不可用。

## 2. 第一层：MCP 配置本身（排除）

先确认 MCP 配置没有问题：

```bash
# ~/.claude.json
"searxng": {
  "command": "mcp-searxng",
  "env": { "SEARXNG_URL": "http://127.0.0.1:37891" }
}
```

逐项验证：

| 检查项 | 结果 |
| --- | --- |
| 容器状态 | `docker ps` 三容器均 Up |
| 端口连通 | `curl http://127.0.0.1:37891/search?q=test&format=json` 返回 200 |
| json 格式 | settings.yml 中 `search.formats` 已含 `json` |
| MCP 进程 | `ps aux` 可见 mcp-searxng 进程，`SEARXNG_URL` 环境变量正确 |

手动走一遍 MCP stdio 协议（initialize → notifications/initialized → tools/call），拿到真实报错：

```
Tool search failed with error: All connection attempts failed
```

以及稍后的另一个错误：

```
1 validation error for Response
number_of_results
  Field required [type=missing, input_value={'query': '...', ...}]
```

两个错误指向两个不同的问题。

## 3. 第二层：mcp-searxng 包的兼容性 bug

### 3.1 number_of_results 字段缺失

查看包的源码（uv 工具安装目录下 `mcp_searxng/search.py`），其 pydantic 响应模型要求 `number_of_results` 必填：

```python
class Response(BaseModel):
    query: str
    number_of_results: int   # 必填
    results: list[SearchResult]
    infoboxes: list[Infobox]
```

而实测当前版本 SearXNG（2026.12.16）的 json 输出里**根本没有这个字段**：

```bash
curl -s "http://127.0.0.1:37891/search?q=test&format=json" | python3 -c \
  "import json,sys; print(sorted(json.load(sys.stdin).keys()))"
# ['answers', 'corrections', 'infoboxes', 'query', 'results', 'suggestions', 'unresponsive_engines']
```

SearXNG 上游把 `number_of_results` 移除了，但 mcp-searxng 没跟上，导致每次响应解析必然抛 `Field required` 异常。

**修复**：把字段改为带默认值的可选字段：

```python
class Response(BaseModel):
    query: str
    number_of_results: int = 0   # 改为可选
    results: list[SearchResult]
    infoboxes: list[Infobox]
```

### 3.2 "No results found" 误报

修完字段后又不报错了，但输出里经常出现 `No results found` 和实际结果并存的诡异文本。原因在源码：

```python
if data.number_of_results == 0:
    text += "No results found"
```

由于 `number_of_results` 现在恒为默认值 0，这个判断永远为真。改为按实际结果列表判断：

```python
if not data.results:
    text += "No results found"
```

### 3.3 连接失败的偶发性

最初的 `All connection attempts failed` 是偶发的（httpx 走系统代理 `127.0.0.1:20003`，代理短暂不可达时报错），重试即恢复，不需要改代码。

> 提示：直接改 uv tool 安装的 site-packages 是权宜之计，`uv tool upgrade mcp-searxng` 会覆盖掉，升级后需重新打补丁。

## 4. 第三层：SearXNG 引擎全员哑火

MCP 层修通后，搜索能返回了，但结果永远是 0 条，`unresponsive_engines` 里挂着：

```json
[["duckduckgo", "Suspended: access denied"],
 ["google cse", "Suspended: too many requests"]]
```

### 4.1 排查过程

1. **容器直连搜索引擎**：在容器内直接请求 google/bing/duckduckgo，全部 200，说明 mihomo 代理出口没问题；
2. **查引擎启用状态**：用容器内 venv 加载 settings，发现 123 个"启用"引擎里，**主流网页引擎 google、bing、brave、qwant 全部是 disabled**，真正干活的只剩 duckduckgo、sepiasearch 等少数；
3. **duckduckgo 熔断**：duckduckgo 对 POST 请求返回 403（反爬），触发 SearXNG 的熔断机制（suspended 180 秒），期间搜索直接 0.0s 返回空。

结论：配置被改过（或镜像默认值如此），主流引擎被禁用，唯一稳定的引擎又被 403 熔断，形成"永远 0 结果"的死局。

### 4.2 修复：settings.yml 显式启用主流引擎

```yaml
# 显式启用主流网页搜索引擎（默认配置里它们被禁用了，只剩 duckduckgo 且经常被 403 熔断）
engines:
  - name: google
    engine: google
    shortcut: go
    disabled: false
  - name: bing
    engine: bing
    shortcut: bi
    disabled: false
  - name: brave
    engine: brave
    shortcut: br
    disabled: false
  - name: qwant
    engine: qwant
    shortcut: qw
    disabled: false
```

同时加了 `search.language: 'zh-CN'`，并重启容器清掉卡死的熔断状态：

```bash
docker restart searxng-app
```

重启后立刻恢复：一次搜索返回 36 条结果。

### 4.3 一个坑：挂载文件属主是 uid 977

settings.yml 位于跨系统挂载的数据盘目录，文件属主是 `977:977`（与当前用户不一致，跨系统挂载的典型现象），直接写会报 `EACCES: permission denied`。解决方式：

```bash
sudo cp settings_new.yml <compose目录>/searxng/settings.yml
sudo chown 977:977 <compose目录>/searxng/settings.yml
```

## 5. 端到端验证

手动模拟 MCP 协议调用：

```bash
{ printf '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{...}}\n'; sleep 1
  printf '{"jsonrpc":"2.0","method":"notifications/initialized"}\n'; sleep 1
  printf '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"search","arguments":{"query":"android 前台服务 保活"}}}\n'
  sleep 10; } | mcp-searxng
```

返回正常结果（含 CSDN 的 Android 前台服务保活文章），整条链路打通。

> 注意：修复后需要**重启 Claude Code 会话**，旧的 MCP 连接才会重建。

## 6. 经验总结

1. **MCP 报错要手动复现**：`initialize` → `tools/call` 手动走一遍 stdio 协议，比猜测有效得多，本次两个真实错误都是这么挖出来的；
2. **客户端包与上游 API 的字段漂移**是常见坑：SearXNG 移除 `number_of_results` 后，pydantic 必填校验直接炸；给外部 API 建模时字段尽量给默认值；
3. **SearXNG 引擎熔断会伪装成"搜索没结果"**：0.0s 返回 + `unresponsive_engines` 列表是典型特征，重启容器可清熔断，但根因往往在引擎配置；
4. **`use_default_settings: true` 不等于"默认全启用"**：实际生效的是镜像内置的 settings.yml，google/bing 被禁用就是内置默认，务必用 `/config` 或容器内 venv 核对 `disabled` 字段；
5. **跨系统挂载目录的文件属主问题**：uid 不匹配时编辑器写入直接 EACCES，用 sudo + chown 回属主即可。