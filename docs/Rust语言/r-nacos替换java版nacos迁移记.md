# r-nacos替换java版nacos迁移记

最近把本地 docker 部署的 Java 版 nacos 替换成了 Rust 实现的 [r-nacos](https://github.com/nacos-group/r-nacos)，过程比想象中顺利，但踩了几个文档里不会写的坑，记录如下。

## 一、为什么换

Java 版 nacos 单机 standalone 模式也要吃 1GB 以上的 JVM 内存，对一个开发测试环境来说太重了。r-nacos 是 nacos-group 下的 Rust 实现，官方宣称完全兼容 nacos 的客户端协议（1.x http OpenAPI + 2.x/3.x grpc），实际跑下来：

- **内存占用从 1GB+ 降到 8MB 左右**，CPU 占用 0.2% 以下
- 启动秒级完成，不再有 JVM 预热过程
- 不依赖 JDK，镜像基于 debian-slim

对开发测试环境来说，这些收益是实打实的。

## 二、迁移思路

旧 nacos 用的是内嵌 derby 数据库，r-nacos 用的是自带的 raft 文件数据库（`nacos_db` 目录），两者数据格式完全不通用，所以不能直接拷数据目录，只能走"导出→导入"。

r-nacos 官方提供了迁移工具链，藏在二进制的子命令里：

```shell
rnacos openapi-to-data <旧nacos地址:端口> <中间数据文件>   # 从旧 nacos 导出
rnacos data-to-sqlite <中间数据文件> <sqlite文件>          # 中间文件转 sqlite
rnacos mysql-to-data <mysql uri> <中间数据文件>            # 从 mysql 版 nacos 导出
```

我的流程：

1. 停掉旧 nacos，临时用 18848 端口拉起一个旧容器（挂原数据目录）
2. 用 `openapi-to-data` 从旧 nacos 导出中间文件 `mid.data`
3. 通过 r-nacos 的 HTTP 接口导入：

```shell
curl -X POST 'http://127.0.0.1:8848/rnacos/api/console/transfer/import' \
  -H 'import-config: 1' -H 'import-user: 1' -H 'import-cache: 1' -H 'import-naming: 1' \
  -F 'file=@mid.data;filename=mid.data'
```

导入日志显示 `transfer import finished,count:102,ignore:0`，随后逐条 MD5 比对了全部 99 条配置，0 差异。

## 三、踩坑记录

### 坑1：v1 接口的 tenant 参数被忽略

一开始想省事，直接用 v1 OpenAPI 逐条查询旧 nacos 的配置再 POST 导入 r-nacos。结果发现 r-nacos 的部分 v1 接口**忽略 `tenant` 参数**，所有配置全灌进了 public 命名空间，命名空间直接丢了。

正确做法就是上面说的官方工具链：`openapi-to-data` 导出的中间文件是按表名+tenant 组织的二进制格式，`transfer/import` 导入时能完整保留命名空间。

### 坑2：控制台 API 路由被 SPA 兜底路由吞掉

调用 `POST /rnacos/api/console/transfer/import` 一直返回 405，GET 同一个路径返回的却是控制台的 HTML 页面。

翻了源码才搞清楚：r-nacos 默认（鉴权模式）下会注册 `/rnacos/{_:.*}` 的 SPA 兜底路由，把所有未匹配的 GET 都交给前端页面处理，而控制台 API 路由 `/rnacos/api/console/**` 只在**无鉴权控制台开启时**才注册。解决办法是在 docker-compose 里加一个环境变量：

```yaml
environment:
  - RNACOS_ENABLE_NO_AUTH_CONSOLE=true
```

副作用是老控制台（8848 端口）不需要登录就能访问，开发环境无所谓。

### 坑3：端口冲突后容器"假启动"

第一次 `docker compose up -d` 因为 8848 被旧 nacos 占用而失败，但容器已经以"无端口绑定"的状态创建了。停掉旧 nacos 后再 `up -d`，docker 看到同名容器存在就直接启动，**不会重新绑定端口**，结果容器起来了但宿主机访问不通。

`docker compose up -d --force-recreate` 重建一次就好。

### 坑4：旧版 v2.2.1 没有配置导出接口

习惯性地想调 `/nacos/v1/cs/configs/export` 导出 zip，结果 404——这个接口是 nacos 2.3+ 才有的。2.2.1 只能靠分页查询接口逐条拉，或者像上面那样用官方工具。

另外 v1 查询接口用 `search=accurate` 但不带 `dataId` 会直接报 500，列表查询要用 `search=blur` 并把 `dataId`、`group` 留空。

### 坑5：临时容器忘了 AUTH 环境变量

临时拉起的旧 nacos 容器启动即崩，报 `Could not resolve placeholder 'NACOS_AUTH_IDENTITY_KEY'`。nacos 2.2.x 镜像必须显式提供 `NACOS_AUTH_IDENTITY_KEY`、`NACOS_AUTH_IDENTITY_VALUE`、`NACOS_AUTH_TOKEN` 三个环境变量，compose 文件里原有配置不能省。

### 坑6：迁移后所有配置的格式都变成了 text

迁移完成打开控制台一看，全部 99 条配置的"配置格式"都变成了 text，编辑时没有 yaml 高亮，得一条条改回 yaml。

翻了 r-nacos 源码才搞清楚，这是 `openapi-to-data` 的缺陷：

- 它构造配置记录时只传了 content，`ConfigValue` 的 `config_type` 字段直接是 `None`；
- 而它依赖的 r-nacos 客户端 `ConfigInfoDto`（对应 Java nacos 的列表 API 返回）本来就没有 type 字段，想采也采不到；
- 于是中间文件里所有配置的格式都是空，导入后控制台只能按默认 text 显示。

讽刺的是，r-nacos 自己的控制台 zip 导入接口是有补救逻辑的——type 为空时按 dataId 后缀自动推断（`.yml` → yaml）。但 `openapi-to-data` 这条路径没有这个逻辑。

**修复办法**：不用重新走迁移流程，用 r-nacos 自己的控制台上传接口把配置重新导一遍即可，这个接口会按后缀自动检测格式：

```shell
# zip 内路径必须是 group/dataId 两级结构，tenant 通过 header 传
curl -X POST 'http://127.0.0.1:8848/rnacos/api/console/config/import' \
  -H 'tenant: docker_whp' \
  -F 'file=@docker_whp.zip'
```

重新导入后全部配置恢复 yaml 格式，内容 MD5 不变。注意验证格式时别看 v1 查询接口的 Content-Type——r-nacos 里 yaml 的 media type 就是 `text/plain`（和 text 一样），要用 v2 的 `/rnacos/api/console/v2/config/info` 看 `configType` 字段才准。

这个问题对客户端无影响（内容、MD5、监听通知都是对的），只是控制台编辑体验问题，但迁移后一条条手改格式也挺烦人的，建议提 issue 或在 `openapi_to_data.rs` 里补一行后缀检测。

## 四、最终效果

| 项目 | Java 版 nacos 2.2.1 | r-nacos 0.8.9 |
|---|---|---|
| 内存占用 | 1GB+（JVM 堆） | **约 8MB** |
| CPU 占用 | 空闲时也有波动 | 0.2% 以下 |
| 启动时间 | 30 秒以上 | 秒级 |
| 依赖 | JDK | 无 |
| 数据备份 | 备份 derby-data 目录 | 备份 nacos_db 目录 |

客户端完全无感：grpc 端口规则不变（http 端口 +1000），nacos-client、nacos-sdk-go 等 SDK 不需要任何改动。唯一的变化是控制台换成了 r-nacos 自己的前端（10848 端口），账号体系独立，默认 admin/admin。

## 五、总结

如果 nacos 只是开发测试环境的配置/注册中心，r-nacos 是很值得的替换：资源占用低一个数量级，协议兼容做得扎实。迁移本身不复杂，官方的 `openapi-to-data` + `transfer/import` 工具链能覆盖配置、命名空间、用户的完整迁移，但要注意 tenant 保留、无鉴权控制台开关、配置格式丢失这三个关键点，别学我一开始用 v1 接口硬怼。