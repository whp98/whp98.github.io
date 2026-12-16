# 恒生银行 App 误报"设备已被修改"：一次安卓银行 App 风控排查实录

## 1. 现象与报错背景

手机（红米 K 系列，Android 16 / HyperOS 3.0）上突然打不开恒生银行（HSBC HK）App。打开后直接被拦在一个全绿背景的页面上，标题"安全警告"，正文如下：

```text
检测到设备或操作系统已被修改

你的设备或操作系统曾进行可能削弱安全性的修改，
例如设备已越狱或获取 Root 权限、解锁 Bootloader、安装自定义 ROM，或安装了黑客工具。

为了保护你的账户，请使用未经改装的设备登录恒生 Mobile App。

请关闭应用程序。
```

这个文案有个关键线索：它把原因归为两类——**系统被改装**（Root / 解锁 BL / 第三方 ROM），以及**安装了黑客工具**（调试/注入类 App）。前者好理解，后者是个模糊黑名单，真正的坑往往在这后半句。

---

## 2. 核心排查思路与分析方法论

排查思路：先确认是不是真"越狱"了，再逐项排除 RASP SDK 常见检测点，最后定位真正的命中项。所有检查通过 `adb shell` 完成。

```mermaid
flowchart TD
    A[恒生App被拦截] --> B{系统改装检查}
    B --> C[BL锁/verifyboot/SELinux/ROM签名]
    C --> D{全部干净}
    D --> E[注入残留检查]
    E --> F[/data/local/tmp 扫描]
    D --> G[进程与网络检查]
    G --> H[VPN/TUN/代理进程]
    D --> I[包名黑名单检查]
    I --> J[Shizuku/MT管理器/工具类App]
    J --> K{逐项试错}
    K --> L[卸载Shizuku → 通过]
```

### 2.1 系统改装检查：全部干净

```bash
adb shell getprop ro.boot.verifiedbootstate   # green  → BL 未解锁
adb shell getprop ro.boot.flash.locked        # 1      → fastboot 已锁
adb shell getprop ro.debuggable               # 0      → 非可调试构建
adb shell getenforce                          # Enforcing → SELinux 正常
adb shell getprop ro.build.tags               # release-keys → 官方 ROM 签名
adb shell which su                            # 无输出 → 无 su
```

结论：BL 没解锁、没 Root、官方 ROM。也就是说**"设备被修改"这个提示是误报**，问题出在"安装了黑客工具"那条黑名单上。

### 2.2 注入残留检查：/data/local/tmp 有货

银行 RASP SDK 普遍会扫描 `/data/local/tmp` 下是否存在注入用的文件，这里翻出来一堆：

```text
preload.so        4.7MB  ELF shared object, arm64, NDK r29（Frida/gum 注入残留）
u2.jar / u2/      uiautomator2 自动化框架残留
shizuku_starter / shizuku/   Shizuku 启动残留
appops/  perfd/  .studio/  bin.mt.plus/   各类工具残留
```

全部清掉：

```bash
adb shell rm -rf /data/local/tmp/*
# 验证
adb shell ls -la /data/local/tmp/   # 只剩 . 和 ..
```

### 2.3 进程与网络检查：虚惊一场

排查时发现系统存在 `tun0` 接口、FlClash 代理在跑，一度怀疑是 VPN 检测。但确认是手动开启的 VPN 后排除——很多银行 App 对 VPN 的容忍度其实不低，这项不构成拦截。

顺带关掉了开发者选项和 USB 调试（部分 SDK 会检测 `adb_enabled`）：

```bash
adb shell settings put global development_settings_enabled 0
adb shell settings put global adb_enabled 0
```

注意：关闭后 ADB 立即断开，设备从 ADB 模式退回 MTP 模式，属正常现象。

---

## 3. 真凶与最终结论

做完上面所有清理，App 仍然被拦。最后做减法：**直接卸载 Shizuku**（`moe.shizuku.privileged.api`），恒生 App 立刻放行。

真凶就是 Shizuku。它不是 Root 管理器、也不需要 Root 就能给 App 提供系统级 API 授权，但银行 RASP 的黑名单里直接写死了包名 `moe.shizuku.privileged.api`——只要装着它，枚举包名时一扫到就判定"装了黑客工具"。和系统本身是否被修改**完全无关**，纯误伤。

`/data/local/tmp` 里的残留属于帮凶级清理项（`preload.so`、`shizuku_starter` 这类文件也是 RASP 常扫的目标），但单靠清理它们不足以放行，本体包不卸就还是拦。

---

## 4. 经验与防坑建议

| 检测项 | 检查方式 | 本次结论 |
|---|---|---|
| BL 锁 / verifyboot | `getprop ro.boot.verifiedbootstate` | green，未触发 |
| Root / su | `which su` | 无 su，未触发 |
| 第三方 ROM / 签名 | `ro.build.tags` / `ro.build.type` | 官方 release，未触发 |
| 注入残留 | `ls /data/local/tmp` | 有货，已清空 |
| VPN / TUN | `ip addr` / 进程 | 手动开启，未触发 |
| 开发者选项 | `settings get global adb_enabled` | 已关闭 |
| 工具类 App 包名 | `pm list packages -3` | **Shizuku 命中** |

实用建议：

1. **银行 App 黑名单常客**：Shizuku、MT 管理器（`bin.mt.plus`）、AppOps 这类工具包名是各家银行 RASP 黑名单的高频词。招行、工行等也可能拦。用完即卸，或用冻结类工具（如 Hail）先试冻结是否也能通过。
2. **清缓存不是清数据没用**：恒生把"设备被修改"的结果做了本地缓存，改完环境后需清除 App 数据（设置 → 应用管理 → 恒生银行 → 清除数据）让它重新跑检测，只清缓存无效。
3. **排查顺序建议**：先看系统项（BL/Root/SELinux 一条命令搞定），再扫 `/data/local/tmp`，最后对工具 App 做包名减法试错——本次就是最后一步一击命中。
4. **临时工具用完随手关**：开发者选项、USB 调试这类全局开关，调完就关，能避开一批风控误伤。

---

## 5. 一句话总结

系统没 Root、BL 没解锁、官方 ROM——设备本身没被改过。拦截来自"安装了黑客工具"这条：**恒生银行 App 黑名单写死了 Shizuku 包名**，卸载即解。`/data/local/tmp` 残留是常见帮凶，但不是决定性因素。