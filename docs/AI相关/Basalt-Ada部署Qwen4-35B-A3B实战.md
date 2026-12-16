# RTX 4060 Ti 16GB 本地推理新玩法：Basalt-Ada 部署 Qwen4-35B-A3B 全纪录（GGUF 本地转换 + DFlash 2 投机解码 + 磁盘选位调优）

## 前言

继《Docker Compose 部署 Qwen4-35B-A3B》一文的 llama.cpp 路线之后，这次换一个完全不同思路的推理引擎：**Basalt-Ada**——专为 NVIDIA Ada Lovelace（`sm_89`，RTX 40 系）显卡打造的 Basalt 分支，基于上游 v0.7.3。

它和 llama.cpp 最大的区别在于对 MoE 模型的处理哲学：**装不进显存的专家权重（experts）不强行塞，而是放在系统内存里按需调度**，配合自适应专家缓存、投机解码（DFlash 2）和 n-gram 表（PLE/Engram）外置等机制，专门解决"16GB 显存跑大 MoE"的尴尬。

本文完整记录在 RTX 4060 Ti 16GB 单卡机上，用本地已下载的 GGUF **零下载模型本体**完成部署、实测性能基线、注入官方 DFlash 2 投机解码器、以及一个反直觉的磁盘选位调优，最终解码速度从 61 t/s 一路提到 **95+ t/s（对话）/ 212 t/s（结构化输出）** 的全过程。

---

## 硬件与环境

| 项目 | 规格 |
| --- | --- |
| GPU | NVIDIA GeForce RTX 4060 Ti 16GB（`sm_89`） |
| CPU | AMD Ryzen 5 PRO 4650G，6 核 |
| 内存 | 90 GB DDR4 |
| 磁盘 | 两块 NVMe：`/home`（ext4，Direct IO 实测 2.3 GB/s）与 `/mnt/win/f`（NTFS/fuseblk，实测 986 MB/s） |
| 系统 | Linux x86_64 |

模型本体使用本地已有的 **Qwen4-35B-A3B abliterated UD-Q4_K_M GGUF**（Unsloth 量化，2 个分卷共 34 GB），全程**不下载模型本体**，只下载了一个 790 MB 的投机解码器。

---

## 第一阶段：从 GGUF 本地转换 .basalt 包

Basalt-Ada 不认 GGUF，模型必须先转换成自己的 `.basalt` 格式。上游仓库自带转换器（`tools/convert/convert.py`），用本地 GGUF 转换的要点：

```bash
# 用仓库 venv 的 Python 3.13 运行转换器（系统 Python 3.14 缺依赖）
PY=runtime/install/.venv/bin/python
CONVERT=upstream/Basalt-Ada-raw/tools/convert/convert.py

$PY "$CONVERT" --gguf Qwen4-35B-A3B-UD-Q4_K_M-00001-of-00002.gguf \
  --mmproj mmproj-BF16.gguf --compat-bf16 \
  --out Qwen4-35B-A3B-UD-Q4_K_M.basalt --force
```

两个坑值得记录：

1. **必须带 `--compat-bf16`**：UD 量化的超连接（hyper-connection）/SSM 小张量是 Q8_0，而引擎要求这些张量是 BF16，不加会直接报错。
2. **分片 GGUF 的命名必须严格匹配 `-00001-of-00002.gguf` 格式**：转换器靠文件名定位后续分卷，改名或放错目录会报"shard 1 of 2 but its name has no -00001-of-0000N"。

转换耗时约 7 分钟，产物 34.2 GiB。启动配置 `basalt_config.json`：

```json
{
  "version": 2,
  "models": [{
    "model": "/mnt/win/f/AI_MODEL/qwen-4/basalt/Qwen4-35B-A3B-UD-Q4_K_M.basalt",
    "alias": "qwen4-35b-a3b-q4km",
    "gpu": "0",
    "kv": "int8",
    "max-context": 262144,
    "vision": "dynamic"
  }],
  "server": { "host": "0.0.0.0", "port": 58080 }
}
```

服务以 OpenAI + Anthropic 双协议 API 启动（`basalt serve --config ... --api-key-file ...`），监听 `0.0.0.0:58080`。

---

## 第二阶段：实测基线——61 t/s 的真相

用自带的 `basalt-bench` 跑标准测试（16K/32K prefill + conv/struct/prose 三种解码 fixture，两轮取均值）：

| 测试 | 结果 |
| --- | ---: |
| 解码 conv（对话） | 61 ± 2 t/s |
| 解码 struct（结构化输出） | 64 ± 1 t/s |
| 解码 prose（散文） | 62 ± 1 t/s |
| Prefill 16K | 1,977 t/s（冷）～ 4,302 t/s（热） |
| Prefill 32K | 3,683 t/s |

这个速度和官方文档里 RTX 5090 的数字（无投机 313 t/s、DFlash 2 对话 445 t/s）差距巨大。扒了代码和引擎日志，找到三个原因：

### 1. 本地转换的包没有投机解码器（drafter）

Unsloth 的 GGUF 其实**自带**一个 next-n 草稿层（blk.40，30 个张量），但 Basalt-Ada 的转换器在 `drop_nextn()` 里按设计把它**丢弃**了：

```
note: blocks blk.40 are the GGUF's next-n draft layer (30 tensors): left out;
the pack has 40 layers and takes its drafter from --sections-from, if given
```

引擎日志里满屏 `drafts accepted 0 of 0`、配置行 `spec=0`——投机解码根本没启动。

而且"GGUF 自带的草稿层"这条路走不通：`--mtp-source` 只接受 Flash-Next 宽度（H=2560、512 专家）的 BF16 清单，Qwen4-35B 是 2048 宽 / 256 专家，转换器在 `convert.py` 里直接拒绝；GGUF 路线只支持用 `--sections-from` 从官方 `.basalt` 包复制 drafter 章节，本地没有官方包。**结论：要么下载官方包/草稿器，要么没有 drafter。**

### 2. 专家权重被切到内存，PCIe 成为瓶颈

Qwen4-35B-A3B 的专家约 18.8 GiB，16GB 显存装不下，引擎自适应分层：

```
experts live in VRAM 12.1 GiB (65%), RAM 6.7 GiB (35%), file (SSD) 0.0 GiB
PCIe probe: 6.7 GB/s host->device
```

每生成一个 token 都要从内存拉冷专家，而这台机器的 PCIe 只有 6.7 GB/s、内存读带宽实测仅 25.1 GB/s——**带宽封顶了 60 t/s 的上限**，这才是真正的瓶颈，不是算力。

### 3. CPU 无 AVX-512

`warning: this CPU has no AVX-512: the expert kernels run on AVX-2`，内存侧专家计算也打了折扣。

---

## 第三阶段：注入 DFlash 2 投机解码器——解码 3 倍提升

既然 GGUF 路线带不了 drafter，官方路线里最合适的是**只下载 drafter 本体**：RadixArk 发布的 `Qwen4-35B-A3B-Dflash2`（一个 5 层 DFlash2DraftModel，BF16 safetensors，**仅 790 MB**——不是整个模型）。

```bash
# 1. 下载 drafter（790 MB + 2KB config）
hf download RadixArk/Qwen4-35B-A3B-Dflash2 config.json model.safetensors \
  --local-dir dflash2/

# 2. 复制一份包，注入 drafter（--into 原地追加 dflash2 章节，其他章节不动）
cp Qwen4-35B-A3B-UD-Q4_K_M.basalt Qwen4-35B-A3B-UD-Q4_K_M-dflash2.basalt
$PY "$CONVERT" --drafter dflash2/ \
  --into Qwen4-35B-A3B-UD-Q4_K_M-dflash2.basalt \
  --undo-dir undo-q4km-dflash2        # 保留回滚能力（--roll-back 可逐位还原）
```

注入后包从 14 个章节变为 15 个，新增 `dflash2` 章节 549 MB：block=8（每次投机 8 个 token）、目标层 19/23/27/31/35、滑动窗口 2048、`mask_token_id=248077`、候选选择器 rank 256 / top_k 16。引擎日志确认：`drafts accepted 646 of 1016`，草稿开始工作，且投机解码数学上保证输出与不开草稿逐位一致。

重跑 benchmark，同一台机器、同一个主模型：

| 测试 | 原包（无 drafter） | +DFlash 2 | 提升 |
| --- | ---: | ---: | --- |
| 解码 conv | 61 t/s | **88 t/s**（接受率 64%，草稿长 2.29） | +44% |
| 解码 struct | 64 t/s | **210 t/s**（接受率 92.7%，草稿长 6.76） | **+228%** |
| 解码 prose | 62 t/s | **74 t/s**（接受率 60.4%，草稿长 1.46） | +19% |
| Prefill 32K | 3,683 t/s | 4,312 t/s | +17% |

**为什么结构化输出提升最夸张**：DFlash 2 的加速完全取决于草稿接受率。JSON/代码这类高度可预测的输出，草稿几乎全中（92.7%），8 个草稿 token 平均 6.76 个被接受，等于一次验证产出 7 个 token；而自然语言（conv/prose）接受率只有 60% 左右，草稿长 1.5～2.3，加速有限。**用这个引擎跑结构化任务（函数调用、JSON 提取、代码生成）收益最大。**

---

## 第四阶段：磁盘选位调优——反直觉的性能陷阱

部署过程中发现加载异常慢：21.4 GiB 权重加载了 50～82 秒，折合 mmap 随机读只有约 310 MB/s，远低于 NVMe 水平。而模型放在 `/mnt/win/f`（一块 **NTFS 盘**，经 fuseblk 挂载）。

用 Direct IO 实测两块盘的冷读吞吐：

```
/mnt/win/f（NTFS）：986 MB/s
/home （ext4）    ：2.3 GB/s     ← 快 2.3 倍
```

把同一个 35GB 包复制到 `/home` 下的 ext4 盘，重新 benchmark（SHA-256 校验一致）：

| 测试 | F 盘（NTFS） | /home（ext4） | 提升 |
| --- | ---: | ---: | --- |
| 模型加载 | 50～82 s | **15 s** | 3～5 倍 |
| 解码 conv | 86.7 t/s | **95 ± 6 t/s** | +10% |
| 解码 struct | 209.5 t/s | 212 ± 1 t/s | 持平 |
| 解码 prose | 76.2 t/s | **85 ± 3 t/s** | +11% |
| Prefill 16K（冷） | 1,766 t/s | **4,055 ± 419 t/s** | **+130%** |
| Prefill 32K | 4,302 t/s | 4,335 t/s | 持平 |

**原因**：Basalt 的专家和 PLE（n-gram 表）都是 mmap 读文件。冷启动、新专家回填、长 prompt 的 chunk 流式读取全靠磁盘。对话类文本每步都可能触发冷专家拉取，被 NTFS 的慢速随机读拖累最明显；结构化输出因为草稿命中率高、专家复用好，基本免疫。Prefill 16K 第一次冷读时差距最大（1,766 vs 4,000+ t/s）。

**经验总结：MoE 模型的推理性能，磁盘不是"加载一次就完事"的事——专家/PLE 表的运行时随机读性能直接计入每 token 延迟。NTFS 挂载盘、机械盘、慢 U 盘都不适合放 `.basalt` 包。**

把配置指向新路径、重启服务后，实测验证：

- 模型加载 17.9 秒（对比旧路径 82 秒）
- 启动日志 `spec=8`（旧包 `spec=0`），草稿生效
- 真实请求：`tg=96 97.4t/s acc=60% dl=2.2`
- 124K 长 prompt 预填充：`pp=124282 29.5s 4210t/s`（旧路径 F 盘上 141K prompt 只有约 1,800 t/s，**快了一倍多**）

---

## 第五阶段：性能全景与极限分析

三步优化叠加后的完整成绩（同一台 4060 Ti 16GB）：

| 优化步骤 | conv | struct | prose | 加载 |
| --- | ---: | ---: | ---: | ---: |
| 基线（GGUF 本地转换，无 drafter） | 61 t/s | 64 t/s | 62 t/s | 82 s |
| +DFlash 2 drafter | 88 t/s | 210 t/s | 74 t/s | 77 s |
| +迁移到 ext4 盘 | **95 t/s** | **212 t/s** | **85 t/s** | **15 s** |

**还能再快吗？** 有，但都有代价：

- `--ple-io ram`（n-gram 表锁进内存，多占约 10.7 GB RAM）：对话/散文再 +5～10%，结构化输出几乎不变；
- 换 IQ2_XXS 包（本地已有 GGUF，未测）：专家更小、更多驻留显存，可省 PCIe 往返，但精度下降明显；
- 换 5090 级别的卡：专家 65% 驻显存的场景下，算力提升对解码瓶颈（PCIe/RAM 带宽）帮助有限，文档里 5090 的 445 t/s 主要赢在 DFlash 2 的接受率和更大显存缓存。

**这台机器的物理上限**：解码速度被"每 token 要搬运多少字节"封顶——35% 专家在内存（PCIe 6.7 GB/s）+ CPU 无 AVX-512。想突破只能减小专家体积（更激进量化）或加大显存（换卡）。

---

## 与 llama.cpp 方案的横向对比

同为 4060 Ti 16GB + Qwen4-35B-A3B（不同量化）：

| 方案 | 解码 | 优势 | 劣势 |
| --- | --- | --- | --- |
| llama.cpp + IQ2_XXS（前文，Docker） | 75 t/s | 专家全卸载显存、生态成熟 | 量化最激进（IQ2_XXS）、无 DFlash 2 级别投机 |
| Basalt-Ada + Q4_K_M + DFlash 2（本文） | 95 t/s（对话）/ 212 t/s（结构化） | 量化更轻（Q4_K_M）、投机解码强、256K 上下文 | 依赖 RAM/PCIe 带宽、Windows/NTFS 盘是坑 |

两者定位不同：llama.cpp 方案把一切塞进显存吃算力；Basalt-Ada 用"内存分层 + 投机解码"吃带宽和调度。**如果你的主要负载是结构化输出（Agent/JSON/代码），Basalt-Ada 的 DFlash 2 路线明显更香；如果显存紧张且偏好纯显存方案，llama.cpp 的 IQ2 路线更稳。**

---

## 常用命令备忘

```bash
# 启动 / 停止
./scripts/start.sh
./scripts/stop.sh

# API 调用（OpenAI 兼容）
curl http://127.0.0.1:58080/v1/chat/completions \
  -H "Authorization: Bearer <API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{"model":"qwen4-35b-a3b-q4km","messages":[{"role":"user","content":"你好"}],"max_tokens":100}'

# 标准 benchmark（必须带 cuBLAS 路径，否则引擎起不来）
export LD_LIBRARY_PATH="/usr/local/lib/ollama/cuda_v13:${LD_LIBRARY_PATH:-}"
runtime/install/bin/basalt-bench --model <PACK.basalt> -p 16384,32768 -t conv,struct,prose -r 2 --seed 7

# 注入 drafter（原地追加，可回滚）
python convert.py --drafter dflash2/ --into PACK.basalt --undo-dir undo/
python convert.py --roll-back --into PACK.basalt --undo-dir undo/
```

---

## 总结

1. **GGUF → .basalt 本地转换可行**，但要带 `--compat-bf16`，且 GGUF 路线天然没有 drafter；
2. **DFlash 2 投机解码器是最大杠杆**（790 MB 下载换 44%～228% 解码提升），结构化输出收益最夸张；
3. **磁盘选位影响远超想象**：NTFS 挂载盘上 mmap 随机读慢 2.3 倍，冷 prefill 直接减半，务必放 ext4/NVMe 本地盘；
4. MoE 的解码上限由**带宽**决定（PCIe + RAM + 磁盘），不是算力——调优前先测自己的 `PCIe probe` 和 `RAM read`，再决定往哪个方向使劲。

完整可复现：上游仓库 `KurrynDev13/Basalt-Ada` + 本地 Unsloth GGUF + RadixArk Dflash2，三步走完后 4060 Ti 16GB 跑 Qwen4-35B-A3B 对话 95 t/s、结构化 212 t/s、256K 上下文、OpenAI/Anthropic 双协议 API，全部离线可用。