# Linux 内核用 ccache 加速编译且不污染源码目录

给手机移植 ROM 的过程中，内核要反复改、反复编。一个 arm64 内核全量编译要十几分钟，改一行代码又要等一轮，这种节奏下时间基本都耗在 `make` 上。

两个需求其实不冲突，可以一起满足：

1. **编译加速**：改一行就重编，能不能只重编受影响的部分？
2. **源码目录干净**：编译中间产物不要落进源码树，方便 `git status` 看改动、方便 `git diff` 出补丁、方便删掉重来。

内核原生就支持这两件事，配合 ccache 效果很好。下面按做法、原理、坑来说。

## 一、核心：O= 输出目录分离

内核的 kbuild 支持把全部编译产物写到另一个目录：

```bash
make -C <源码目录> O=<输出目录> ARCH=arm64 LLVM=1 -j12 Image
```

`-C` 指定源码位置，`O=` 指定输出位置。这样源码目录保持纯 git 仓库状态，`git status` 只有你自己的改动，所有 `.o`、`.config`、`Module.symvers`、`Image` 全在输出目录里。

**注意 `-C` 和 `O=` 都要用绝对路径**。相对路径在内核构建里容易出诡异问题，尤其是换目录执行时。

顺带一个好处：源码目录干净了，`du -sh` 出来的就是源码本身的体积。之前混在一起时根本分不清是代码还是中间产物占的空间。

## 二、接上 ccache

### 2.1 让内核用 ccache 包装的编译器

ccache 的安装方式是在某个目录下放一批和编译器同名的符号链接，指向 ccache 本身：

```bash
ls -l /usr/lib/ccache/clang
# clang -> /usr/bin/ccache
```

让内核走这个目录下的编译器，编译请求就会先经过 ccache：

```bash
make -C "$SRC" O="$OUT" ARCH=arm64 LLVM=1 \
  CC=/usr/lib/ccache/clang \
  CROSS_COMPILE=aarch64-linux-gnu- \
  CLANG_TRIPLE=aarch64-linux-gnu- \
  WERROR=0 \
  -j12 Image
```

`CC` 直接写绝对路径，不要依赖 `PATH` 顺序。PATH 注入的做法在不同 shell、不同 sudo 环境下行为不一致，写绝对路径最稳。

用绝对路径前最好确认一下那个链接确实指向 ccache，而不是碰巧同名的东西：

```bash
readlink -f /usr/lib/ccache/clang   # 应该等于 which ccache 的结果
```

### 2.2 缓存目录单独放，别用默认值

ccache 默认缓存目录是 `~/.cache/ccache`。如果这台机器上还编别的东西（普通 CMake 项目、其他内核），两类编译会共用一个缓存，互相挤占额度、统计数字也看不懂了。

给内核编译单开一个：

```bash
export CCACHE_DIR="$HOME/.ccache-kernel"
export CCACHE_MAXSIZE=20G
export CCACHE_UMASK=002
mkdir -p "$CCACHE_DIR"
```

`CCACHE_MAXSIZE` 设了上限 ccache 会自己清旧的，不用手动管。内核缓存 20G 是比较宽裕的值，实际占用远小于这个数。

`CCACHE_UMASK=002` 是为了让缓存文件组可写，多人共用机器时不会因为 umask 导致互相读不了。

## 三、命中率的关键：输出目录必须固定

这是整个流程里最容易翻车的地方。

ccache 的缓存键包含编译命令，而 kbuild 生成的编译命令里带着**中间产物的路径**（`.o` 文件路径会进 `-o` 参数，某些宏还包含源码路径）。所以：

- **同一个输出目录反复编**：命中率高，实测重编两分钟以内。
- **换一个输出目录编**：编译命令里的路径全变了，缓存键不匹配，命中率直接掉到个位数。

所以输出目录要写死在脚本里，不要图省事每次换个名字。想同时编两个内核，就给两个固定的目录名，各自有各自的缓存命中记录，第二次编就快了。

## 四、把这套写成脚本

手敲一长串参数容易漏，写成脚本固定下来。关键是这几件事：缓存目录固定、编译器绝对路径、输出目录固定、并发数可调。

```bash
#!/usr/bin/env bash
set -euo pipefail

SRC="<内核源码目录绝对路径>"
OUT="/tmp/kernel_build"          # 固定不变，换了命中率就崩
DEFCONFIG="penrose_defconfig"
JOBS="${JOBS:-12}"
USE_CCACHE="${USE_CCACHE:-1}"

export CCACHE_DIR="${CCACHE_DIR:-$HOME/.ccache-kernel}"
export CCACHE_MAXSIZE="${CCACHE_MAXSIZE:-20G}"
export CCACHE_UMASK=002
mkdir -p "$CCACHE_DIR" "$OUT"

# 确认 ccache 包装目录里的 clang 真的指向 ccache
CC_VAL="clang"
for d in /usr/lib/ccache /usr/local/lib/ccache; do
  if [ -x "$d/clang" ] && [ "$(readlink -f "$d/clang")" = "$(readlink -f "$(command -v ccache)")" ]; then
    [ "$USE_CCACHE" = "1" ] && CC_VAL="$d/clang"
    break
  fi
done

# 抹掉 /proc/version 里的真实用户名和主机名，避免构建信息泄露环境细节
export KBUILD_BUILD_USER="${KBUILD_BUILD_USER:-builder}"
export KBUILD_BUILD_HOST="${KBUILD_BUILD_HOST:-buildhost}"

run_make() {
  make -C "$SRC" O="$OUT" ARCH=arm64 LLVM=1 CC="$CC_VAL" \
    CROSS_COMPILE=aarch64-linux-gnu- CLANG_TRIPLE=aarch64-linux-gnu- \
    WERROR=0 "$@" 2>&1 | tee -a "$OUT/build.log"
}

run_make "$DEFCONFIG" >/dev/null
run_make olddefconfig >/dev/null
run_make -j"$JOBS" Image | tail -3

echo "产物：$OUT/arch/arm64/boot/Image"
ccache -s | grep -iE "hit|cacheable"
```

几个设计点说明：

- `KBUILD_BUILD_USER` / `KBUILD_BUILD_HOST` 默认取当前用户名和主机名，会写进 `/proc/version`。改成固定值可以避免把环境信息带进产物。
- `WERROR=0` 关掉「警告当错误」。移植内核经常带着一堆上游没管过的警告，开着这个每次都要去修不相干的地方。
- 并发数走环境变量，机器忙的时候 `JOBS=4 ./build.sh` 就能降下来，不用改脚本。

## 五、几个会踩的坑

### 5.1 改版本号后 make 说「没什么要做的」

改 `LOCALVERSION`、改 `init/main.c` 里的版本字符串，然后 `make` —— 有时它认为没有任何变化，版本串就不更新。

原因是 kbuild 的依赖判断基于文件时间戳和内容哈希，某些情况下改动的文件没被列为依赖。手动 `touch` 一下入口文件强制重编：

```bash
touch "$SRC/init/main.c"
```

### 5.2 `.tmp_xxx.o: No such file or directory`

链接阶段偶发：

```
ld.lld: error: cannot open .../.tmp_axxx.o: No such file or directory
```

ccache 包装的编译器和 `-j` 高并发之间存在偶发竞态。不是配置错误，清掉输出目录重编就好：

```bash
rm -rf "$OUT" && ./build.sh
```

如果频繁出现，把 `JOBS` 降下来，或者检查 ccache 版本（老版本的 mode 匹配和并发处理有问题）。

### 5.3 首次编译不会更快

ccache 是缓存，不是加速已有产物。第一次编没有缓存，时间和裸编一样，甚至因为多一层 ccache 略慢。价值在第二次之后。所以别用首次编译的时间去衡量收益。

### 5.4 输出目录放在 `/tmp` 要注意

放 `/tmp` 编译快（内存盘或临时分区），但重启会清空，等于每次开机第一次编都要走缓存。缓存命中足够快时这不是问题，但要清楚这个代价。想持久就换一个固定路径，命中率不受影响。

## 六、收益

| 场景 | 时间 |
|---|---|
| 全量编译（无缓存，建缓存） | 十几分钟 |
| 改代码后重编（缓存命中） | 两分钟内 |

命中率可以用脚本末尾的 `ccache -s` 看，重点是 `Hits` 那一行。如果一直很低，先检查输出目录是不是变了，再看编译器路径是不是真的走了 ccache 包装。

这套做法不限于内核。任何支持「源码目录 + 独立构建目录」的构建系统（CMake 的 out-of-source build、Meson 的 builddir）都能同样接 ccache，思路完全一样：**固定构建目录 + 编译器走 ccache 包装 + 缓存目录独立**。