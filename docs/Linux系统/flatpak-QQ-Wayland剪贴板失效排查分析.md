# flatpak QQ 在 Wayland 下剪贴板失效的排查与根因分析

## 一、问题现象

环境：Ubuntu 26.04 / KDE Plasma 6（Wayland 会话）/ flatpak 版 QQ（`com.qq.QQ` 3.2.36，内核为 Electron 40 / Chromium 144）。

症状非常典型，且**双向都是坏的**：

1. **外部复制 → QQ 粘贴不出**：在浏览器、文件管理器、截图工具里复制一张图片，到 QQ 聊天框 `Ctrl+V`，粘贴出来的却是"上一次在 QQ 里复制的内容"（别人的一条消息、或一张旧图），外部复制的图片根本进不来。
2. **QQ 复制 → 外部粘贴不出**：在 QQ 里右键复制一条消息，系统剪贴板（`wl-paste`）里的内容纹丝不动。

直观感受是"QQ 的剪贴板各用各的"，但到底断在哪一环，需要逐层验证。

## 二、排查过程

### 2.1 先确认系统剪贴板本身是好的

用 `wl-clipboard` 做基准测试：

```bash
echo "hello" | wl-copy -t text/plain
wl-paste -l          # 查看当前剪贴板提供的 MIME 类型
wl-paste --no-newline
```

`wl-copy` / `wl-paste` 工作正常，KDE 的 Klipper 历史也在跑。说明 **compositor 侧的剪贴板没问题**，问题出在 QQ 这一端。

### 2.2 用"标记法"判定 QQ 复制是否写系统剪贴板

这是最干净判定方法——先往系统剪贴板写一个独特标记，再去 QQ 里复制，看标记有没有被冲掉：

```bash
echo "QQ-CLIP-$(date +%s)" | wl-copy -t text/plain
# 然后去 QQ 右键复制一条消息
wl-paste -t text/plain --no-newline
```

**结果：标记原封不动。** QQ 的右键复制、选中文字后 `Ctrl+C`，**都没有写入系统 Wayland 剪贴板**。

### 2.3 用"标记法"判定 QQ 粘贴是否读系统剪贴板

反方向同样验证——往系统剪贴板写标记，到 QQ 里 `Ctrl+V`：

```bash
echo "READ-TEST-$(date +%s)" | wl-copy -t text/plain
# 然后到 QQ 输入框 Ctrl+V
```

**结果：QQ 粘贴出来的是"QQ 内部上次复制的图片/消息"，而不是系统的 `READ-TEST` 标记。**

两个方向一合并，结论就清楚了：

| 操作 | 实际行为 |
|------|---------|
| QQ 复制（右键 / 选中 Ctrl+C） | 只写 QQ 内部剪贴板，**不写系统剪贴板** |
| 系统复制 → QQ 粘贴 | QQ 读的是内部缓存，**读不到系统剪贴板** |

QQ 的粘贴永远读它内部缓存的"上一次复制内容"，所以外部复制的图片永远轮不上——这正是开头那个"粘贴出别人消息"的 bug。

### 2.4 排除 flatpak 环境干扰

QQ 的 flatpak 启动脚本 `/app/bin/qq` 有一段逻辑：容器内 `/tmp/.X11-unix` 为空时，就用 `xvfb-run` 起一个虚拟 X server 兜底。所以 QQ 实际跑在 **Xvfb(:99) + `--ozone-platform=wayland`** 的混合环境里。

怀疑是 Xvfb 干扰，于是手动绕过启动脚本、强制纯 Wayland（不设 `DISPLAY`、不起 Xvfb）：

```bash
flatpak run --command=sh com.qq.QQ -c '
  unset DISPLAY
  export WAYLAND_DISPLAY=wayland-0
  exec /app/bin/zypak-wrapper /app/extra/QQ/qq --ozone-platform=wayland
'
```

**结果：QQ 在 `wrapper.node` 的子线程里崩溃闪退**（`__clone` 处段错误）。说明有模块依赖 X11，不能简单去掉 Xvfb。这条路走不通，但反过来也确认了：QQ 同时持有 Xvfb 和 Wayland 两个"显示后端"，剪贴板归属存疑。

## 三、根因：Electron 上游 Bug #54645

顺着"Electron 40 + Wayland 剪贴板"去搜，命中了 Electron 官方仓库的 [issue #54645](https://github.com/electron/electron/issues/54645)，标题就是本问题的翻版：

> **[BUG]: Linux/Wayland: clipboard reads keep returning the app's own last-copied content and ignore later copies made by other apps**

issue 里甚至直接点名了 QQ：

> Observed in the wild with a shipped Electron app: **QQ for Linux 3.2.34 (Electron 40)** — after copying an image *inside* that app, "paste image" keeps pasting that same image no matter what is copied afterwards elsewhere, until the app is restarted.

### 3.1 底层机制（来自 nwparker 的 WAYLAND_DEBUG trace）

Wayland 的剪贴板是一个"拉取式"协议：谁想拥有剪贴板，就得通过 `wl_data_device.set_selection` 向 compositor 注册成一个 **data source**，之后别人来读时 compositor 再向它要数据。

Electron 在 Wayland 下写剪贴板时存在缺陷，分两种情况：

1. **应用没有处理过输入事件时**（比如 QQ 在后台用 `setTimeout` 程序化复制）：Electron 只创建了 data source，**却从不发送 `wl_data_device.set_selection`** → compositor 永远不会接管这个 source → 但 Electron 的本地缓存已经标记"我拥有剪贴板"。
2. **有过期输入事件 serial 时**：Electron 发了 `set_selection`，但带的是**旧的 input serial**，compositor 直接拒绝 → 同样卡住。

两种情况的共同结果：**Electron 卡在"自己上次写的内容"上，之后别的 app 复制什么都看不见，直到 app 重启。**

这完美解释了 2.2 / 2.3 的现象：QQ 复制不写系统剪贴板（情况 1/2 导致 source 没被接管），QQ 粘贴只读内部缓存（缓存被自己的旧写入占住，外部 selection 变化被无视）。

### 3.2 影响范围

- Electron **40.0.0 ～ 45.0.0-alpha** 均可复现（QQ 捆绑的正是 Electron 40）。
- 上游 **尚未修复**（issue 仍 open），QQ / 各 Electron 应用自身也没修。
- 与 flatpak 无关、与 Xvfb 无关、与 KDE/GNOME 无关——**纯 Electron + Wayland 通病**。wlroots（Sway）和 Mutter（GNOME）上都有人复现。

## 四、网友给出的 Workaround

| 方案 | 原理 | 对 QQ 的适用性 |
|------|------|---------------|
| **`clipboard.clear()` 兜底** | nwparker 验证：写入失败后调一次 `clear()` 能恢复"读到外部内容"（但那次写入本身仍丢失） | 需改 QQ 源码，不现实 |
| **独立剪贴板 owner 进程** | Orca 的 [PR #27772](https://github.com/stablyai/orca/pull/27772)：用原生 data-control（或 GNOME 的 Xwayland 桥）自己发布文本，绕开 Chromium 的 bookkeeping | 思路可借鉴，但要改 app |
| **升级 Electron** | 等上游修复后随版本带入 | QQ 捆绑 Electron 40，升不了 |

三个 workaround 都要求"能改应用代码"，而 QQ 是编译死的 Electron 40，**没法直接套用**。

## 五、结论与现状

- 这不是配置问题，是 **Electron 40 在 Wayland 下的剪贴板所有权 bug**（[#54645](https://github.com/electron/electron/issues/54645)）。
- QQ flatpak 版在等待上游或腾讯修复；期间"外部复制 → QQ 粘贴"基本无解，除非 QQ 愿意监听外部 selection 变化。
- 可行的临时缓解：给 [#54645](https://github.com/electron/electron/issues/54645) 点个 +1 推动上游；或者养成"要粘什么就在那之前先让目标内容成为剪贴板最后写入者"的习惯（治标）。

## 参考资料

- Electron issue #54645：<https://github.com/electron/electron/issues/54645>
- Orca 修复 PR #27772（独立 owner 方案）：<https://github.com/stablyai/orca/pull/27772>
- Orca issue #23229（OSC 52 + wl-copy 同文本触发）：<https://github.com/stablyai/orca/issues/23229>
- wl-clipboard（`wl-copy` / `wl-paste`）：<https://github.com/bugaevc/wl-clipboard>