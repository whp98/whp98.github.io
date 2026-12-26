# Wayland 下轮询 wl-paste 导致输入抖动的排查与避坑

## 一、问题现象

环境：Ubuntu 26.04 / KDE Plasma 6（Wayland 会话）/ fcitx5 输入法。

症状很有迷惑性——**没有任何应用在前台操作，系统却"自己动了"**，约每 3 秒一次：

- 鼠标指针无故轻微抖动；
- 弹出菜单、开始菜单刚点开就被自动收回；
- 用 fcitx5 打中文，候选词框打到一半被重置、拼音被打断。

第一反应容易怀疑硬件或输入法，实际都不是。

## 二、排查过程（排除法）

按嫌疑从大到小逐项排除：

| 嫌疑对象 | 结论 |
|---------|------|
| 鼠标 / 键盘硬件 | 无操作时 libinput 事件流完全静默，排除 |
| RustDesk 虚拟输入设备 | 每小时 :07 自我重启重建设备，但停掉后抖动依旧，非元凶 |
| 两个 frpc Docker 容器崩溃循环 | 每 10 秒重启一次，是独立问题，非抖动主因 |
| 钉钉 flatpak | 每秒刷日志但无周期性抢焦点 |
| fcitx5 双实例 | 启动时一次 dbus 冲突，后自动退出一个，现仅一个实例，无影响 |
| XIM / XWayland 路径 | XWayland 中无用户应用窗口，排除 |

全部排除后，回头审视"后台到底还有什么在周期性活动"，才锁定了真凶。

## 三、元凶：一个轮询 wl-paste 的剪贴板监控循环

当时为了观察剪贴板变化，起了这样一个后台循环：

```bash
while true; do
  echo "=== $(date) ==="
  wl-paste -l
  sleep 2
done > /tmp/clipwatch.log
```

**每 2 秒 fork 一次 `wl-paste`。** 单看人畜无害，问题出在 Wayland 的协议特性上。

### 3.1 原理：每次 wl-paste 都会注册一个临时 surface

Wayland 里**没有"全局剪贴板"这种共享状态**，剪贴板数据是通过 `wl_data_device` 协议在 client 之间传递的。任何 client（包括一次性的 `wl-paste`）要读剪贴板，都必须：

1. 向 compositor 注册一个 **Wayland surface**（哪怕它什么都不画）；
2. 通过 data device 请求当前 selection 的数据；
3. 读完销毁。

`wl-paste -l` 每跑一次，就完整走一遍这个"注册 surface → 读 → 销毁"的流程。于是：

- **compositor（KWin）视角**：每隔 2 秒有一个新 surface 出现又消失，像是"有个窗口在反复获得/失去焦点"；
- KWin 据此**刷新输入焦点 / 激活状态**；
- 这个周期性的焦点刷新连带触发三件事：
  1. 弹出菜单、开始菜单被判定"失焦"而自动收回；
  2. fcitx5 收到焦点变化事件，**重置输入上下文**，中文候选词被打断；
  3. 指针出现抖动。

**验证：杀掉这个循环后，抖动立即消失。** 实锤。

### 3.2 为什么"轮询"是万恶之源

关键区别在于**事件驱动 vs 轮询**：

- **轮询**（本例）：client 主动、周期性地"戳"compositor，每次戳都产生一次 surface 注册/销毁 → 周期性焦点扰动。
- **事件驱动**：compositor 在剪贴板**真正变化时**主动推给 client，client 平时完全不产生 surface → 零扰动。

一个本意"无害"的监控脚本，因为用了轮询，把整个桌面的输入焦点搅动了。

## 四、正确姿势：事件驱动监听

### 4.1 首选 `wl-paste --watch`（但注意 compositor 支持）

`wl-clipboard` 自带事件驱动模式：

```bash
wl-paste --watch sh -c 'cat > /tmp/clipwatch.log' &
```

`--watch` 由 wl-clipboard 在剪贴板变化时主动触发，平时不产生任何 surface，不会引起焦点刷新。

**但有一个重要前提**：`--watch` 依赖 compositor 支持 **wlroots 的 `data-control` 协议**（`zwlr_data_control_manager_v1`）。实测：

```text
Watch mode requires a compositor that supports the wlroots data-control protocol
```

- **wlroots 系**（Sway、Hyprland 等）：支持，`--watch` 可用。
- **KWin（KDE）、GNOME Mutter**：**不支持** data-control，`--watch` 会直接报错退出。

也就是说，在 KDE / GNOME 上这条"首选方案"用不了——这正是本次排查环境（KDE）的处境。

### 4.2 KWin / GNOME 上的替代方案

既然 `--watch` 不可用、轮询又抖，可以用**低频轮询 + 内容去重**折中：

```bash
last=""
while true; do
  sig=$(wl-paste -l 2>/dev/null | sort | md5sum)
  if [ "$sig" != "$last" ]; then
    last="$sig"
    echo "=== $(date +%H:%M:%S) ==="
    wl-paste -l
  fi
  sleep 5
done > /tmp/clipwatch.log
```

要点：

- **拉长间隔**（5 秒而非 2 秒），把焦点扰动频率降下来；
- **内容去重**：只在 MIME 组合真正变化时才记录，避免无意义的重复输出；
- 即便如此，每次 `wl-paste` 仍会创建一个临时 surface，**扰动只是变轻、没有根除**。

### 4.3 更彻底的方案：原生事件监听

如果需要在 KWin/GNOME 上做到"零扰动 + 实时"，得绕过 `wl-paste`，自己用 Wayland 协议写监听：

- 用 `pywayland` / `python-wayland` 绑定 `wl_data_device`，监听 `data_offer` / `selection` 事件；
- 或监听 KDE 的 `org.kde.klipper` D-Bus 信号 `clipboardHistoryUpdated()`（但 Klipper 只跟文本历史，拿不到完整 MIME）。

代价是要处理 pywayland 的一些坑（bind 时机、事件分发），适合有定制需求的场景。

## 五、结论与避坑清单

1. **Wayland 下别用高频轮询 `wl-paste` 做监控**——每次调用都注册临时 surface，周期性扰动 KWin 的焦点/激活状态，表现为菜单收回、输入法打断、指针抖动。
2. **能用 `wl-paste --watch` 就用**，但先确认 compositor 支持 data-control（wlroots 系可以，KDE/KGNOME 不行）。
3. **KDE/GNOME 上**：要么低频轮询 + 内容去重（折中），要么自己写 pywayland 事件监听（彻底）。
4. 排查这类"系统自己动"的问题，**排除法要把后台脚本也算进去**——一个不起眼的监控循环可能就是元凶。

## 附：本次排查中顺带修复的问题

### frpc 容器每 10 秒崩溃重启

- **原因**：frp 服务端域名过期（CNAME 被解析商指向了过期提示页），frpc 连不上服务器即退出（`loginFailExit`），docker 又拉起，循环至重启计数 818 次。
- **修复**：把 frp 服务端域名迁移到新域名，更新 frpc 的三个 toml 配置并重建容器，连接成功。
- **注意**：迁移后要逐个确认每个 frps 子域名的 DNS 解析都已生效，漏一个就会有一个容器持续重启。

## 参考资料

- wl-clipboard（`wl-copy` / `wl-paste`）：<https://github.com/bugaevc/wl-clipboard>
- wlroots data-control 协议说明：<https://gitlab.freedesktop.org/wlroots/wlroots/-/tree/master/types/data-control>
- pywayland：<https://github.com/flacjacket/pywayland>