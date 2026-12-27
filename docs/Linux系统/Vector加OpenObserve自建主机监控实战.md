# Vector + OpenObserve 自建主机监控实战：从踩坑到交付

给家里的工作站搭了一套主机监控：温度、电压、GPU、功耗、网络、内存、磁盘、风扇，全部长期采集可查历史，带 Web 仪表盘。技术栈是 **Vector（采集）+ OpenObserve（存储/可视化）**，全 Rust 血统。这篇记录完整部署过程和一路踩的坑。

## 一、为什么选这套

需求很明确：

- 采集硬件传感器（主板 NCT6797 的电压/温度/风扇）、GPU（nvidia-smi）、系统指标
- 长期保存，随时回看历史曲线
- 最好自带 Web UI，不想再搭 Grafana

对比过的方案：

| 方案 | 优点 | 弃用原因 |
|---|---|---|
| Prometheus + Grafana + node_exporter | 生态成熟 | 组件多，Grafana 配置繁琐 |
| Zabbix | 一体化 | 重型，部署维护成本高 |
| **Vector + OpenObserve** | 全 Rust、单二进制、自带 UI 和告警 | 文档少，踩坑只能翻源码 |

最终选后者：Vector 是 Datadog 开源的高性能采集管道，OpenObserve 自带指标图表、日志检索和 Web UI，一体化程度最高。

## 二、架构

```
Vector (systemd, 10s 采集周期)
  ├─ exec: sensors -j          → 温度/电压/风扇
  ├─ exec: nvidia-smi          → GPU 温度/功耗/利用率
  ├─ exec: /proc/net/dev       → 网卡流量
  ├─ exec: 进程/线程统计脚本    → 进程数/线程数
  ├─ host_metrics              → CPU/内存/磁盘/负载（原生）
  └─ journald                 → err 级系统日志
        ↓ prometheus_remote_write / http json
OpenObserve (docker, :5080)
  → 指标页点选 / PromQL / SQL / 仪表盘
```

开机自启：Vector 用 systemd（`Restart=always`），OpenObserve 用 docker（`restart: unless-stopped`）。

## 三、踩坑全记录

### 坑 1：Vector 0.43 的 exec source 字段名全变了

按老教程写 `commands:`、`interval:`、`shell: none`，全部报错。0.43 的正确写法：

```yaml
sources:
  hardware_sensors:
    type: exec
    mode: scheduled
    scheduled:
      exec_interval_secs: 10
    command: ["/usr/bin/sensors", "-j"]   # 注意是数组
```

**教训**：大版本升级后字段名可能重构，`vector generate-schema` 命令可以直接生成当前版本的完整 JSON Schema，比查旧文档靠谱。

### 坑 2：VRL 语法的一连串暴打

Vector 的转换语言 VRL 限制很多，这次全撞了一遍：

- **`obj["带连字符的键"]` 不支持**：`parsed["k10temp-pci-00c3"]` 直接语法错误，要用 `get!(parsed, ["k10temp-pci-00c3"])`
- **`map[动态键] = 值` 不支持**：动态键赋值要用 `set!(metrics, [key], value)`
- **`find!`/`to_int!` 等不可失败函数不能加 `!`**：加了报 E620，去掉 `!` 用可失败版本再配 `?? 默认值`
- **`parse_json(x)` 不带 `!` 时报 E103**（fallible 赋值未处理），带 `!` 又可能静默丢事件

### 坑 3：remap 不能输出数组（最大的坑）

想把一条传感器事件拆成十几条指标，写了 `. = events`（数组），结果事件被**静默丢弃**，无报错、无输出、validate 也通过。

排查了半天，最后确认：**Vector 0.43 的 remap 期望输出单个对象事件，`. = [数组]` 不生效**。

**解决**：换包装脚本思路——用 Python 把 `sensors -j` 转成单条 JSON（所有字段平铺），Vector 配 `decoding.codec: json` 直接解析，不用 remap 拆数组。

### 坑 4：exec 指标进不了 Prometheus 指标流

传感器指标怎么都进不了 OpenObserve 的指标页，只能以 JSON 形式塞在日志流里用 SQL 查。一度以为是无解的死局。

**正解是 `log_to_metric` transform**：把日志事件的字段转成 metric 事件（gauge/counter），然后就能走 `prometheus_remote_write` 生成独立指标流：

```yaml
transforms:
  sensors_to_metric:
    type: log_to_metric
    inputs: [hardware_sensors]
    metrics:
      - { type: gauge, field: cpu_temperature, name: cpu_temperature, namespace: hw }
      # ... 每个字段一条
```

注意：`log_to_metric` 遇到**事件中不存在的字段会丢弃整个事件**——如果配置里多写了一个字段名，所有事件都没了，排查时先看这个。

### 坑 5：中文指标名在 Prometheus 通道被丢

试过中文指标名（"CPU温度"），http JSON 通道能存，但 prometheus_remote_write 通道直接丢弃（Prometheus 指标名规范要求 `[a-zA-Z_:][a-zA-Z0-9_:]*`）。

**最终方案**：指标名用英文（`hw_cpu_temperature`），中文放在**图表标题和标签**里弥补可读性。这也是生态惯例，PromQL 查询兼容性最好。

### 坑 6：OpenObserve 密码改不动

详见另一篇《OpenObserve 修改密码踩坑记》。简说：密码存 SQLite，环境变量只管首次初始化；改密码走 API 或 Web UI（设置 → IAM → 用户）；含 `$`/`%` 的密码要用 systemd EnvironmentFile，别写在 unit 文件里。

### 坑 7：仪表盘 panel JSON 结构

用 API 建仪表盘时，OpenObserve v1.3.0 的 panel 结构试错了好久：

- `query_type: "promql"` 要放在 **query 的 `config` 里**，不是 query 顶层，也不是 panel 顶层（两处都放最稳）
- 更新仪表盘要带 **hash**（乐观锁），hash 从 GET 单个仪表盘的响应取，列表接口里没有
- 最可靠的模板来源：**clone 源码看 `src/config/src/meta/dashboards/v8/mod.rs`**，里面有反序列化测试用例就是现成的 JSON 模板

### 坑 8：进程指标序列爆炸

host_metrics 的 process 采集器对**每个进程**都生成序列，730 个进程产生近 8000 条时间序列，图表直接"加载数据错误"。

**解决**：图表查询用 `topk(10, host_process_cpu_usage)` 只看前 10，或给采集器加 includes 过滤。

### 坑 9：OpenObserve 内存限额与硬下限冲突

想给容器限 500M 内存，结果直接 panic：

```
invalid memory budget: each datafusion_pool gets 48.70 MB, below the 256.00 MB minimum
```

OpenObserve v1.3.0 的 DataFusion 查询池有 **256MB 硬下限**（源码 `MIN_POOL_SIZE`），预算 = 节点内存 × `ZO_MEMORY_BUDGET_PERCENT`。500M 容器怎么分都不够。

**最终**：`mem_limit: 1g` + `ZO_MEMORY_BUDGET_PERCENT=80`，实际运行约 600MB。调低限额前记得算：`限额 × 预算% × datafusion比例 ≥ 256MB`。

### 坑 10：查询 API 的"Organization not found"

OpenObserve 的 `_search` 端点时不时报 org not found，但 `/streams` 又正常。这是它的已知怪癖，重启容器或稍后重试通常能好；SQL 查询走 `/api/default/_search` + `{"query":{"sql":"..."}}` 格式最稳。

## 四、最终成果

- **71 个指标流**：26 个 `hw_*` 硬件指标（自建）+ 45 个 `host_*` 系统指标（原生）
- **8 个仪表盘**：温度/电压/功耗/网络/内存/磁盘/风扇/进程与Swap，中文标题
- **12V/5V 电压**：通过 `/etc/sensors.d/` 配置 NCT6797 分压公式（in4×12、in1×5）换算
- **CMOS 电池监控**：in8 通道 3.2V，低于 2.8V 提醒换 CR2032
- **日志**：journald err 级自动入库

## 五、经验总结

1. **文档滞后于版本**：Vector/OpenObserve 迭代快，网上教程经常对应旧版本。`vector generate-schema`、clone 源码看结构定义，比搜索靠谱
2. **静默失败最可怕**：remap 丢数组、log_to_metric 丢事件、中文指标名被丢——都是无报错的静默丢弃，排查时用 console sink 逐段看数据流
3. **硬下限要提前查**：OpenObserve 的 256MB 池下限、8 位密码强度要求，这类约束不查源码根本不知道
4. **指标命名守规范**：英文蛇形命名 + 中文展示层，是时序监控的最优解
5. **topk 是图表救命药**：高基数指标别直接画全量

整套配置已存档，部署文档含完整目录结构、服务管理命令和故障排查指南。