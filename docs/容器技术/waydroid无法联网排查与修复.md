# waydroid 无法联网排查与修复

## 问题现象

Waydroid 容器和会话都在 RUNNING，但容器内的 Android 应用全部无法上网：网页打不开、应用请求超时。`waydroid status` 显示 `IP address: UNKNOWN`，看起来像网络没起来。

## 排查思路

按网络分层从外到内逐层检查，避免一上来就瞎猜。

### 1. 宿主机侧：网桥与 DHCP

```bash
ip addr show waydroid0        # 网桥应存在且有 192.168.240.1/24
ps aux | grep dnsmasq         # waydroid 自带 dnsmasq，负责给容器发 DHCP
```

网桥、dnsmasq 都正常，说明不是这一层的问题。

### 2. 宿主机侧：NAT 与转发

```bash
sudo iptables -t nat -S POSTROUTING | grep 192.168.240   # 应有 MASQUERADE 规则
sudo iptables -S FORWARD | grep waydroid                 # 应有 ACCEPT 规则
cat /proc/sys/net/ipv4/ip_forward                       # 应为 1
```

注意：如果系统同时跑着 Docker，`iptables -S` 看到的可能是 nft 后端而实际规则在 legacy 表里，要用 `iptables-legacy -S` 确认。这一层也正常。

### 3. 容器侧：IP 与路由（问题就在这）

```bash
sudo waydroid shell -- sh -c 'ip addr show eth0; ip route; ip rule show'
```

典型异常输出：

```
eth0 有 IP（如 192.168.240.112/24）
ip route 里只有子网直连路由，没有 default 路由
ip rule 里有一堆 fwmark/uid 分流规则，最后一条是 32000: from all unreachable
```

此时连 ping 网关都直接报错：

```
ping 192.168.240.1
connect: Network is unreachable
```

**根因**：Waydroid 容器沿用 Android 的策略路由体系——`ip rule` 按 fwmark/uid 把流量分流到 `eth0`、`local_network` 等多张路由表，而不是直接用 main 表。当这些策略表全部为空、只剩 `unreachable` 兜底规则时，任何流量都无路由可走。而上游的 LXC 配置模板只声明了 veth 网卡（`lxc.net.0.*`），并没有生成路由配置，某些内核/环境下就会踩这个坑。

## 手动修复（立即生效）

把路由补进 main 表和 eth0 策略表，覆盖所有 `ip rule` 查找路径：

```bash
sudo waydroid shell -- sh -c '
ip route replace 192.168.240.0/24 dev eth0 src 192.168.240.112 table main
ip route replace default via 192.168.240.1 dev eth0 table main
ip route replace 192.168.240.0/24 dev eth0 src 192.168.240.112 table eth0
ip route replace default via 192.168.240.1 dev eth0 table eth0
'
```

其中 `192.168.240.112` 是容器实际分到的 IP，可从 `/var/lib/misc/dnsmasq.waydroid0.leases` 查到。

补完后验证：

```bash
sudo waydroid shell -- ping -c 2 223.5.5.5   # 应 0% 丢包
```

## 固化修复（重启不丢）

上面的手动修复重启容器就没了，把逻辑挂到 Waydroid 的网络启动脚本里。编辑 `/usr/lib/waydroid/data/scripts/waydroid-net.sh`（先备份），在 `case "$1" in` 之前加入：

```bash
# 修复：容器内路由表为空导致无法上网
fix_container_routes() {
    local vnic="${LXC_BRIDGE:-waydroid0}"
    sleep 2
    # 容器 IP 从 DHCP 租约文件读取
    local lease ip
    lease=$(cat /var/lib/misc/dnsmasq.${vnic}.leases 2>/dev/null | tail -1)
    ip=$(echo "$lease" | awk '{print $1}')
    [ -z "$ip" ] && ip="192.168.240.112"
    # 等容器 veth 出现
    local i=0
    while ! ip neigh show dev "$vnic" | grep -q "$ip"; do
        i=$((i+1)); [ $i -gt 15 ] && break
        sleep 1
    done
    # 把路由写进 main 表(254)与 eth0 策略表
    lxc-attach -P /var/lib/waydroid/lxc --name waydroid -- sh -c "
        ip route replace 192.168.240.0/24 dev eth0 src $ip table main 2>/dev/null
        ip route replace default via 192.168.240.1 dev eth0 table main 2>/dev/null
        ip route replace 192.168.240.0/24 dev eth0 src $ip table eth0 2>/dev/null
        ip route replace default via 192.168.240.1 dev eth0 table eth0 2>/dev/null
    " 2>/dev/null
}
```

再在 `start)` 分支里调用（后台执行，不阻塞启动）：

```bash
    start)
        start
        fix_container_routes &
    ;;
```

## 让容器内的应用走宿主机代理

Waydroid 容器内的流量默认直接从宿主机 NAT 出去，如果宿主机挂着代理软件，容器内的应用并不会自动走代理。需要手动设置 Android 全局代理：

```bash
# 假设宿主机代理监听在 192.168.240.1:7890（容器视角的网关地址和端口）
sudo waydroid shell settings put global http_proxy 192.168.240.1:7890

# 取消代理
sudo waydroid shell settings put global http_proxy :0
```

注意地址要写 `192.168.240.1`（容器看到的网关），而不是 `127.0.0.1`；同时确认代理软件监听地址不是仅 `127.0.0.1`，必要时改成 `0.0.0.0`。

## 验证清单

```bash
# 1. 容器内有默认路由
sudo waydroid shell -- ip route get 8.8.8.8
# 2. 容器能 ping 通外网
sudo waydroid shell -- ping -c 2 223.5.5.5
# 3. 容器内能解析并访问域名
sudo waydroid shell -- curl -s -o /dev/null -w "%{http_code}" https://www.baidu.com
# 4. Android 网络状态已验证
sudo waydroid shell -- dumpsys connectivity | grep -i validated
```

四条全过，Waydroid 联网就彻底正常了。