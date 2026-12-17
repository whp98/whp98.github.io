# 记一次 NTFS 转 ext4 大迁移的实战与踩坑

## 1. 背景

一台双系统机器（Linux + Windows），Linux 侧的数据盘 `/mnt/data` 是 NTFS 格式（2T 单分区，已用 741G）。NTFS 在 Linux 下用 ntfs3 内核驱动挂载，日常使用没有大问题，但有几个痛点：

- 不支持 Linux 权限语义（uid/gid 是挂载参数硬指定的）
- 大量小文件性能差
- 符号链接、硬链接支持不完整
- Docker、数据库这类对文件系统语义敏感的服务跑在上面不合适

目标：把这块盘转成 ext4，数据原样保留。盘上有 741G 数据，而**其他分区的空闲空间加起来也不一定能装下全部**，所以核心问题其实是：**如何规划一次"先腾挪、再格式化、再回迁"的大迁移，且保证数据零丢失。**

## 2. 空间盘点

迁移前先盘点所有分区的可用空间：

| 分区 | 文件系统 | 可用空间 |
|---|---|---|
| /home | ext4 | 330G |
| / | ext4 | 154G |
| /mnt/data2 | ntfs3 | 347G |
| /mnt/data3 | ntfs3 | 112G |

合计约 940G，理论上装得下 741G，但**每个盘都得留余量，不能贴边塞满**。最终的分流方案：

- 热数据（模型、虚拟机、开发环境，约 350G）→ /home
- 温数据（备份、资料、教程、数据库、安装包，约 300G）→ /mnt/data2（保持 NTFS，Windows 还能看）
- 游戏、零碎 → 根分区

**教训 1：动手前先用 `du -sh` 逐目录盘点，用 `df -h` 盘点目标盘，别拍脑袋。** 我第一版方案把游戏目录也往根分区塞，算下来 149G 塞进 154G 可用，太贴边（ext4 默认还预留 5%），后来改成放 /mnt/data2 才稳妥。

## 3. 迁移三板斧：拷贝 → 校验 → 删副本

整个迁移过程严格执行同一个三步循环，每个目录都走一遍：

```bash
# 1. 拷贝（-a 保留属性，--info=progress2 看进度）
rsync -a --info=progress2 /mnt/data/DATA_DIR/ /home/DATA_DIR/

# 2. 校验（dry-run，只比较不传输，差异为 0 才算过）
rsync -an --delete --itemize-changes /mnt/data/DATA_DIR/ /home/DATA_DIR/ | wc -l

# 3. 确认无误后删源
rm -rf /mnt/data/DATA_DIR
```

**为什么必须校验？** rsync 传完了不代表万事大吉——中途断过、目标盘满过、文件名有编码问题，都可能留下隐患。`rsync -an --delete --itemize-changes` 是只读操作，跑一遍就知道两侧是否完全一致，成本极低，收益极高。

**教训 2：校验脚本里别用变量拼接写循环，容易翻车。** 我有一轮校验用了 `for pair in "src dst"` 加 `set -- $pair` 的写法，结果路径含空格/特殊字符被分词，rsync 报了参数错误，而 `wc -l` 数到 0 行，输出"差异行数=0"——**假通过**。好在 rsync 报错信息还在，重跑一遍用显式路径循环才拿到真结果。校验这种"报喜"的步骤，反而要警惕它"报喜报早了"。

## 4. 最大的坑：umount 之后 mkfs 死活报"设备忙"

数据全部腾挪完毕后，执行：

```bash
sudo umount /mnt/data
sudo mkfs.ext4 /dev/sdb1
```

umount 很顺利，但 mkfs 一直拒绝工作：

```
/dev/sdb1 似乎正被系统使用； 将不会在此创建文件系统！
```

加 `-F` 强制也没用。于是开始排查"到底谁占着这块盘"：

1. `fuser -vm` / `lsof`：没有用户态进程
2. 遍历所有进程的 `/proc/*/fdinfo/*`：没有引用该设备的 fd
3. 遍历所有进程的 mount namespace（`/proc/*/mountinfo`）：没有命名空间还挂着它
4. `dmsetup`、loop 设备、swap：都无关

用户态查了个遍，一无所获。对照实验发现了关键线索：

```bash
python3 -c "import os; os.open('/dev/sdb1', os.O_RDWR|os.O_EXCL)"
# OSError: [Errno 16] Device or resource busy
```

mkfs 拒绝格式化的条件就是 `O_EXCL` 打开失败。而已挂载的分区（根分区、/mnt/data2）O_EXCL 失败是**正常的**，未挂载的分区 O_EXCL 成功也是正常的——唯独这块**已卸载**的盘还 BUSY，不正常。

最后锁定嫌疑：之前有个 **syncthing 容器**，它的 mount namespace 里 bind mount 了 `/mnt/data/备份/...` 等路径。容器停了，但 containerd-shim 可能还持有旧的 namespace。停掉容器、甚至把相关服务都关了，mkfs 依然报忙。

**最终解法：重启。** 重启清掉了所有内核态的残留引用（ntfs3 模块的实例缓存 `/proc/fs/ntfs3/sdb1` 也在重启后消失），mkfs 一次成功。

**教训 3：用户态排查手段用尽后，不要恋战。** `lsof`、`fuser`、mountinfo 扫描都查不到，说明占用来自内核态（模块缓存、namespace 残留等），这类问题重启是最快的解法。我在这一步反复折腾了十几轮命令，其实一次重启就解决了。

**教训 4：卸载前留意容器/bind mount。** 凡是把某个目录 bind mount 进容器、或者挂了网络文件系统的场景，umount 前都要检查这些"隐藏引用"。`fuser -vm 挂载点` 至少能提示一部分。

## 5. 次生的坑：shell 工作目录被删导致命令全挂

迁移过程中还遇到一个很隐蔽的问题：删除旧副本时，shell 的工作目录恰好是 `/mnt/data/安装包`，目录被 `rm -rf` 删掉后，后续每条命令都报：

```
EACCES: permission denied, mkdir '/mnt/data/临时文件'
```

原因是工具环境每条命令前会尝试 mkdir 工作目录，而目录没了、又因为各种权限/挂载状态建不回来，形成死循环。**教训 5：删除大目录前，先 `cd` 到安全位置（比如 /tmp）再动手。**

## 6. ext4 格式化后的两个小调整

### 6.1 保留块

ext4 默认给 root 保留 5% 空间（2T 的盘就是 100G），防止普通用户写满后系统卡死。这对系统盘有意义，对纯数据盘是浪费：

```bash
# 查看保留
sudo tune2fs -l /dev/sdb1 | grep -i Reserved

# 在线调整，秒级生效，不用卸载、不丢数据、随时可逆
sudo tune2fs -m 1 /dev/sdb1
```

数据盘建议留 1% 兜底即可，或者直接 0。

### 6.2 卷标

```bash
# ext4
sudo tune2fs -L "LINUX-DATA-2TB" /dev/sdb1

# NTFS（不能对已挂载分区操作，要先 umount）
sudo umount /mnt/data2
sudo ntfslabel /dev/sdc2 "WIN-DATA-750GB"
sudo mount /mnt/data2
```

注意 `ntfslabel` 拒绝操作已挂载的分区，必须先卸载；而 ext4 的 `tune2fs -L` 可以在线改。改完如果 `lsblk` 显示没变，是 udev 缓存，`sudo udevadm trigger --subsystem-match=block` 刷新一下。

## 7. Docker data-root 迁移

Docker 的数据目录（镜像、容器、卷）默认在 `/var/lib/docker`，我配置在 `/home/docker_lib`（82G），也想挪到 ext4 数据盘上。要点：

1. **必须停引擎**：`systemctl stop docker docker.socket`，运行中的容器全停
2. **rsync 必须带 `-aHAX`**：overlay2 大量使用硬链接和扩展属性，少了 `-HAX` 数据就坏了
3. 改 `/etc/docker/daemon.json` 的 `data-root` 指向新路径
4. 启动引擎，`docker info` 确认 Docker Root Dir，检查容器/镜像/卷都在
5. 确认无误再删旧目录

回退很简单：停引擎 → 把 daemon.json 改回去 → 启动。数据无损。

## 8. 总结

这次迁移的数据量不小（741G 双向搬运），但真正花时间的不是传输本身（NVMe 盘 rsync 能跑到 500MB/s+），而是**空间规划**和**各种残留引用**。几条核心经验：

1. **先盘点再动手**：`du` + `df` 摸清两侧家底，目标盘留余量
2. **拷贝-校验-删副本三步走**，校验用 `rsync -an --delete`，差异为 0 才删源
3. **警惕"假通过"**：脚本里 `wc -l` 数 0 行可能是命令报错而不是真没差异
4. **mkfs 报设备忙、用户态查不到，就重启**，别恋战
5. **umount 前检查容器 bind mount 和网络文件系统**
6. **删目录前先 cd 出来**
7. **Docker 迁移用 `rsync -aHAX` + 停引擎 + 改 data-root**，可回退

整个流程里最稳的心态是：**任何一步不确定，就停下来查清楚再走下一步；数据没删之前，怎么折腾都可回退。**