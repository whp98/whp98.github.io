# immich升级踩坑记录

## 背景

immich 官方 docker-compose 更新后（PostgreSQL 14 → 19、valkey 8 → 9），直接替换 compose 文件重启，结果踩了两个坑：**数据库大版本升级失败**和**目录权限问题**。记录如下，方便以后查阅。

## 升级内容

| 组件 | 旧版本 | 新版本 |
|------|--------|--------|
| immich-server | v2.x | v4.0.1 |
| PostgreSQL | 14 + vectorchord 0.4.3 | 19 + vectorchord 1.5.0 |
| Redis | valkey 8 | valkey 9 |
| ML 镜像 | release-cuda + hwaccel 扩展 | release（默认 CPU 版） |

主要配置变化：

- server 挂载路径由 `/usr/src/app/upload` 改为 `/data`，并新增 `./cache:/cache`
- ML 服务不再用 `extends: hwaccel.ml.yml` 启用 cuda（镜像 tag 直接去掉 `-cuda`），模型缓存改回命名卷 `model-cache:/cache`
- 重启策略统一改为 `restart: always`

## 坑一：PostgreSQL 14 → 19 启动失败

替换 compose 文件直接 `docker compose up -d` 后，database 容器不断重启：

```text
[immich-docker-entrypoint] FATAL:  Found PostgreSQL 14 in /var/lib/postgresql/data,
but no cluster in /var/lib/postgresql/data/19. A new cluster is not created next to an existing one.
[immich-docker-entrypoint] FATAL:  To upgrade that cluster, use the -upgrade variant of this image.
```

原因：PostgreSQL 大版本（14 → 19）的数据目录不能直接给新版本镜像用，官方镜像提供了 `-upgrade` 变体专门做数据目录迁移。

**解决步骤**：

1. 把 database 的镜像临时改成 `-upgrade` 标签：

```yaml
database:
  image: ghcr.io/immich-app/postgres:19-vectorchord1.5.0-upgrade
```

2. 只启动数据库，等迁移完成：

```bash
docker compose up -d database
docker logs immich_postgres
```

日志显示迁移成功：

```text
[major-upgrade] LOG:  Upgrading PostgreSQL 14 in /var/lib/postgresql/data to 19 in /var/lib/postgresql/data/19
[major-upgrade] LOG:  Transferring 14 -> 19
[major-upgrade] LOG:  Committing the new cluster
[major-upgrade] LOG:  Major upgrade 14 -> 19 complete
```

3. 把镜像标签改回 `19-vectorchord1.5.0`（去掉 `-upgrade`），再 `docker compose up -d` 全部启动。

注意：升级时镜像会提示旧数据目录归档为 `14.bak`，确认运行正常后可删除释放空间。

## 坑二：目录权限（chown 之后反而更糟）

升级后发现数据目录属主混乱：`postgres/` 是 root（uid 999），`library/`、`cache/` 也是 root。想改成自己用户的 uid（1000）方便日常查看：

```bash
sudo chown -R w:w postgres library cache
```

结果 immich_server 和 immich_postgres 同时报 Permission denied：

```text
immich_postgres  | 2026-12-24 11:43:17 UTC ERROR:  could not open file "global/1262": Permission denied
```

原因：**容器内进程的运行用户 UID 和宿主机用户 UID 不是一回事**。排查发现：

- immich-server 容器内以 **root（uid 0）** 运行 → `library`、`cache` 给 uid 1000 没问题（755 可读可写）
- postgres 容器内以 **postgres（uid 999）** 运行 → `postgres/` 必须给 uid 999，给 1000 反而读不了

**解决步骤**：

```bash
# postgres 目录给容器内的 postgres 用户（宿主机上对应 uid 999）
sudo chown -R 999:999 postgres
# library、cache 给 w:w 即可
sudo chown -R w:w library cache
# 重启数据库让 postgres 重新连接
docker compose restart database
```

确认容器内用户 UID 的方法：

```bash
docker run --rm --entrypoint sh ghcr.io/immich-app/postgres:19-vectorchord1.5.0 -c "id"
# uid=999(postgres) gid=999(postgres) ...
```

## 总结

- PostgreSQL 跨大版本升级（如 14 → 19）必须先用 `-upgrade` 标签的镜像跑一遍迁移，再切回普通标签
- chown 数据目录前先确认容器内进程的 UID，不是宿主机用户 UID
- `postgres/` 属主给 999（容器内 postgres），`library`、`cache` 属主给 1000（immich-server 容器内是 root，1000 的目录 755 完全够用）
- 升级后记得 `docker compose ps` 确认全部 healthy，`docker logs` 看有没有报错