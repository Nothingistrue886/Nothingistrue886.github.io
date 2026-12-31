---
layout: post
title: 一次 Qwen3-Embedding-0.6B CUDA OOM 排查：同一个模型，为什么显存占用差这么多？
slug: embedding-cuda-oom-transformers-dtype-bf16
categories: [AI 工程]
description: 复盘个人 RAG 知识库容器实验中 Qwen3-Embedding-0.6B 的 CUDA OOM 排查：定位 transformers 依赖版本差异导致的默认加载精度变化，显式切换 bfloat16 降低显存占用，并评估对存量历史向量召回的影响
keywords: Qwen3-Embedding-0.6B, Embedding, CUDA OOM, PyTorch, Transformers, SentenceTransformers, bfloat16, 显存优化
---

在搭建个人 RAG 知识库检索实验时，写了一个基于 FastAPI 和 SentenceTransformers 的向量服务 `demo-embedding`，托管开源模型 `Qwen/Qwen3-Embedding-0.6B`（输出 1024 维向量），供知识库 Demo `demo-rag` 调用。服务部署在一个限制了 `3 GiB` GPU 显存切分配额的远程容器里，节点显卡为 NVIDIA L20。

测试长文档导入与检索时，`demo-rag` 偶发请求失败。翻看 `demo-embedding` 容器的 `stderr` 日志，找到了报错：

```text
HTTP 500: {"detail": "Embedding generation failed: CUDA out of memory.
Tried to allocate 26.00 MiB. GPU 0 has a total capacity of 3.00 GiB
of which 14.00 MiB is free."}
```

进容器跑 `nvidia-smi`，分配的 `3 GiB` 显存配额几乎见顶，空余只剩几 MiB 到几十 MiB。报错里的 `26.00 MiB` 只是显存见底后最后一次失败的申请。可一个 `0.6B` 的模型，为什么会把 `3 GiB` 配额几乎占满？

> 本文实验基于 `PyTorch 2.7.x`、`transformers 4.56.1` 与 `5.x`、`sentence-transformers 5.1.0` 与 `6.x` 以及开源模型 `Qwen/Qwen3-Embedding-0.6B`（`config.json` 声明 `"torch_dtype": "bfloat16"`）。远程节点显卡为 NVIDIA L20，本地测试节点为 Tesla T4，两处容器均限制 `3 GiB` 显存配额。

# 一、同一个模型，本地显存占用却低得多

拿到报错后，先在本地搭了一套近似容器：挂同一份 `Qwen3-Embedding-0.6B` 权重、配同样的 `3 GiB` 显存配额，用和远程完全一致的裸加载写法启动服务：

```python
# 示意，非完整服务实现
from sentence_transformers import SentenceTransformer

model = SentenceTransformer("/models/embedding/Qwen3-Embedding-0.6B")
```

结果显存占用对不上：远程容器接近 `3 GiB`，本地空载却只有 `1.2 GiB` 左右。在本地查了一下模型参数类型，实际加载出来的是 `torch.bfloat16`。

两边模型目录的权重文件大小（约 `1.2 GB`）和 `config.json` 完全一致，配置里都明确写着 `"torch_dtype": "bfloat16"`。按 `0.6B` 参数量算一笔理论权重账：

```text
FP32（每参数 4 字节）：6e8 × 4 bytes ≈ 2.24 GiB
BF16（每参数 2 字节）：6e8 × 2 bytes ≈ 1.12 GiB
```

这只算参数本身，还没算 CUDA 上下文和中间张量，但方向已经很明显：本地落在 16 位精度档位，远程则更接近 `FP32` 的体量。

原本想在远程容器里直接确认模型参数的真实 `dtype`，但服务启动日志里没打印精度，`nvidia-smi` 也看不到张量类型。当时进容器另起了一条 Python 命令去加载同一路径的模型并打印参数类型，结果新进程独立又把整份权重加载了一遍，把本就资源吃紧的容器直接弄重启了。

没法在原进程里直接拿字面证据，只能回头按排除法对照两边的差异：模型权重和 `config.json` 是一样的，裸加载代码也是一样的，既然都没显式指定精度，默认行为就很可能取决于框架版本。顺着这个思路，进两边容器执行 `pip list` 对比了实际安装的依赖版本。

# 二、依赖版本不同，默认加载精度也变了

对比两边容器内实际安装的 Python 包，差异立刻暴露出来：

| 依赖包 | 远程容器 | 本地容器 |
| :--- | :--- | :--- |
| `transformers` | `4.56.1` | `5.x` |
| `sentence-transformers` | `5.1.0` | `6.x` |

翻开项目里的 `requirements.txt`，核心依赖写的是宽松的下界约束：

```text
transformers>=4.51.0
sentence-transformers>=2.7.0
```

远程容器镜像构建时间更早，装的是 `transformers 4.56.1`；本地后来重新构建镜像时，`pip` 自动拉取了最新的大版本 `transformers 5.x`。

把加载链路串起来，两边的显存差异就说得通了：

```text
SentenceTransformer(model_path)          # 未传 model_kwargs
  └─> AutoModel.from_pretrained(...)     # 底层由 transformers 决定默认 dtype
        ├─ transformers 4.x (4.56.1) ──► 默认使用 PyTorch 全局精度 torch.float32
        └─ transformers 5.x          ──► 默认 dtype="auto"，按 config.json 加载 bfloat16
```

`SentenceTransformer` 底层调用 `AutoModel.from_pretrained` 加载骨干网络 [4]。在 `transformers` v4（含 `4.56.x`）里，调用方不显式传 `dtype` 时默认按 `torch.float32` 加载，不会自动采用 `config.json` 里的 `bfloat16` [1][2]；到了 `transformers` v5，官方把 `from_pretrained` 的默认 `dtype` 改为 `"auto"`，未指定精度时会优先按模型配置加载 [3]。

为了验证这个判断，把本地 `requirements.txt` 钉回 `transformers==4.56.1` 和 `sentence-transformers==5.1.0`，保持裸加载代码不变。重建镜像启动后，本地空载显存果然升到了 `2384 MiB / 3072 MiB`，与 `FP32` 的权重体量吻合。结合版本行为与本地复现，可以推断远程容器是以 `FP32` 加载模型的（未在原运行进程内直接验证）。

顺手在对齐后的本地环境测了一次长文本 OOM：在 `3072 MiB` 配额下用单条约 `1000` 字符长文本测到峰值约 `2700 MiB`，并未直接报错（本地 T4 与远程 L20 的驱动和基础开销略有差异）；将配额临时收紧到 `2600 MiB` 后，同样请求稳定复现了 `CUDA out of memory`。

# 三、显式指定 BF16，把常驻显存降下来

原因基本清楚后，解决思路很直接：锁住核心依赖版本，并在加载模型时显式指定 `bfloat16`，不再依赖框架默认行为。`Qwen3-Embedding-0.6B` 本身就是按 `bfloat16` 保存的，远程节点使用的 NVIDIA L20 也原生支持 BF16 Tensor Core 加速。

同时加一个环境变量 `MODEL_DTYPE` 做兜底开关，默认走 `bfloat16`，并在启动日志里把实际加载到的 `dtype` 和 `device` 打出来。因为本地测试卡是 Tesla T4，跑 `bfloat16` 明显偏慢，本地调试时就可以通过这个环境变量临时切到 `float16`（需要对照或回退时也能随时切回 `float32`）：

```python
# 示意，非完整服务实现
import logging
import os
import torch
from sentence_transformers import SentenceTransformer

log = logging.getLogger(__name__)

_DTYPE_MAP = {
    "bfloat16": torch.bfloat16,
    "bf16": torch.bfloat16,
    "float16": torch.float16,
    "fp16": torch.float16,
    "float32": torch.float32,
    "fp32": torch.float32,
}

def load_embedding_model(model_path: str) -> SentenceTransformer:
    dtype_name = os.getenv("MODEL_DTYPE", "bfloat16").strip().lower()
    if dtype_name not in _DTYPE_MAP:
        raise ValueError(f"Unsupported MODEL_DTYPE: {dtype_name}")

    target_dtype = _DTYPE_MAP[dtype_name]
    # transformers >= 4.56.0 推荐使用 dtype，更老版本需使用 torch_dtype
    model = SentenceTransformer(
        model_path,
        model_kwargs={"dtype": target_dtype},
    )
    first_param = next(model.parameters())
    log.info(
        "Embedding model loaded: path=%s, dtype=%s, device=%s",
        model_path,
        first_param.dtype,
        first_param.device,
    )
    return model
```

这里有一个版本细节：`transformers` 从 `4.56.0` 起将 `from_pretrained` 的参数名从 `torch_dtype` 统一改为 `dtype` [2]。如果镜像已经确认在 `4.56.0` 及以上，直接写 `dtype` 可以避免弃用告警；仍需兼容更早版本时则保留 `torch_dtype`。

切换到 `bfloat16` 后，显存空间的变化比较直观：

- **理论权重体积**：对 `0.6B` 模型，权重从 `FP32`（约 `2.24 GiB`）降到 `BF16`（约 `1.12 GiB`），参数存储体积减半。
- **本地实测水位**：在 `3072 MiB` 配额下，此前对齐依赖后的 `FP32` 空载读数为 `2384 MiB`；切换 `BF16` 并完成批量评估请求后的显存读数为 `1615 MiB`，剩余可用显存余量 `1457 MiB`。需要注意，这两次读数的采样阶段和负载不同（前者为空载，后者已跑完批量推理），差值不能直接当作实际节省量，但推理可用余量确实宽裕了很多。

半精度降的是常驻占用，如果单次请求传入过长文本或过大批次，中间激活张量依然可能超过显存上限，后续仍需配合输入截断和 `batch_size` 限制一起约束。

# 四、切 BF16 后，存量历史向量召回有差异吗

显存降下来之后，紧接着要回答一个更实际的问题：向量库里已经存着一批历史向量，切换推理精度后，用新生成的 `BF16` 向量去检索旧底库，召回结果会不会跑偏？需不需要全量重刷？

服务在返回前会把结果统一转成 `float32`，沿用原有的接口和存储格式。出口格式没变，不代表向量数值没变：`BF16` 前向计算的舍入误差，转回 `float32` 也补不回来，所以兼容性评估仍然要做。

评估的做法不需要同时维护两套服务：从向量库抽出一批历史文档的正文和存量向量落盘，再用 `BF16` 服务对同一批正文重新生成向量，做两项对比：

1. 逐条计算新旧 1024 维向量的余弦相似度，检查向量方向有没有偏移；
2. 分别用新旧向量查询同一份历史向量库（均排除文档自身），比较两次的 Top-1 和 Top-10 结果是否一致。

```python
# 示意，非完整服务实现
import math
from typing import Sequence

def cosine_similarity(a: Sequence[float], b: Sequence[float]) -> float:
    if len(a) != len(b) or not a:
        raise ValueError("Vectors must be non-empty and have the same dimension")
    dot = sum(x * y for x, y in zip(a, b))
    norm_a = math.sqrt(sum(x * x for x in a))
    norm_b = math.sqrt(sum(y * y for y in b))
    if norm_a == 0.0 or norm_b == 0.0:
        raise ValueError("Zero vector encountered")
    return dot / (norm_a * norm_b)
```

剔除其中向量字段为空的记录（未参与评估），对其余 `800` 余条带有有效 1024 维向量的文本重算并对比，结果如下：

| 评估项 | 样本量级 | 结果 |
| :--- | :--- | :--- |
| 新 `BF16` 向量 vs 存量历史向量（余弦相似度） | `800` 余条 | 最低 `> 0.9997`，均值 `≈ 0.9998`，`< 0.999` 为 `0`，无 `NaN` 或维度异常 |
| 新旧向量查询同一历史库（离线 Top-K 重合率） | `800` 余条 | Top-1 与 Top-10 重合率均 `> 99%`，均值得分漂移 `< 0.001` |

两项结果都没有出现明显偏移。

不过这里也要留清边界：历史向量写入时的精度无法逐条追溯，且离线 Top-K 对比是在纯向量底库上跑的，还没有覆盖完整的端到端检索链路（例如关键词与向量融合排序）。因此，这组结果支持先切 `bfloat16`、暂不重刷存量向量库，正式切换前仍需补做端到端召回回归。

# 五、小结

这次排查顺下来，核心教训其实很简单：

1. **锁住核心依赖，显式指定加载精度**：不要把模型精度交给框架默认行为，不同大版本的 `transformers` 默认策略会变。在 `requirements.txt` 里固定版本，加载时显式传 `dtype`，启动时把实际参数精度和设备打进日志。
2. **排查 OOM 先盯住常驻占用，别在受限容器里二次加载模型**：显存吃紧时，报错里的 `26 MiB` 往往只是最后一次失败的申请；核对精度不要进运行中容器另起进程加载第二份权重，先查代码和依赖更安全。
3. **切换精度后先拿存量数据把召回风险摸清楚**：对 `Qwen3-Embedding-0.6B`，显式切回原生的 `bfloat16` 后显存余量明显改善，离线对比存量向量的余弦相似度均高于 `0.999`，Top-1、Top-10 重合率均在 `99%` 以上，支持暂不重刷；正式切换前再补端到端回归。

# 参考资料

- [1] [Hugging Face Transformers v4.56.0 Documentation — Loading models](https://huggingface.co/docs/transformers/v4.56.0/models)（`from_pretrained` 默认 `float32` 加载行为与 `dtype` 参数说明）
- [2] [Hugging Face Transformers PR #39782 — Use `dtype` instead of `torch_dtype`](https://github.com/huggingface/transformers/pull/39782)（`v4.56.0` 起统一改为 `dtype` 参数及向后兼容说明）
- [3] [Hugging Face Transformers v5.0.0 Release Notes](https://github.com/huggingface/transformers/releases/tag/v5.0.0)（`from_pretrained` 默认 `dtype` 调整为 `"auto"` 的变更说明）
- [4] [Sentence Transformers v3.0.0 Release Notes](https://github.com/huggingface/sentence-transformers/releases/tag/v3.0.0)（通过 `model_kwargs` 向 `AutoModel.from_pretrained` 透传加载参数）
