# Linux内核开启BBR

Debian 9 及以后的官方内核(Debian 12 是 6.1,Debian 13 是 6.12)都带 BBR 模块,直接按下面做就行。

## 一键开启

```bash
# 1. 确认内核带 BBR 模块
modinfo tcp_bbr | head -3

# 2. 加载并设为开机自动加载
sudo modprobe tcp_bbr
echo tcp_bbr | sudo tee /etc/modules-load.d/bbr.conf

# 3. 写入配置并生效
sudo tee /etc/sysctl.d/99-bbr.conf <<'EOF'
net.core.default_qdisc = fq
net.ipv4.tcp_congestion_control = bbr
EOF
sudo sysctl --system
```

## 验证

```bash
sysctl net.ipv4.tcp_congestion_control net.core.default_qdisc
lsmod | grep bbr
```

输出应为 `bbr` 和 `fq`,并能看到 `tcp_bbr` 模块。建议重启后再执行一次,确认持久化生效。

## Debian 上的几点说明

- 如果 `modinfo tcp_bbr` 报找不到,说明跑的是精简内核(部分 VPS 的自定义内核),可以换成官方内核:`sudo apt install linux-image-amd64`(云服务器可用 `linux-image-cloud-amd64`),重启后用 `uname -r` 确认。
- 在 LXC、OpenVZ 容器里改不了内核参数,要在宿主机上设置。
- 如果 `sysctl --system` 提示某个文件覆盖了你的设置,说明 `/etc/sysctl.d/` 下有更晚加载的同名参数,按文件名顺序排查即可。
- BBR 作用在**发送端**,所以要开在发数据多的那台机器上。