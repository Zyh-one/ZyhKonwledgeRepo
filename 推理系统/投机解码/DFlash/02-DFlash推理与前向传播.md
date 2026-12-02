# DFlash：推理流程、特征融合与 Attention 张量传播

> 核心学习目标：从 `[1,32,16,1040]` 的逻辑 Attention Scores 理解整个架构。聚焦原始 DFlash 的全上下文注意力示例，不讨论训练。

## 1. 完整推理闭环

![推理闭环](../../../source/推理系统/投机解码/DFlash/02-DFlash推理与前向传播/01_pipeline.png)

主模型 Prefill 后，得到 Prompt 的 KV Cache、指定层 Hidden State 和首个采样 token。草稿模型将历史特征投影为 Context K/V，以最新采样 token 为 Anchor，构造一个带 MASK 的固定窗口。草稿 Transformer 单次前向给出未来候选；主模型进行因果验证，提交有效前缀并确定新 Anchor。不断重复直到 EOS 或长度限制。

## 2. 统一张量示例

| 符号 | 含义 | 示例 |
|---|---|---:|
| $B$ | batch | $1$ |
| $S$ | 已经经过主模型计算的历史长度（不含 Anchor） | $1024$ |
| $H_t$ | 目标隐藏维度 | $4096$ |
| $H_d$ | 草稿隐藏维度 | $4096$ |
| $L$ | 提取的目标层数 | $5$ |
| $K$ | 草稿 Block Size（含 Anchor） | $16$ |
| $N_q$ | Query heads | $32$ |
| $N_{kv}$ | KV heads | $8$ |
| $d$ | head dimension | $128$ |
| $V$ | 词表大小 | $150000$ |

以上是教学配置，不对应某一真实 checkpoint。原始设计共享目标模型 Embedding 和 LM Head，因此示例保持隐藏宽度一致。

## 3. 主模型特征提取：不是提取主模型 KV

假设目标模型 36 层，从第 2、10、18、26、34 层提取完整 Transformer block 的输出（示意编号）。每个输出经过 Attention、MLP 与残差连接等操作，包含该层对序列的上下文表示。每个输出形状 `[B,S,H_t]`。实际层号和索引约定由 checkpoint 和实现决定，不能直接照抄示意值。

提取层数不必等于草稿层数。各目标层的信息来源相同序列的不同计算深度，并不代表不同 token。目标模型的 KV cache 不被直接作为草稿 KV cache 使用。

## 4. 特征融合：Concat + Linear + RMSNorm

![特征融合](../../../source/推理系统/投机解码/DFlash/02-DFlash推理与前向传播/02_fusion.png)

### 4.1 沿隐藏维拼接

$$
C=\operatorname{Concat}(H^{(2)},H^{(10)},H^{(18)},H^{(26)},H^{(34)};\text{dim}=-1)
$$

`5 × [1,1024,4096] → [1,1024,20480]`。

同一 token 的五层表示拼接到同一行，历史长度 S 不变。以第 100 个 token 为例，拼接得到长度 20480 的向量，不与其他位置混合。

### 4.2 Linear 投影

$$
P=CW_c,\quad W_c\in\mathbb{R}^{20480\times4096}
$$

`[1,1024,20480] @ [20480,4096] → [1,1024,4096]`。

将 $W_c$ 按输入维分成五块 $W_j$，可写成 $P=\sum_j H^{(l_j)}W_j$。因此这不是简单平均，而是对每层特征做可学习的线性组合。PyTorch Linear 的实际参数存储通常是 `[out_features,in_features]`，与这里的右乘数学记法互为转置。

### 4.3 RMSNorm

$$
F_i=\gamma\odot \frac{P_i}{\sqrt{\frac1{H_d}\sum_j P_{ij}^2+\epsilon}}
$$

输出 F 仍为 `[1,1024,4096]`。这份融合特征提供给各个 Draft Layer；每层使用自己的 K/V projection，而不是每层共享同一份最终 K/V。

```python
# 机制伪代码：selected 表示已经正确索引的目标层输出
C = torch.cat(selected, dim=-1)
F = hidden_norm(fc(C))
```

## 5. Anchor Token 与 Mask Block

![Anchor](../../../source/推理系统/投机解码/DFlash/02-DFlash推理与前向传播/05_anchor.png)

目标模型读取 `我 今天 准备` 后，根据最后位置 logits 采样得到 `去`。此时历史特征只覆盖前三个 token，`去` 虽然已确定，但还没有作为输入经过主模型计算。尤其在随机采样时，历史 Hidden State 不等于最终选中的 token ID。

DFlash 输入 `[去, MASK, MASK]`，让后面两个位置可以访问最新真实 token 的 embedding。一般 Block Size $K=16$，Anchor 占一个位置，剩下 15 个位置用于预测。原始设计的预测对齐使用 Mask 位置的输出；其他实现可能有 anchor 位置采样配置，部署时必须与草稿 checkpoint 一致。

| 输入 | 形状 | 信息 |
|---|---|---|
| F | `[1,1024,4096]` | 已经计算的历史语义 |
| Block IDs | `[1,16]` | Anchor + 15 MASK |
| X=Embedding(Block IDs) | `[1,16,4096]` | 草稿层输入 |

## 6. 核心：每层双来源 QKV 计算

![QKV](../../../source/推理系统/投机解码/DFlash/02-DFlash推理与前向传播/03_qkv.png)

以下省略层编号及归一化细节，F 固定，X 随草稿层更新。

$$
\begin{aligned}
Q&=XW_Q\\
K_c&=FW_K,\quad V_c=FW_V\\
K_b&=XW_K,\quad V_b=XW_V\\
K&=\operatorname{Concat}(K_c,K_b;\text{seq}),\quad V=\operatorname{Concat}(V_c,V_b;\text{seq})
\end{aligned}
$$

同一草稿层内部，历史特征和草稿块使用该层的 K/V projection；不同草稿层则拥有各自权重。与第 4 节的 hidden 维拼接不同，这次拼接沿序列维。

| 张量 | 投影后（未拆 heads） | 拆分并转置后 |
|---|---|---|
| Q | `[1,16,4096]` | `[1,32,16,128]` |
| Context K/V | `[1,1024,1024]` | `[1,8,1024,128]` |
| Block K/V | `[1,16,1024]` | `[1,8,16,128]` |
| Combined K/V | `[1,1040,1024]` | `[1,8,1040,128]` |

GQA 中每四个 Q heads 对应一个 KV head。逻辑上可将 K/V 按组广播至 32 heads，实际 kernel 未必物理复制。

位置编码：历史位置 0 至 1023，Anchor 1024，Mask 1025 至 1039。采用 RoPE 的实现需要对 Q 和 K 使用对应位置索引，保持历史和草稿位置的相对位置关系；V 通常不应用 RoPE。Q/K normalization 等依实际架构处理。

## 7. Attention Scores：整个设计的核心

![Attention矩阵](../../../source/推理系统/投机解码/DFlash/02-DFlash推理与前向传播/04_attention.png)

$$
Z=\frac{QK^\top}{\sqrt{128}}+M
$$

$$
Z\in\mathbb{R}^{1\times32\times16\times1040}
$$

其中 M 是注意力掩码（无效位置置为负无穷）。对于全历史可见的单草稿块示例，16 个 Query 可以访问合法历史以及整个 Block。每个 head 的分数矩阵可以拆为：

$$
[\underbrace{16\times1024}_{\text{历史}}\mid\underbrace{16\times1}_{\text{Anchor}}\mid\underbrace{16\times15}_{\text{MASK}}]
$$

- 第一部分：让草稿位置直接访问主模型语义，而不重新计算历史 token 的 Q/MLP。
- 第二部分：让所有 Mask 获取最新确定的 token 信息。
- 第三部分：让块内位置进行双向交互。其他 Mask 的隐藏表示不等于最终已采样 token，因此没有获得未来真实文本。

Softmax 必须沿整个有效 Key 维计算，而不是将历史与 Block 分别归一化后直接相加。

$$
A=\operatorname{Softmax}(Z;\text{dim}=-1),\quad O=AV
$$

`[1,32,16,1040] @ [1,32,1040,128] → [1,32,16,128]`（逻辑 GQA 广播）。合并 heads 并经过输出投影得到 `[1,16,4096]`。

### 7.1 极小数值示例

单 head，两个历史位置和两个 block 位置，head dim $d=1$。某个 Mask 的 $Q=1$，$K=[2,0,1,1]$，$V=[3,1,2,4]$。分数就是 $[2,0,1,1]$，Softmax 约为 $[0.5344,0.0723,0.1966,0.1966]$，输出约为 $2.8553$。历史、Anchor、Mask 的 Value 通过同一组权重融合。该数据仅用于演示，并非真实模型权重。

### 7.2 与朴素全序列扩散比较

普通全序列双向 Attention 的逻辑矩阵为 `[1040,1040]`，DFlash 为 `[16,1040]`，仅处理 Block 而不提供历史信息则是 `[16,16]`。DFlash 保留完整上下文读取能力，而不对历史位置执行完整草稿前向。全序列基线是朴素实现，不代表所有优化后的扩散模型。

Attention 核心计算复杂度从 $O((S+K)^2d)$ 变为 $O(K(S+K)d)$（每 head）。逻辑元素比值是 65 倍，不代表实际加速倍数。FlashAttention 不必显式保存完整矩阵。

## 8. 草稿 Transformer 其余模块与 LM Head

每个草稿层的 Attention 输出经过 residual、norm、MLP 等操作，序列维始终为 K。以常见 pre-norm Transformer 为示意：

$$
\begin{aligned}
U&=X+\operatorname{Attention}(\operatorname{Norm}(X),F)\\
X'&=U+\operatorname{MLP}(\operatorname{Norm}(U))
\end{aligned}
$$

重复所有草稿层并执行最终 norm，得到 `[1,16,4096]`。使用复用的目标 LM Head，逻辑 logits 形状 `[1,16,150000]`；原始对齐下使用 15 个 Mask 位置的 logits。实际可以先选择有效位置再计算 LM Head，避免无用输出。随后采样或 argmax 得到 `[1,15]` 草稿 ID。这一步没有逐 token 回灌，没有多轮去噪。

## 9. 主模型验证与增量 KV Cache

![缓存](../../../source/推理系统/投机解码/DFlash/02-DFlash推理与前向传播/06_cache.png)

例：历史长度 1024，Anchor 已确定。草稿提出 A、B、C。主模型以历史 KV 为基础，对 Anchor、A、B、C 执行因果验证。若仅 A、B 匹配，保留 Anchor、A、B 对应的已计算历史特征，丢弃错误 C 及其后的缓存；目标模型在失败位置确定的替代 token 是下一轮 Anchor，尚未作为主模型输入计算。

Draft Context KV 用新有效目标 Hidden State 进行融合并投影得到，历史缓存无需每轮重算。临时草稿块 KV 不等于真实历史 KV，不能直接将所有草稿块 KV 永久提交。具体截断、覆盖、写入与缓存布局依引擎而异。

| 缓存 | Target KV | Draft Context KV |
|---|---|---|
| 来源 | 目标模型自身层 | 融合后的目标特征 |
| 投影 | 目标层权重 | 草稿层权重 |
| 层数 | 主模型层数 | 草稿模型层数 |
| 是否共享同一张量 | 否 | 否 |

## 10. 与递归 MTP 的中间张量及计算量比较

![计算量](../../../source/推理系统/投机解码/DFlash/02-DFlash推理与前向传播/07_cost.png)

统一假设：相同 H、heads、层数，历史长度 1024，预测 15 个草稿 token。

| 张量 | MTP 单次 | DFlash 单次 |
|---|---|---|
| Hidden | `[1,1,4096]` | `[1,16,4096]` |
| Q | `[1,32,1,128]` | `[1,32,16,128]` |
| Scores（第一步） | `[1,32,1,1025]` | `[1,32,16,1040]` |
| 有效 logits | `[1,1,150000]` | `[1,15,150000]` |
| Forward 次数 | 15 | 1 |

单次 score 元素比值约 16.23。完整草稿生成过程则是 MTP 每 head $\sum_{i=1}^{15}(1024+i)=15480$，DFlash 为 $16\times1040=16640$，后者约多 7.5%。这里不含额外投影、MLP、融合成本和真实架构差异。

DFlash 不是简单减少 FLOPs，而是提高单次计算的并行度、减少串行依赖与重复权重读取的机会。峰值激活和额外缓存可能更大。批量大时实际收益也可能下降。应测量 draft latency、verify latency、acceptance length、TPOT、吞吐和显存峰值，而不能由矩阵形状直接推导真实速度。

## 11. 推理伪代码与阅读代码时的检查点

```python
# 概念伪代码；不直接对应某个引擎 API
history_features, target_cache, anchor = target_prefill(prompt)
draft_cache = project_context(history_features)
while not finished:
    block_ids = [anchor] + [MASK] * (K - 1)
    x = embed(block_ids)
    for layer in draft_layers:
        # 内部只为 block 生成 Q；读取历史 Context KV 与当前 Block KV
        x = layer(x, context_kv=draft_cache[layer.id], causal=False)
    candidates = sample(lm_head(final_norm(x)[1:]))
    # target_verify 必须使用正确的因果和采样验证规则
    accepted, new_features, anchor = target_verify(target_cache, anchor, candidates)
    draft_cache.append(project_context(new_features))
    # 仅提交有效的历史位置，管理临时缓存、EOS 与输出预算
```

源码阅读顺序：选择目标层索引 → 特征拼接 → fc/norm → draft attention 的 context/block K/V → position ids → LM Head 输出切片 → verify 接受规则 → cache 提交。以上代码为说明性伪代码，未在真实模型运行验证。

## 12. 结论与下一步

核心矩阵 `[1,32,16,1040]` 同时体现了历史上下文注入与块内双向交互。Anchor 补足最后一个尚未进入主模型的确定 token。单轮并行预测节省串行草稿开销，但后面位置无法直接看到前面位置最终采样的草稿 token。这是后续理解 DSpark 的自然切入点；本文不讨论 DSpark 或 DFlash 的训练。

参考：[原始论文](https://arxiv.org/abs/2602.06036) · [官方项目](https://z-lab.ai/projects/dflash/) · [官方代码](https://github.com/z-lab/dflash) · [NVIDIA 实现说明](https://github.com/NVIDIA/Model-Optimizer/blob/main/examples/speculative_decoding/doc/dflash.md) · [vLLM Speculators](https://docs.vllm.ai/projects/speculators/en/latest/user_guide/algorithms/dflash/)。配图均为自行绘制的机制示意，形状和数值为教学假设。
