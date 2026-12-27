# OpenObserve 改密码踩坑记：环境变量不管用，特殊字符还坑了 systemd

给本机监控系统（Vector + OpenObserve）改密码，本来以为是最简单的事，结果连踩三个坑。记录一下，避免后人再踩。

## 背景

架构：Vector 采集主机指标 → 推送到 OpenObserve（docker 部署）→ Web UI 看图。

初始部署时密码写在两个地方：

- `docker-compose.yml` 的 `ZO_ROOT_USER_PASSWORD`
- Vector 的 systemd 服务环境变量 `OO_PASS`

后来想换成强密码，就开始了踩坑之旅。

## 坑一：改了环境变量，密码却不变

第一反应当然是改 `ZO_ROOT_USER_PASSWORD`，重建容器。结果新密码 401，旧密码还能登录。

**原因**：OpenObserve 的用户密码存在 SQLite 元数据库里（`data/db/metadata.sqlite`），**环境变量只在首次初始化时生效**。容器建好之后，密码的"事实来源"就是数据库，环境变量成了摆设。

这其实符合很多软件的惯例（首次初始化 vs 后续启动），但文档里没写清楚，很容易踩。

**正确改法**（三选一）：

1. Web UI：设置 → IAM → 用户 → 点自己账号 → 勾选 Change Password
2. API：`PUT /api/default/users/{email}`，body 带 `old_password` + `new_password`
3. 暴力法：删掉 metadata.sqlite 重启，按新环境变量重新初始化

我用的是 API 方式：

```bash
curl -u "admin@local.com:<旧密码>" -X PUT \
  "http://127.0.0.1:5080/api/default/users/admin@local.com" \
  -H "Content-Type: application/json" \
  -d '{"old_password":"<旧密码>","new_password":"<新密码>"}'
```

## 坑二：密码里的 `$` 和 `%` 被 systemd 吃了

API 改完密码后，Vector 开始报 `Missing environment variable: OO_PASS`——服务文件里明明写了。

```ini
Environment=OO_PASS=W9o%Fc@bt$vH31$uk^NG
```

**原因**：systemd 的 `Environment=` 指令会对值做特殊处理：

- `$v`、`$uk` 被当成**变量引用**展开（未定义 → 空）
- `%` 在 unit 文件里是**实例说明符**

所以密码里的特殊字符被悄悄改写，Vector 拿到的根本不是原密码。

**解决**：改用 `EnvironmentFile`，文件内容不做变量展开，原样读取：

```ini
# /etc/vector-monitor.env
OO_USER=admin@local.com
OO_PASS=W9o%Fc@bt$vH31$uk^NG
```

```ini
# vector.service
EnvironmentFile=/etc/vector-monitor.env
```

`daemon-reload` + 重启后一切正常。

> 教训：凡是密码/密钥含 `$`、`%`、空格等字符，**一律用 EnvironmentFile**，别直接写在 unit 文件里。shell 里同理——测试密码时记得用单引号或原始字符串，不然 `$v` 又被 shell 展开一次。

## 坑三：改完密码 Vector 401

OpenObserve 密码改了，但 Vector 还在用旧密码推送，全部 401 丢数据。

**解决**：密码改动要**三处同步**：

1. OpenObserve 数据库（API 或 Web UI 改）
2. `/etc/vector-monitor.env`（Vector 读取）
3. `docker-compose.yml`（将来重建容器时初始化用）

改完重启 Vector：`sudo systemctl restart vector`。

## Web UI 改密码入口在哪

找了一圈"个人设置"没有改密码选项，其实藏在：

**设置（齿轮图标）→ IAM → 用户 → 点击自己的账号行 → 勾选 Change Password**

注意是管理侧的用户列表，不是个人头像菜单。需要管理员角色才能看到。

## 经验总结

1. **密码的事实来源是数据库**，环境变量只管首次初始化——改密码走 UI/API，别指望改环境变量
2. **特殊字符密码用 EnvironmentFile**，躲开 systemd 和 shell 的双重展开
3. **多处引用密码就要多处同步**，改完记得重启依赖方（Vector）
4. 排查"配置不生效"类问题，**看源码最快**——这次翻 OpenObserve 的 `users.rs` 和 systemd 文档，比盲试快得多

## 附：验证清单

```bash
# 1. 新密码能登录
curl -u "admin@local.com:<新密码>" http://127.0.0.1:5080/api/default/streams

# 2. Vector 无 401
journalctl -u vector -n 20 | grep -i 401   # 应无输出

# 3. 数据持续入库
# Web UI 指标页看最新时间戳是否在走
```