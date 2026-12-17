# 找回 IDEA 保存的数据库密码

## 问题背景

在 IDEA 的 Database 工具窗口里配置数据源时勾选了「保存密码」，时间一长就忘了密码是什么。IDE 里密码框默认是掩码显示，重新输入才能验证，非常麻烦。

本文记录在 **Linux（KDE + GNOME 密钥环共存）环境**下，如何从磁盘上把 IDEA 保存的数据库密码原文找出来。

## IDEA 密码存在哪里

IDEA 保存凭据有几种后端，排查思路就是逐个确认：

1. **项目内明文**：旧版本或选择 "In KeePass" 且保存到项目时，密码在 `.idea/dataSources.local.xml` 里。查看方式：

   ```bash
   grep -i "secret-storage" .idea/dataSources.local.xml
   ```

   如果看到 `<secret-storage>master_key</secret-storage>`，说明密码**不在项目文件里**，而是交给了 IDE 凭据库。

2. **KeePass 文件（c.kdbx）**：Windows 上老版本 IDEA 常见，位于：

   ```
   %APPDATA%\JetBrains\<IDE版本>\c.kdbx   # 加密的密码库
   %APPDATA%\JetBrains\<IDE版本>\c.pwd    # master key
   ```

   Linux 上对应 `~/.local/share/JetBrains/<IDE版本>/`。可以用 `find ~ -name "c.kdbx"` 确认是否存在。

3. **系统密钥环（Secret Service）**：**新版 IDEA（2024+）在 Linux 上的默认选择**。密码写入系统的 Keyring，GNOME 环境就是 `~/.local/share/keyrings/login.keyring`，KDE 则是 kwallet。

   确认当前环境跑着哪个密钥服务：

   ```bash
   busctl --user list | grep -iE "kwallet|secrets|keyring"
   ```

   只要 `org.freedesktop.secrets` 存在（gnome-keyring-daemon 提供），IDEA 的密码就大概率在这里。

## 排查实录

本人的机器上 `.idea/dataSources.local.xml` 显示 `master_key` 存储，但 `~/.local/share/JetBrains/` 下并没有 `c.kdbx`，而 D-Bus 上 `org.freedesktop.secrets` 由 gnome-keyring-daemon 提供——结论：密码在系统密钥环里。

### IDEA 密钥环条目的特征

IDEA 写入密钥环的条目有固定的属性标记：

- `xdg:schema` = `com.intellij.credentialStore.Credential`
- `service` = `IntelliJ Platform DB — <数据源UUID>`

其中的 UUID 正好对应项目里 `.idea/dataSources.xml` 中每个 `<data-source>` 的 `uuid` 属性，以此可以把密钥环条目和项目数据源一一对应起来：

```bash
# 查看项目的数据源 UUID
grep -oE 'uuid="[^"]*"|name="[^"]*"' .idea/dataSources.xml
```

### 用一条命令读出所有密码

Linux 桌面一般自带 `python3-secretstorage`（Ubuntu/Debian 装的是 `gir1.2-secret-1` / `python3-secretstorage` 包），直接用它读：

```bash
python3 -c "
import secretstorage
conn = secretstorage.dbus_init()
for item in secretstorage.get_default_collection(conn).get_all_items():
    attrs = item.get_attributes()
    svc = attrs.get('service', '')
    if 'IntelliJ Platform DB' in svc:
        print(svc, '->', item.get_secret().decode())
"
```

输出形如：

```text
IntelliJ Platform DB — 801219a2-xxxx-xxxx-xxxx-xxxxxxxxxxxx -> @XxxPass2026!
IntelliJ Platform DB — f3a5cfa1-xxxx-xxxx-xxxx-xxxxxxxxxxxx -> @RootPwd
...
```

再用上一步拿到的数据源 UUID 对号入座，就能知道每个数据源的密码原文了。

> 注意：`qdbus` 直接调 `GetSecret` 经常报 `NoSession` 错误（会话在进程退出后就失效了），用 `secretstorage` 库最省事。

## 相关工具补充

### 图形化查看

- ** KeePassXC**：安装后用「工具 → 设置应用程序」关联，或者直接用 KeePassXC 打开密钥环不是常规操作，更推荐下面的命令行。
- **seahorse（密码和密钥）**：GNOME 的密钥环管理器，`seahorse` 命令打开，能在界面里搜索 `IntelliJ` 找到对应条目查看密码。

### Windows 侧的 c.kdbx

如果是在 Windows 上想读老版本 IDEA 的 `c.kdbx`，注意它不是标准 KeePass 空密码库，直接用 KeePass 打开会报 checksum 错误。它的解密密钥在同目录 `c.pwd` 文件中（XStream 序列化，内含名为 "Master Key" 的 32 字节密钥），`pykeepass` 支持传 `transformed_key` 参数手动解密：

```python
from pykeepass import PyKeePass
kp = PyKeePass('c.kdbx', transformed_key=<c.pwd中的32字节>)
for e in kp.entries:
    print(e.title, e.password)
```

不过如果 IDEA 已经在用系统密钥环（新版默认），`c.kdbx` 就只是历史遗留文件，不用再折腾它了。

## 总结

| 现象 | 密码位置 |
| --- | --- |
| `dataSources.local.xml` 有 `<password>` / `master_key` 之外的加密串 | 项目文件内 |
| 存在 `c.kdbx` + `c.pwd` | KeePass 库（Windows 老版本常见） |
| `master_key` 且无 `c.kdbx`，系统有 Secret Service | **系统密钥环（新版 Linux 默认）** |

核心排查命令就两条：

```bash
grep -i "secret-storage" .idea/dataSources.local.xml   # 确认存储后端
busctl --user list | grep secrets                       # 确认密钥服务在跑
```

确认是系统密钥环后，用 `python3-secretstorage` 按 `com.intellij.credentialStore.Credential` 特征过滤即可拿到全部密码原文。