# RTX 4060 Ti 16GB 批量视频转写实战：85 GB 课程视频 → 文本知识库（FunASR vs faster-whisper 选型 + 显存共存调优全纪录）

## 前言

手里有 88 GB 的 Java 后端学习资料（视频课为主，约 700 小时音频），想把它们压缩成 markdown 知识笔记，然后删掉 mp4 释放空间。难点在于：**AI 没法直接"看"视频**，必须先把语音转成文字。

本文完整记录在 RTX 4060 Ti 16GB 单卡机上，**与一个常驻的 35B 大模型推理服务共享显存**的前提下，用开源 ASR 批量转写 2400+ 个视频的全过程：方案选型、踩过的 5 个坑、最终的显存调度方案，以及实测性能数据。

---

## 硬件与环境

| 项目 | 规格 |
| --- | --- |
| GPU | NVIDIA GeForce RTX 4060 Ti 16GB（`sm_89`） |
| CPU | 12 核 |
| 内存 | 90 GB |
| 待转写内容 | 85 GB 视频，2477 个文件，约 700 小时中文课程音频 |
| 共存进程 | Basalt-Ada 推理服务（Qwen4-35B-A3B，常驻占用 10~15 GB 显存） |
| 软件栈 | Python 3.12（uv 管理虚拟环境）+ ffmpeg + FunASR 1.4.29 |

核心矛盾：**16 GB 显存，大模型服务已经吃掉一大半，ASR 只能"挤"**。

---

## 一、ASR 方案选型：为什么最终是 FunASR

### 候选方案实测对比

用同一段 5.3 分钟中文课程音频实测（且是在与另一个转写进程共享 GPU 的不利条件下）：

| 方案 | 架构 | 速度（实测） | 显存 | 中文质量 | 结论 |
| --- | --- | --- | --- | --- | --- |
| **SenseVoice-Small**（FunASR） | 非自回归 | **76x 实时** | ~1.2 GB | 好，自带标点 | ✅ 最终选择 |
| Paraformer-large（FunASR） | 非自回归 | 43x 实时 | ~1.8 GB | 好，但字间带空格、无标点 | 备选 |
| faster-whisper large-v3 | 自回归 | 15x 实时 | ~3 GB（int8_float16） | 好，带时间戳 | 慢 5 倍，弃用 |
| faster-whisper large-v3-turbo | 自回归 | 预计 60~100x | ~2 GB | 略降 | 未及测试即切换 |
| NVIDIA Parakeet-TDT | FastConformer+TDT | 极快 | ~1.5 GB | ❌ 英语only | 不适用 |

关键结论：

1. **中文内容优先选非自回归（NAR）模型**。Whisper 系是自回归架构（逐 token 解码），速度天花板低；SenseVoice 一次性并行输出全部文字，快一个数量级。
2. **SenseVoice-Small 自带标点和情绪/事件标签**（`<|zh|><|NEUTRAL|><|Speech|>`，正则一行去除），对"转写完让 LLM 总结"的场景特别友好——有标点的文本总结质量明显更高。
3. Paraformer 精度也不差，但输出字间带空格且无标点，后处理麻烦。

### 安装要点（国内网络）

```bash
uv venv --python 3.12
uv pip install faster-whisper funasr kaldi-native-fbank torch \
  -i https://mirrors.aliyun.com/pypi/simple/
```

两个必踩的坑：

- **FunASR 需要 fbank 后端**：要么装 torchaudio，要么装 `kaldi-native-fbank`（后者更轻）。不装会报 `torchaudio is not installed and neither is the kaldi-native-fbank fallback backend`。
- **faster-whisper 与新版 PyAV 不兼容**：PyAV 19 移除了 `av.open()` 的 `metadata_errors` 参数，而 faster-whisper 还在传。临时补丁：

```python
import av
_orig = av.open
av.open = lambda f, mode="r", metadata_errors=None, **kw: _orig(f, mode=mode, **kw)
```

另外新版 faster-whisper 移除了 `transcribe(batched=...)` 参数，传了会直接报错。

---

## 二、显存共存：让 35B 大模型和 ASR 同卡运行

### 第一版方案：faster-whisper 硬挤 → 连续 OOM

最初计划保留 Basalt-Ada 服务（占 15.2 GB），只用剩的 1 GB 跑 ASR。结果 whisper large-v3 连 medium 都加载不进去，`CUDA failed with error out of memory`。

结论：**1 GB 残量连 CUDA context 初始化都勉强，此路不通。**

### 第二版方案：Basalt-Ada 弹性显存（vram-elastic）

Basalt-Ada 原生支持运行时借还显存，两个参数：

- `--vram-elastic`：专家缓存按 512 MiB 分段管理，之后可通过 HTTP 接口动态缩放；
- `--vram-reserve-mib N`：预留 N MiB 显存不分配。

在 `basalt_config.json` 加顶层 `engine` 块：

```json
{
  "version": 2,
  "models": [ ... ],
  "engine": {
    "vram_elastic": true,
    "vram_reserve_mib": 3072
  },
  "server": { ... }
}
```

重启后，转写期间随时可以借还显存，**大模型服务全程不用停**：

```bash
# 借出：让 basalt 只留 5 GB，把其余还给 ASR
curl -X POST -H "Authorization: Bearer $KEY" -H "Content-Type: application/json" \
  -d '{"reserve_mib": 5120}' http://127.0.0.1:58080/v1/vram

# 归还：恢复启动时的预留
curl -X POST ... -d '{"reserve_mib": null}' http://127.0.0.1:58080/v1/vram
```

实测效果：basalt 从 15.2 GB 降到 10.5~11 GB，专家缓存相应缩小（6.4 GB → 2~4 GB），服务吞吐略降但功能完整。

### 第三版方案（最终）：单管线 + 分块推理

换 FunASR 后仍然反复 OOM，排查发现两个根因：

1. **VAD 对整段音频一次性建特征**：一个 1 小时的视频峰值要 4.5 GB+ 显存；
2. **双转写进程互相挤压**：两个 SenseVoice 实例各涨到 2.5 GB+，叠加 basalt 后总有一方爆掉。

最终解法三件套：

```bash
# 1. 显存碎片治理（PyTorch 官方推荐）
export PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True

# 2. 音频分块：每 5 分钟一块（ffmpeg -ss/-to 切块，块间留 1s 重叠防切断句子），逐块推理再拼接文本
#    峰值显存从 4.5 GB 压到 ~1 GB

# 3. 双管线改单管线：顺序转写所有目录，独占显存
#    每个视频处理完 torch.cuda.empty_cache() 归还缓存
```

分块转写核心代码：

```python
CHUNK_S = 300  # 每块 5 分钟

def chunk_wav(wav):
    """按 CHUNK_S 切块，块间留 1s 重叠避免句子被切断"""
    dur = get_duration(wav)
    if dur <= CHUNK_S + 5:
        return []                      # 短视频不切
    parts, t = [], 0.0
    while t < dur:
        end = min(t + CHUNK_S, dur)
        out = cut_wav(wav, t, end)     # ffmpeg -ss t -to end
        parts.append(out)
        if end >= dur:
            break
        t += CHUNK_S - 1               # 1s 重叠
    return parts
```

---

## 三、批量转写脚本要点

完整脚本见附件思路，核心设计：

1. **断点续跑**：扫描目标目录，已有同名 `.txt` 的视频自动跳过（`--force` 覆盖）。中断随时续，不重复烧 GPU；
2. **ffmpeg 抽音频**：`ffmpeg -i xx.mp4 -ar 16000 -ac 1 -vn xx.wav`，只留 16k 单声道（ASR 标准输入），转完即删临时 wav；
3. **FunASR 调用参数**：

```python
from funasr import AutoModel
model = AutoModel(model="iic/SenseVoiceSmall", device="cuda:0")
res = model.generate(
    input=wav, batch_size_s=300,
    vad_model="fsmn-vad", vad_kwargs={"max_single_segment_time": 30000},
)
text = TAG_RE.sub("", res[0]["text"])   # 去除 <|zh|><|NEUTRAL|> 等标签
```

4. **模型下载走国内源**：FunASR 默认走 ModelScope，国内速度 20+ 文件/秒，无需配置镜像；
5. **进度监控**：独立的 `progress.sh`，统计各目录 `视频数/txt数/完成度`、运行中进程、最近完成记录、GPU 状态——转写挂机时随时一眼看清进度。

---

## 四、实测性能数据

| 指标 | 数值 |
| --- | --- |
| 平均转写速度 | **104x 实时**（区间 85~122x，即 1 小时视频 35 秒转完） |
| 单视频峰值显存（分块后） | ~1 GB（分块前长视频达 4.5 GB+） |
| 与 basalt 共存时 basalt 占用 | 10.5~11 GB（原 15.2 GB） |
| 已验证转写量 | 693 个视频 / 154 小时音频，**0 失败** |
| 全量预估（700 小时） | **约 7 小时挂机完成** |

速度对比链条：whisper large-v3 15x → SenseVoice 共享 GPU 76x → 单管线独占 104x。

---

## 五、经验总结（避坑清单）

1. **中文批量转写直接上 FunASR SenseVoice-Small**，不要从 whisper 开始绕路——快 5 倍、省显存、自带标点，三项全占；
2. **16 GB 卡上"共存"的正确姿势是动态借还显存**，而不是一开始就把预留算死。Basalt-Ada 的 `POST /v1/vram` 这类运行时调节接口非常关键；
3. **双 GPU 进程跑小模型往往不如单进程**：Whisper/SenseVoice 解码计算密度低，GPU 利用率早就满了，双进程只会互相抢显存引发 OOM；
4. **长音频必须分块**：VAD/特征提取的显存开销随音频长度线性增长，5 分钟分块 + 1 秒重叠是安全线；
5. **`expandable_segments:True` 是双进程场景的保命参数**，PyTorch 默认分配器的碎片在紧平衡的显存环境下是致命的；
6. **断点续跑 + 进度脚本是挂机任务标配**：2400 个视频的转写中途必然要人离开，重启后能自动跳过已完成的才能安心挂机；
7. **主循环容错必须覆盖每一个 IO 点**：早期脚本把 `ffmpeg` 抽音频放在主循环的 try 之外，结果几个 `.ts` 源码文件（被误判为视频）和一个 AAC 音频损坏的视频先后把长任务整段带崩。教训是：任何单文件处理异常都应 `except: log + continue`，绝不能让单个坏文件终止批处理；
8. **扩展名不可靠，需按内容判断**：`.ts` 既可以是 MPEG-TS 视频，也可以是 TypeScript 源码。用 ffmpeg/ffprobe 检测音视频流是否存在，比看后缀靠谱；
9. 国内环境所有下载先走镜像（PyPI 用阿里云、HF 用 hf-mirror、模型走 ModelScope），官方源能卡到你怀疑人生。

---

## 附：本次用到的完整命令

```bash
# 环境
uv venv --python 3.12
uv pip install funasr kaldi-native-fbank torch -i https://mirrors.aliyun.com/pypi/simple/

# basalt 配置（basalt_config.json 加 engine 块后重启）
# "engine": {"vram_elastic": true, "vram_reserve_mib": 5120}

# 转写期间动态借显存
curl -X POST -H "Authorization: Bearer $KEY" -H "Content-Type: application/json" \
  -d '{"reserve_mib": 5120}' http://127.0.0.1:58080/v1/vram

# 批量转写（自动跳过已完成的 txt）
PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True \
  python transcribe_sensevoice.py "/path/to/视频目录"

# 进度查看
./progress.sh
```

> 测试时间 2026-12；FunASR 1.4.29 / PyTorch 2.15.0+cu132 / ffmpeg 8.0