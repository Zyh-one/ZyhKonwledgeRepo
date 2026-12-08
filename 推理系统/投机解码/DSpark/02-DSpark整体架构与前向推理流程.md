# DSpark 02｜整体架构与前向推理流程

> 学习报告 · 第二部分 · 从 Target Prefill 到下一轮 Draft

本文聚焦模型协同及张量流转。Markov Head、Confidence Head 的内部训练细节分别留给第三、第四部分。所有具体维度均为教学假设，不是 DeepSeek-V4 的真实生产参数。原理依据见文末参考资料。

## 1. 整体架构

![整体架构](../../../source/推理系统/投机解码/DSpark/02-DSpark整体架构与前向推理流程/01-overview.png)

Target Model 提取上下文特征、生成 Anchor 并验证候选；Draft Model 用一次并行 Backbone 计算所有位置的特征，再通过轻量串行 Head 生成候选；Scheduler 根据预测置信度及硬件成本选择连续前缀。验证完成后提交有效缓存并进入下一轮。

## 2. 参数与下标约定

| 符号 | 教学值 | 含义 |
|---|---:|---|
| B | 1 | Batch Size |
| S | 1024 | 已进入 Target KV 的历史长度 |
| H | 4096 | 主、草稿模型隐藏维度（假设相同） |
| V | 150000 | 词表大小 |
| K | 16 | 最大草稿数量，DSpark 输入位置数 |
| L | 5 | 选取的主模型特征层数 |
| Q heads | 32 | Query 头数 |
| KV heads | 8 | KV 头数 |
| head dim | 128 | 单头维度 |
| r | 256 | Markov 低秩维度 |

物理位置从 0 开始：Anchor 为 x₀，h₀ 为 Anchor 位置的 Hidden State，预测 x₁。论文按预测步骤编号 h₁，两者仅为下标约定差异。矩阵采用行向量右乘记法。

## 3. Target Prefill 与 Anchor

![Prefill](../../../source/推理系统/投机解码/DSpark/02-DSpark整体架构与前向推理流程/02-prefill.png)

Prompt IDs `[1,1024]` → Embedding `[1,1024,4096]` → Target Transformer。抽取五层 Hidden State，各为 `[1,1024,4096]`。最终位置通过 LM Head 输出 `[1,V]`，采样得到 Anchor `[1]`。

| 状态 | Prefill 后 |
|---|---|
| 已确认序列 | 1025 个 Token |
| Target KV 有效长度 | 1024 |
| 可用 Target Features | 前 1024 个位置 |
| Anchor | 已采样但尚未进入 Target Forward |

Anchor 的存在填补了 Target Features 尚未包含最新生成 Token 的信息缺口。它也将在下一次 Target Verify 中真正进入缓存。

## 4. Target Feature Fusion

![特征融合](../../../source/推理系统/投机解码/DSpark/02-DSpark整体架构与前向推理流程/03-fusion.png)

沿隐藏维拼接五层特征：`[1,1024,5×4096]`。用可训练投影 `W_f:[20480,4096]` 压缩，再做 RMSNorm：

$$F=\mathrm{RMSNorm}([H_1;\ldots;H_5]W_f)$$

输出 `[1,1024,4096]`，供各草稿 Attention 层使用。这里传递的是主模型 Hidden State，而非直接复制主模型 KV；每层草稿模型仍使用自身 K/V 投影。后续轮次只需要为新增有效位置更新对应上下文特征与缓存（支持增量缓存的实现）。

## 5. Draft Block 构造

![草稿块](../../../source/推理系统/投机解码/DSpark/02-DSpark整体架构与前向推理流程/04-block.png)

DSpark 输入 Anchor + 15 个 Mask，形状 `[1,16]`。Embedding 得到 `[1,16,4096]`。逻辑位置从 1024 至 1039，实际 Position IDs 依实现管理。Mask 是用于并行预测的占位输入，不是真实未来 Token。

| 方案 | 预测16个候选所需输入 |
|---|---|
| DFlash | Anchor + 16 Masks（17位置） |
| DSpark | Anchor + 15 Masks（16位置） |

## 6. Parallel Backbone：Attention 张量传播

![QKV](../../../source/推理系统/投机解码/DSpark/02-DSpark整体架构与前向推理流程/05-qkv.png)

令 X 为当前草稿层表示，F 为融合后的 Target Context。对于每一层：

$$Q=XW_Q,\quad K=[FW_K;XW_K],\quad V_a=[FW_V;XW_V]$$

此处 K/V 的拼接沿序列维；V_a 表示 Value，避免与词表大小 V 混淆。

| 张量 | Shape |
|---|---|
| Q | [1,32,16,128] |
| Context K/V | [1,8,1024,128] |
| Block K/V | [1,8,16,128] |
| 拼接后 K/V | [1,8,1040,128] |
| 逻辑 Attention Scores | [1,32,16,1040] |
| Attention 输出（合并头后） | [1,16,4096] |

GQA 中每四个 Query Head 对应一个 KV Head。逻辑计算为 `softmax(QKᵀ/√128 + mask) V_a`，实际实现还需位置编码以及相应 kernel。草稿 Block 内为双向 Attention，并可读取合法历史上下文，不采用普通自回归的块内下三角限制。本示例假设全上下文，不代表滑窗配置；FlashAttention 等实现不需要完整物化 Scores。

经过输出投影、残差、归一化及 MLP 等多层计算，得到 `[1,16,4096]`。所有草稿位置一次 Backbone Forward 完成；实际 FLOPs 会随块长度变化，不是严格常数。

## 7. Shifted Prediction：结合训练理解

![移位预测](../../../source/推理系统/投机解码/DSpark/02-DSpark整体架构与前向推理流程/06-shift.png)

| 输入物理位置 | DFlash 监督目标 | DSpark 监督目标 |
|---|---|---|
| Anchor | 忽略 | x₁ |
| MASK 1 | x₁ | x₂ |
| MASK 2 | x₂ | x₃ |
| MASK 3 | x₃ | x₄ |

DSpark 将监督目标右移一个位置，使 Anchor Hidden State 也用于预测。训练时通过不同标签对齐获得相应权重；不是推理时简单移动 DFlash 已训练好的 logits。Attention 决定可访问的信息，监督目标决定输出预测对象。两者不矛盾。

## 8. LM Head 与 Base Logits

![LM Head](../../../source/推理系统/投机解码/DSpark/02-DSpark整体架构与前向推理流程/07-logits.png)

$$U=H_{draft}W_{lm}$$

`[1,16,4096] × [4096,150000] → [1,16,150000]`。论文使用共享且冻结的 Target Embedding 和 LM Head。U 的第 k−1 个物理位置对应第 k 个草稿预测目标；这里只是 Base Logits，未加入 Markov 修正。

## 9. 两个 Head 的调用关系（简述）

![两个 Head](../../../source/推理系统/投机解码/DSpark/02-DSpark整体架构与前向推理流程/08-heads.png)

前序 Token x_{k−1} 经过 W₁ 查表得到 e `[1,256]`。Markov Head 用它修正 Base Logits `[1,V]`，随后按最终分布采样 x_k；Confidence Head 则结合 h_{k−1} 和 e 计算标量 c_k。两个分支逻辑上可并行，但下一步骤需等待前一 Token 的采样结果。无需重新执行 Backbone。

$$q_k=\mathrm{softmax}(U_{k-1}+e_{k-1}W_2),\qquad c_k=\sigma([h_{k-1};e_{k-1}]w)$$

置信度估计针对当前预测步骤的分布，而非对已经采样的具体 Token 打分。第三、第四部分再详述结构、动机和训练。

## 10. Hardware-aware Scheduler（简述）

![调度](../../../source/推理系统/投机解码/DSpark/02-DSpark整体架构与前向推理流程/09-scheduler.png)

教学示例：条件置信度经校准后可用于构造前缀存活概率估计。

| 位置 | 条件置信度 | 累乘估计 |
|---|---:|---:|
| 1 | .95 | .9500 |
| 2 | .90 | .8550 |
| 3 | .85 | .72675 |
| 4 | .60 | .43605 |
| 5 | .40 | .17442 |
| 6 | .30 | .052326 |

这不是对任意随机候选路径都精确成立的无条件概率，实际依赖校准与条件定义。对 R 个请求，验证计算位置数 N=Σ(1+ℓ_r)，期望新增输出数估计 τ=Σ(1+Σa_{r,j})。简化吞吐目标为 τ×SPS(N)。SPS 是每秒步数，依赖具体硬件及负载。

原论文因果贪心调度采用 early stopping，不能先看到未来采样结果，再据此回溯决定此前 Token 是否提交验证，否则可能破坏无损性。Backbone 仍有固定的全块计算成本。STS 和调度算法留给第四部分。

## 11. Target Verify

![验证](../../../source/推理系统/投机解码/DSpark/02-DSpark整体架构与前向推理流程/10-verify.png)

设历史 ABC 已在 Target KV，D 是 Anchor，草稿 EFGH，调度选择 EFG。主模型一次因果前向的输入为 D E F G，得到四个预测分布，分别对应 E、F、G、下一位置。通常输入长度为 1+ℓ，输出 logits `[B,1+ℓ,V]`（实现可以只保留所需位置）。

标准随机投机解码对第 k 个候选 x_k 使用接受概率 `min(1,p_t(x_k)/q_k(x_k))`，按序判断。首次拒绝时舍弃其后的候选；补偿 Token 从归一化的正部 `(p_t−q_k)_+` 采样。若全部接受，则从最后位置的 Target 分布生成 bonus Token。这里必须使用实际草稿采样分布（包括适用的采样变换）。EOS 或长度限制可能提前终止。

## 12. KV Cache 更新

![缓存](../../../source/推理系统/投机解码/DSpark/02-DSpark整体架构与前向推理流程/11-cache.png)

| 时刻 | 确认序列 | 有效 Target KV |
|---|---|---|
| Verify 前 | ABCD | ABC |
| Verify 临时计算 | ABCD | ABCDEFG（临时） |
| E/F 接受、G 拒绝 | ABCDEFG* | ABCDEF |

新补偿 Token G* 已确定但还未执行主模型 Forward，因此作为下一轮 Anchor。G 的临时缓存失效；物理释放或仅调整有效长度由引擎决定。新增有效 Target Features 对应 D E F，供 Draft Context KV 更新。草稿 Mask Block 的临时 KV 不应直接当作真实历史上下文复用。

## 13. 完整一轮实例

![完整轮次](../../../source/推理系统/投机解码/DSpark/02-DSpark整体架构与前向推理流程/12-round.png)

以 S=1024、K=16 为例，若调度只提交 ℓ=3，接受前两个后拒绝第三个，则本轮新输出 3 个 Token（两个草稿加一个补偿）。原 Anchor 已在上一轮输出，不应重复发送。Target KV 有效长度增加 3，变为 1027；确认序列长度变为 1028。新 Anchor 仍是最后一个尚未进入 Target Forward 的 Token。若三个均接受，则输出四个（包含 bonus），KV 有效长度增加四个。

## 14. 伪代码与张量总览

```python
features, target_cache, anchor = target.prefill(prompt)
emit(anchor)  # 首个已确认输出
while not finished:
    F = fuse_or_update(features)
    block = build_block(anchor, num_masks=K-1)
    hidden = draft.backbone(block, F)
    U = shared_lm_head(hidden)
    # 因果地交织置信度估计、前缀调度和采样
    candidates, q = generate_and_schedule(hidden, U, anchor, cost_profile)
    result = target.verify(anchor, candidates, q, target_cache)
    target_cache = commit_valid_prefix(result)
    features = update_valid_target_features(result)
    anchor = result.new_token
    emit(result.newly_confirmed_tokens)  # 不重复旧 Anchor
```

这是机制级伪代码，并非可运行的引擎实现。省略 EOS、随机数管理、跨请求调度和 KV 物理管理。

| 计算阶段 | 关键结果 |
|---|---|
| Target Prefill | 5×[1,1024,4096] + Anchor |
| Feature Fusion | [1,1024,4096] |
| Block Embedding | [1,16,4096] |
| Q/K/V | [1,32,16,128] / [1,8,1040,128] |
| Scores（逻辑） | [1,32,16,1040] |
| Backbone | [1,16,4096] |
| LM Head | [1,16,150000] |
| 两个 Head | 候选 ID、实际采样分布、置信度 |
| Scheduler | 连续验证长度 ℓ |
| Verify | 有效前缀 + 补偿或 bonus |
| Cache Commit | 新历史特征 + 新 Anchor |

**核心闭环：Target 特征注入 → 一次并行 Backbone → 轻量串行生成 → 因果动态调度 → Target Verify → 有效缓存提交。**

## 参考资料与范围

- [DSpark 原论文 v1](https://arxiv.org/html/2607.05147v1)：§2.2、§3.1、§3.2、§3.3、Figure 1、Appendix A。
- [DFlash 原论文](https://arxiv.org/abs/2602.06036)：并行草稿模型背景。
- [DeepSpec](https://github.com/deepseek-ai/DeepSpec)：训练实现入口。
- [vLLM Speculators DSpark](https://docs.vllm.ai/projects/speculators/en/latest/user_guide/algorithms/dspark/)：工程实现参考。

所有 12 张图均为自行绘制的机制示意图；维度和概率为教学假设。未复现真实生产模型，也未测试具体引擎的缓存行为。本文以会话已确认的第二部分内容为基础，并根据原论文补充共享冻结权重、因果调度和采样边界。
