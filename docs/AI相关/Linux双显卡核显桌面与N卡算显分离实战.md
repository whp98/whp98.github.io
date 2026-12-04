# Linux 双显卡“算显分离”实战：核显承接桌面 + 独显独占大模型推理（纯净释放 1.5GB 显存，突破超长上下文极限）

## 前言与核心痛点

在消费级硬件上本地部署大语言模型（LLM）时，**显存就是生命线**。每一兆（MB）显存的得失，都直接决定了你的模型参数上限与上下文长度（Context Length）边界。

以 **RTX 4060 Ti 16GB** 为例：
- 显存物理上限为 **16,380 MiB（约 16 GB）**；
- 在日常 Linux（如 Kubuntu / KDE Plasma Wayland）使用中，如果显示器直接插在独立显卡上，桌面合成器（`kwin_wayland`）、桌面外壳（`plasmashell`）、Xwayland、Kitty 终端以及开启了 GPU 硬件加速的 Google Chrome / 各类 Electron 软件，会常驻侵占 **1.2 GB ~ 1.8 GB 显存**！

```text
+-----------------------------------------------------------------------------------------+
| Processes:                                                                              |
|  GPU   GI   CI              PID   Type   Process name                        GPU Memory |
|=========================================================================================|
|    0   N/A  N/A            7346      G   /usr/bin/kwin_wayland                   111MiB |
|    0   N/A  N/A            7510      G   /usr/bin/Xwayland                         6MiB |
|    0   N/A  N/A            7723      G   /usr/bin/plasmashell                    161MiB |
|    0   N/A  N/A         1879496      G   /opt/google/chrome/chrome               150MiB |
|    0   N/A  N/A         2941785      G   kitty                                    57MiB |
|    ... 各种后台渲染进程动态占用 500MB~1000MB ...                                          |
+-----------------------------------------------------------------------------------------+
```

### 为什么这 1.5GB 显存不可忽视？
在启用 4-bit 量化 KV Cache（`--cache-type-k q4_0 --cache-type-v q4_0`）的优化部署下，**每 10,000 Tokens 的上下文仅消耗约 140 ~ 160 MB 显存**。
也就是说：**桌面占用的这 1.5 GB 显存，足足等价于 100,000 (10万) Tokens 的上下文记忆容量！**

更致命的是**动态突发崩溃**：当你在后台跑大模型长文本处理时，前端浏览器偶尔打开一个网页或播放高清视频，显存瞬间波动几百兆，就会直接触发 `CUDA out of memory` 导致模型服务当场崩溃。

**终极解法——算显分离（Compute-Display Separation）**：
让 CPU 自带的核显（iGPU）完全负责屏幕输出与 GUI 渲染，独立显卡（dGPU）剥离所有图形显示职责，变身为 100% 纯粹的无头计算加速卡（Headless Compute Accelerator）。

---

## 硬件与环境架构

- **处理器（APU）**：AMD Ryzen 5 PRO 4650G（6核12线程，内置 AMD Radeon Vega Graphics / Renoir 核显架构）
- **独立显卡（GPU）**：NVIDIA GeForce RTX 4060 Ti 16GB（深圳市七彩虹科技，驱动版本 580.xx）
- **操作系统**：Linux x86_64（Kubuntu 24.04 / KDE Plasma 6 Wayland + SDDM）
- **推理引擎**：llama.cpp（Docker Compose + `ghcr.io/ggml-org/llama.cpp:full-cuda`）
- **服务模型**：Qwen4-35B-A3B (MoE 架构) / Qwen3.8-27B 多模态

---

## 原理分析：显卡是如何被桌面绑架的？

在 Linux DRM（Direct Rendering Manager）和 KMS（Kernel Mode Setting）架构中：
1. **显存帧缓冲区（Framebuffer）与扫描输出（Scanout）**：显示器物理连接在哪个 GPU 的输出口（HDMI/DP），哪个 GPU 就必须为其分配扫描缓冲区、合成图层以及运行桌面环境；
2. **Wayland 与 Mesa EGL**：当合成器（如 KWin Wayland）在 N 卡上启动时，所有客户端窗口（Chrome、终端、IDE）都会优先向该合成器申请 N 卡显存显存块进行硬件加速；
3. **拔线换口产生质变**：将显示线换插到主板核显口后，KWin 合成器绑定 AMD 核显（通过开源驱动 `amdgpu` 和 Mesa EGL 驱动），所有图形缓冲全部走系统内存（DDR4/DDR5，对 32G/64G 内存来说 1~2G 完全不痛不痒），**独显显存占用精准归零**。

---

## 完整实战切换步骤

### 第一步：检查并确认双显卡硬件与驱动状态

在终端执行以下命令，确认系统已同时识别到独显与核显：

```bash
lspci -nnk | grep -i -E "vga|3d|display" -A 3
```

输出示例：
```text
10:00.0 VGA compatible controller [0300]: NVIDIA Corporation AD106 [GeForce RTX 4060 Ti]
	Kernel driver in use: nvidia
--
30:00.0 VGA compatible controller [0300]: Advanced Micro Devices, Inc. [AMD/ATI] Renoir [Radeon Vega Series]
	Kernel driver in use: amdgpu
```
可以看到：
- `10:00.0` 为 RTX 4060 Ti（驱动 `nvidia`）；
- `30:00.0` 为 AMD 4650G 核显（驱动 `amdgpu`）。

检查 `/dev/dri/by-path/` 设备路径映射：
```bash
ls -la /dev/dri/by-path/
```
```text
pci-0000:10:00.0-card -> ../card1    # NVIDIA 独显
pci-0000:30:00.0-card -> ../card2    # AMD 核显
```

> **注意（BIOS 避坑提示）**：  
> 若 `lspci` 未输出 AMD 核显，说明主板插入独显后默认禁用了核显。请重启按 `Del` 进入主板 BIOS，在 `Advanced` -> `NB Configuration`（或 `Chipset` / `GFX Configuration`）中：
> 1. 将 `Integrated Graphics` 设置为 **Forces** 或 **UMA Auto**；
> 2. 将 `Multi-Monitor`（多显示器输出）设为 **Enabled**；
> 保存重启即可重新激活核显。

---

### 第二步：物理拔插显示器信号线

这是最关键的物理隔离步骤：
1. **关机或拔出插在独立显卡（RTX 4060 Ti）背板上的 HDMI / DP 数据线**；
2. **将数据线直接插入机箱后部主板 I/O 面板上的 HDMI / DP 接口**（对应 AMD 4650G 核显输出）。

> 主板后置接口状态对应系统内核的 `/sys/class/drm/card2-HDMI-A-2` 或 `card2-DP-4`。插上后，核显输出口将从 `disconnected` 变为 `connected`。

---

### 第三步：即插即用！现代 Linux（Wayland）的极简切换逻辑与血泪避坑

很多人（包括早期的双显卡配置教程）习惯在 `/etc/environment` 中配置 `KWIN_DRM_DEVICES` 环境变量强制绑定指定显卡。**但在这里，我们踩出了一个直接导致黑屏死循环的实战大坑：**

> [!CAUTION] **血泪避坑：为什么设置 `KWIN_DRM_DEVICES` 导致系统反复重启黑屏？**  
> 在实战排查中，当我们尝试写入：  
> `KWIN_DRM_DEVICES=/dev/dri/by-path/pci-0000:30:00.0-card:/dev/dri/by-path/pci-0000:10:00.0-card`  
> 重启后 SDDM 登录界面死活进不去，反复崩溃重启黑屏！  
> **底层根因**：KWin 源码内部写死了使用**冒号 `:`** 作为多显卡设备路径的分隔符（Delimiter）。然而，Linux PCI 设备的 By-Path 规范命名天然包含冒号（例如 `pci-0000:30:00.0-card`）。  
> 结果 KWin 粗暴地按冒号切片，把路径切断成了：  
> - `/dev/dri/by-path/pci-0000`  
> - `30`  
> - `00.0-card`  
> 这些畸形路径在系统中根本不存在，导致 KWin 核心直接报出致命错误：  
> `kwin_wayland_drm: Failed to open drm device ... No suitable DRM devices have been found`  
> 桌面合成器彻底罢工！

#### 真正优雅的最优解：零配置（Zero Config）物理热感应

踩坑后我们果断把 `/etc/environment` 中的该环境变量注释掉，**结果发现根本不需要任何复杂配置！**

现代 Linux 内核（DRM/KMS 架构）和 KDE Plasma 6 Wayland 合成器的设备感知机制极为智能：
1. **无需配置任何显卡环境变量**（保持默认空置即可）；
2. 当你的 HDMI 数据线只连接在主板后置接口（核显）上时，DRM 子系统在启动时扫描发现：独立显卡的所有输出端均处于 `disconnected`（无物理连接），而 AMD APU 核显的输出端处于 `connected`；
3. **KWin Wayland 会自动将具有物理活跃连接的核显提升为 Primary DRM Device 启动**，所有桌面合成、Xwayland、应用硬件加速全部无缝由 AMD 开源 Mesa 驱动接管，独立显卡完全脱离图形渲染链条！

如果之前在 `/etc/environment` 里误配了相关参数，请务必注释清理：
```bash
# 务必注释，现代 Wayland 默认会自动探测物理连接的核显：
# KWIN_DRM_DEVICES=...
```

---

### 第四步：重启桌面服务并验证

完成接线并确保环境变量干净后，重启显示管理器（或直接重启机器）：

```bash
sudo systemctl restart sddm
# 或者：sudo reboot
```

重新进入图形桌面后，打开终端运行 `nvidia-smi` 验证：

```bash
nvidia-smi
```

你会看到令人舒适的**极致纯净状态**（以下为实机真实输出）：

```text
+-----------------------------------------------------------------------------------------+
| NVIDIA-SMI 580.196.07             Driver Version: 580.196.07     CUDA Version: 13.0     |
+-----------------------------------------+------------------------+----------------------+
| GPU  Name                 Persistence-M | Bus-Id          Disp.A | Volatile Uncorr. ECC |
| Fan  Temp   Perf          Pwr:Usage/Cap |           Memory-Usage | GPU-Util  Compute M. |
|                                         |                        |               MIG M. |
|=========================================+========================+======================|
|   0  NVIDIA GeForce RTX 4060 Ti     On  |   00000000:10:00.0 Off |                  N/A |
|  0%   36C    P8              7W /  175W |   14000MiB /  16380MiB |      0%      Default |
|                                         |                        |                  N/A |
+-----------------------------------------+------------------------+----------------------+

+-----------------------------------------------------------------------------------------+
| Processes:                                                                              |
|  GPU   GI   CI              PID   Type   Process name                        GPU Memory |
|        ID   ID                                                               Usage      |
|=========================================================================================|
|    0   N/A  N/A            4992      C   ./llama-server                        13990MiB |
+-----------------------------------------------------------------------------------------+
```

**实机验证的核心指标**：
- **`Disp.A`（Display Active）**：由原先的 `On` 彻底变为 **`Off`**；
- **图形进程（Type G）清零**：原先列表中的 `kwin_wayland`、`plasmashell`、`Xwayland`、`chrome`、`kitty` 等所有图形加速进程全部消失！
- **进程类型仅剩 `C`（Compute）**：当前显卡上唯一驻留的只有大模型推理服务 `./llama-server`（独占 13,990 MiB 算力显存）；
- **静默功耗暴降**：在没有推理任务时，独显待机功耗仅为 **7W**（原先带桌面时经常波动在 15W~25W），风扇静止，温度保持在 36℃ 低温。

---

## 收益兑现：大模型长上下文极限调优实战

显存彻底清空后，在 `docker-compose.yaml` 中，我们即可打破之前为了“防爆显存”而妥协的 70K 上下文限制。

### 1. 修改 `docker-compose.yaml`

```yaml
services:
  llama-cpp:
    restart: unless-stopped
    image: ghcr.io/ggml-org/llama.cpp:full-cuda
    ports:
      - "58080:58080"
    volumes:
      - ./models/:/models
    environment:
      - LLAMA_API_KEY=${LLAMA_API_KEY}
    command: >
      --server
      --port 58080
      --host 0.0.0.0
      -m /models/qwen-4/UD-IQ2_XXS/Qwen4-35B-A3B-UD-IQ2_XXS-00001-of-00002.gguf
      --mmproj /models/qwen-4/mmproj-BF16.gguf
      --image-min-tokens 1024
      -ngl 99
      -t 6
      -c 163840
      -fa on
      --cache-type-k q4_0
      --cache-type-v q4_0
      --cache-prompt
      --load-mode mmap
      --lazy-mode on
      -ot per_layer_token_embd=CPU
      --spec-type draft-mtp
      --spec-draft-n-max 2
      --batch-size 2048
      --ubatch-size 1024
      --jinja
      -np 1
      --reasoning off
      --chat-template-file /models/qwen-4/template.jinja
      --keep -1
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: all
              capabilities: [gpu]
    ipc: host
```

### 2. 实测梯度与最大上下文极限压测数据

我们在 RTX 4060 Ti 16GB 上对不同上下文规模进行了阶梯式实机压测（服务配置：Qwen4-35B-A3B UD-IQ2_XXS + BF16 视觉投影 + MTP 投机草稿采样 + `q4_0` 键值量化）：

| 测试阶梯 (`-c`) | 对应 Tokens 规模 | 实测显存占用 (`nvidia-smi`) | 剩余显存余量 | 推理实测结果 | 压测分析与状态说明 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **70K**（切换前上限） | 71,680 | 14,000 MiB / 16,380 MiB | 2,380 MiB | ✅ 完美运行 | 独显挂靠桌面时的保守妥协极限（预留防 OOM） |
| **100K** | 102,400 | 14,558 MiB / 16,380 MiB | 1,822 MiB | ✅ 完美运行 | 显存富余充足，KV 增量线性平稳 |
| **128K**（标准工业长文本） | 131,072 | 15,092 MiB / 16,380 MiB | 1,288 MiB | ✅ 完美运行 | 轻松跑满 128K 完整上下文 |
| **160K（最优稳定极限）** | **163,840** | **15,694 MiB / 16,380 MiB** | **686 MiB** | **✅ 完美通过** | **推理速度 ~57 t/s，安全余量恰好满足 CUDA 图调度缓冲** |
| 170K（超限临界） | 174,080 | 15,886 MiB / 16,380 MiB | 494 MiB | ❌ 崩溃报错 | 预留不足 500MB，长 Prompt 算子调度触发 `ggml_cuda_error` |

#### 深度解析：为什么最优极限锁定在 160K？
1. **4-bit KV Cache 显存线性斜率**：  
   从 71,680 到 102,400 Tokens（增量 30,720 Tokens），显存由 13,990 MiB 增至 14,548 MiB（净增 558 MiB）。  
   换算得出：在开启 `--cache-type-k q4_0 --cache-type-v q4_0` 时，**每 1,000 个上下文 Token 仅占用 18.16 MB 显存**！
2. **CUDA 图计算缓冲区（Compute Graph Workspace）的硬性要求**：  
   大模型推理并非“显存只要没塞满就能跑”。当并发处理长 Prompt 或批处理（`--batch-size 2048 --ubatch-size 1024`）时，CUDA 需要预留约 **500MB ~ 700MB 的动态算子临时显存空间**。
3. **安全边界**：  
   170K 时剩余仅 494 MiB，进入危险区间直接触发 `libggml-cuda.so` 内存越界中断；而 **160K (163,840)** 剩余 686 MiB，形成完美的动态安全缓冲区，高负载长文本推理始终稳如磐石。

---

### 3. 上下文与综合收益汇总对比

| 指标 | 切换前（独显带桌面） | 切换后（核显显示 + 独显算力） | 收益与变化 |
| :--- | :--- | :--- | :--- |
| **桌面常驻显存** | ~1.3 GB ~ 1.8 GB | **0 MB** | **释放 1.5 GB 物理显存** |
| **安全上下文长度 (`-c`)** | **70K (71,680)** | **160K (163,840)** | **上下文容量翻倍（+128%）** |
| **Token 生成吞吐 (tg)** | 存在微抖动，受前台窗口操作牵制 | **平均速度提升约 10% ~ 20%** | **显存带宽 100% 独享无争用** |
| **抗突发崩溃能力** | 脆弱（开视频/网页多开极易 OOM） | 绝对免疫（显存 100% 独占） | 永不因桌面操作闪退 |
| **推理首字延迟 (TTFT)** | 易受 KWin 垂直同步中断抢占 | 独立 PCIe/SM 独占运算 | 首字延迟更低且高度确定 |

---

### 4. 深度揭秘：为什么剥离桌面渲染后，Token 生成速度明显变快了？

在实测中，很多开发者还会敏锐地捕捉到一个意外惊喜：**关闭独显渲染后，大模型的 Token 生成速度（Text Generation Rate）竟然有了肉眼可见的提升！**

这并不是心理作用，而是有着极其坚实的底层硬件架构原理支撑：

#### 1. 显存总线带宽（Memory Bandwidth）从“争用”走向“独占”
大语言模型生成每个 Token 的过程（Decode 阶段）是典型的**内存带宽瓶颈（Memory Bandwidth Bound）**。以 RTX 4060 Ti 为例，其显存位宽为 128-bit，理论带宽仅为 **288 GB/s**。
- **切换前**：显示器以 60Hz 甚至 144Hz 刷新，GPU 的 Display Engine 必须每秒几十上百次从显存读取海量像素进行扫描输出（Scanout）；加之 Chrome 网页渲染、视频解码、IDE 动画，不断在显存总线上插队抢占带宽；
- **切换后**：所有的帧缓冲传输被物理转移至 CPU 与主板内存，4060 Ti 的整整 288 GB/s 显存总线带宽 **100% 全力伺候模型权重矩阵乘法与 KV Cache 读取**，生成瓶颈被大幅缓解。

#### 2. 避免了 32MB L2 Cache 严重污染（Cache Thrashing）
Ada Lovelace 架构（RTX 40系）的核心杀手锏之一就是配备了超大的 **32MB L2 Cache**。对于 Qwen4-35B 这种激活仅 3.8B 参数的稀疏 MoE 架构，海量的专家权重矩阵和当前上下文可以在 L2 Cache 中高频命中。
- 当独显渲染桌面时，高分辨率窗口贴图、光标图层、浏览器画面会疯狂挤占和刷新 L2 缓存行；
- 剥离显示后，32MB L2 缓存完全被大模型运算垄断，Cache 命中率大幅上升，带来了直接的生成加速。

#### 3. 彻底消除 GPU 硬件级微抢占（Hardware Context Preemption）
桌面合成器（KWin Wayland）拥有图形优先级，为了保证鼠标移动丝滑、窗口拖拽不掉帧，GPU 硬件调度器会定期打断 CUDA 正在运行的计算流（Compute Stream）来执行图形指令。
在无头算力模式下，没有了垂直同步（V-Sync）与图形中断的干扰，SM（流式多处理器）核心能够以最高算力饱和度持续满载运算。

---

## 常见疑问与避坑指南 (FAQ)

### Q1: 核显带桌面，日常办公写代码会卡顿吗？
**答：完全不会。**  
现代 CPU 的集成核显（如 AMD Vega 系列、Intel UHD 770 / Iris Xe 等）拥有非常强大的 2D/3D 图形加速引擎与视频硬件编解码单元（VPU）。日常 4K 60Hz 办公、看 B 站 4K 视频、运行 VS Code、打开几十个 Chrome 标签页都极其丝滑，且显存动态借用主板内存，毫无压力。

### Q2: 独显不接显示器，会触发能耗休眠或降频吗？
**答：不会。**  
在 Linux 下，只要有 Docker 容器或计算程序通过 CUDA 驱动调用显卡，显卡会自动进入工作频率（P0 / P2 算力状态）。为了确保最佳稳定性，还可以开启 NVIDIA 守护进程保活：
```bash
sudo nvidia-smi -pm 1
```

### Q3: 如果偶尔需要在这台机器上运行 3D 大型游戏怎么办？
**答：使用 PRIME 离屏渲染技术即可。**  
如果想用 4060 Ti 运行 3D 应用，而显示器依然插在核显上，只需在启动应用时添加环境变量进行“独显渲染、核显输出”：
```bash
__NV_PRIME_RENDER_OFFLOAD=1 __GLX_VENDOR_LIBRARY_NAME=nvidia vkcube
```
这样既享受了 4060 Ti 的强劲图形性能，又在不需要玩游戏时保持显存 100% 纯净给大模型使用。

---

## 总结

硬件的性能不仅取决于单颗芯片的峰值参数，更取决于**合理的系统级资源调度**。

通过将显示接口迁移到 CPU 核显，辅以 Linux Wayland 的设备优先级配置，我们以零硬件成本的方式为 RTX 4060 Ti 16GB 赎回了宝贵的 **1.5 GB 纯净显存**，成功将大模型的上下文长度从 70K 推升至 **160K 超长文本**，彻底解决了日常使用与本地 AI 任务之间的显存争抢痛点。
