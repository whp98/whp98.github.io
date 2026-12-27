# Linux 大内存机器的 swap 与 zram 配置实践

本文记录一台 90G 内存工作站（Ryzen 5 PRO 4650G，X570 主板）的 swap 体系配置思路与 zram 扩容踩坑过程。适合大内存机器做内存压力测试、虚拟机宿主、大模型推理等场景参考。

## 一、配置思路

大内存机器的 swap 设计原则：**zram 做第一道防线，磁盘 swap 做兜底**。

- **zram**：内核压缩内存块设备，换出页压缩后仍存在物理内存中，速度接近 RAM。适合作为高优先级（priority 高）的第一层 swap。
- **磁盘 swapfile**：容量大但速度慢，作为 zram 压满后的第二层兜底，优先级设低。

本机最终配置：

| 设备 | 大小 | 优先级 | 作用 |
|---|---|---|---|
| /dev/zram0 | 20G | 100 | 压缩内存，第一道防线 |
| /mnt/win/f/swapfile | 100G | -1 | 磁盘兜底 |

zram 大小经验值：物理内存的 1/4 左右。90G 内存配 20G zram，最坏情况占用约 20G 物理内存做压缩池，实际按需增长。

## 二、zram 扩容踩坑

发行版默认通过 `systemd-zram-generator` 创建 zram0，默认配置在 `/usr/lib/systemd/zram-generator.conf`，规则是"可用内存的 50% 与 4GiB 取小"，所以 90G 内存只给了 4G。

### 修改配置

```bash
sudo tee /etc/systemd/zram-generator.conf <<EOF
[zram0]
zram-size = 20G
EOF
sudo systemctl daemon-reload
```

### 直接重启服务会失败

```bash
sudo systemctl restart systemd-zram-setup@zram0.service
# 报错：Failed to configure disk size into /sys/block/zram0/disksize
# Caused by: Cannot allocate memory (os error 12)
```

原因：旧的 4G 设备还挂着，`disksize` 不允许在设备启用状态下直接改大。`swapoff /dev/zram0` 也可能报"无效的参数"。

### 正确做法：重载 zram 内核模块

```bash
sudo systemctl stop systemd-zram-setup@zram0.service
sudo rmmod zram
sudo modprobe zram
# 手动设置新大小并启用
echo 21474836480 | sudo tee /sys/block/zram0/disksize
sudo mkswap /dev/zram0
sudo swapon -p 100 /dev/zram0
```

验证：

```bash
swapon --show
# NAME                TYPE      SIZE USED PRIO
# /dev/zram0          partition  20G   0B  100
# /mnt/win/f/swapfile file       100G  0B   -1
```

配置文件已写入 `zram-size = 20G`，下次开机自动按新大小创建，无需再手动操作。

## 三、swap 该多大？

常见疑问："90G 内存是不是该配 90G swap？"

不需要。判断依据是**实际换页压力**而不是内存大小：

```bash
free -h
swapon --show
```

如果 zram 和磁盘 swap 使用量长期为 0，说明现有配置已经够用。本机 90G 内存配 103G swap，压测期间使用量为 0，属于非常充裕的状态。

swap 过大的唯一代价是占用磁盘空间；zram 过大的代价是极端情况下挤占物理内存。两者都按需配置即可。

## 四、相关监控

压测期间用脚本每 5 秒记录温度电压到日志，配合 `watch -n 5 nvidia-smi` 观察，可完整还原压测过程的硬件状态。日志分析示例：统计某电压轨在负载时段的最低值与均值，判断是否超出 ATX 规范 ±5% 容差（3.3V 轨即 3.135–3.465V）。