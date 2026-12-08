# DSpark 03｜Markov Head：移位预测、前向传播与训练

> 系列第三篇。重点不是仅仅解释 W1、W2，而是解释如何在训练时将前一位置的 Backbone Hidden State、真实前序 Token ID 与下一 Token 的监督目标正确对齐。所有示例参数、词语及图示均为教学用途，不是生产模型配置；未实际运行模型或复现性能。

## 1. 模块定位与设计动机
DFlash 一次计算全部草稿位置的分布，块内 Attention 可交流隐藏特征，却不能感知其他位置最终采样出的 ID。DSpark 用轻量级一阶 Markov 偏置修正下一位置的 logits，不重复执行 Transformer。假设 of course 与 no problem 是两种合理分支；位置独立采样可能组合成 of problem。局部条件修正降低此类冲突，不保证消除。

![动机](../../../source/推理系统/投机解码/DSpark/03-DSpark-Markov-Head/01-motivation.png)

## 2. 一阶依赖
设 C 为确认上下文（含 anchor），传统自回归 q(x_k|C,x_<k)，并行草稿 q_k(x_k|C)，Markov 草稿 q_k(x_k|C,x_{k-1})。后者仅限制新增的显式采样依赖，不意味着遗忘 C。RNN 替代方案可维护更长的状态，见第 12 节。

## 3. 完整转移矩阵与低秩结构
假设词表 V=150000、rank r=256、hidden H=4096、B=1、K=16。完整矩阵 M[V,V] 的一行代表某个前序 ID 对各候选 token 的 logits 偏置，而非概率。

$$M=W_1W_2,\quad W_1\in\mathbb R^{V\times r},\quad W_2\in\mathbb R^{r\times V}$$

![低秩](../../../source/推理系统/投机解码/DSpark/03-DSpark-Markov-Head/02-rank.png)

|结构|参数量|BF16 权重（十进制）|
|---|---:|---:|
|完整矩阵|22,500,000,000|45 GB|
|低秩|76,800,000|153.6 MB|

压缩约 293 倍。低秩限制矩阵秩，不是量化；直接学习两个因子，无需先训练完整矩阵再 SVD。r 增大增加表达能力上限，但不保证接受率提高。W1 是独立 Markov embedding，不是普通 token embedding。

## 4. 单位置前向传播
统一使用物理位置下标 j=0…K−1，预测步 k=1…K；h_{k−1} 是位置 k−1 的 **Draft Backbone 输出**（MASK 位置不是真实 token 的 embedding）。

$$u_k=h_{k-1}W_{lm},\quad e_{k-1}=W_1[x_{k-1}],\quad b_k=e_{k-1}W_2$$
$$z_k=u_k+b_k,\quad p_k^d=\mathrm{softmax}(z_k),\quad x_k\sim p_k^d$$

![前向](../../../source/推理系统/投机解码/DSpark/03-DSpark-Markov-Head/03-forward.png)

|数据|形状|
|---|---|
|前序 ID|[B]|
|Hidden State|[B,H]|
|Markov Embedding|[B,r]|
|Base Logits / Bias / Corrected Logits|[B,V]|

Markov Head 严格来说只需要 ID 来计算偏置；hidden state 经 LM Head 形成 Base Logits，两个分支相加，不是将真实 token hidden state 输入 Markov Head。

## 5. 数值示例
取候选词 course、problem、hello、other，u=[2,1.8,0.5,0]，e=[1,0.5]，W2 两行为 [1.5,-1,0.2,0] 和 [1,-1,-0.4,0]。得到 b=[2,-1.5,0,0]，z=[4,0.3,0.5,0]。Softmax 后 course 概率从约 46% 提升至约 93%。Logits 加法相当于未归一化概率权重乘 exp(b)，再统一归一化。

## 6. 核心：Shifted Prediction（移位预测）与训练对齐

**预测下一 token 的两个直接输入路径分别来自前一物理位置的 Draft Hidden State 与前一真实 token 的 ID。** 训练时 ID 由 Teacher Forcing 提供；推理时由实际采样提供。两个路径的输出共同监督下一 token。

假设训练序列为 C → 去 → 公司 → 参加 → 会议 → 吧（每个词假设是一个 token）。Anchor=去，Backbone 只看到历史特征和 [去,MASK,MASK,MASK]，不是完整真实未来序列。

![移位对齐](../../../source/推理系统/投机解码/DSpark/03-DSpark-Markov-Head/04-shift.png)

|物理位置 j|Backbone 输入|输出 Hidden State|Markov 训练输入 ID|下一 token Label|Target 分布条件|
|---:|---|---|---|---|---|
|0|去|h0|去|公司|C+去|
|1|MASK1|h1|公司|参加|C+去+公司|
|2|MASK2|h2|参加|会议|C+去+公司+参加|
|3|MASK3|h3|会议|吧|C+去+公司+参加+会议|

DFlash 的同位置预测通常忽略 Anchor 的输出；DSpark 将标签移一位，让 Anchor 的 hidden state 直接预测第一草稿。移位是训练监督对齐，不是将双向 attention 改成因果 attention。真实未来 ID 仅在对应前序位置进入 Markov 分支；Target 使用因果 mask，草稿上下文特征不能泄漏预测目标。

## 7. Teacher Forcing：为什么训练可并行而推理串行
![训练与推理](../../../source/推理系统/投机解码/DSpark/03-DSpark-Markov-Head/05-teacher.png)

训练时前序真实 ID [B,K] 已知，Lookup 一次得到 [B,K,r]，投影得到 [B,K,V]；Backbone [B,K,H] 经冻结共享 LM Head 产生 [B,K,V]。逐元素相加并 Softmax。推理阶段第 k 步必须等待 x_{k−1} 的采样，Backbone 仍只做一次。训练的真实前缀与推理的采样前缀可能不同，这是 exposure mismatch。

![训练数据路径](../../../source/推理系统/投机解码/DSpark/03-DSpark-Markov-Head/09-training.png)

## 8. CE 与分布匹配 Loss
真实下一 token x*_k 提供 CE 标签；冻结主模型在同一真实前缀上提供目标分布 p^t_k，草稿输出 p^d_k。

$$w_k=\exp(-(k-1)/K)$$
$$L_{ce}=-\sum_k w_k\log p_k^d(x_k^*)$$
$$L_{tv}=\sum_k w_k\|p_k^d-p_k^t\|_1$$

论文式(10)使用完整 L1，数学 TV distance 为 L1/2；理论单步接受率为 1−TV。CE 相同不代表接受率相同。例如 Target=[.6,.2,.15,.05]，Draft A 同 Target，Draft B=[.6,.05,.05,.3]，真实标签均为第一项，CE 相同，但接受率分别为 1 与 .75。位置权重优先优化前缀靠前位置。

![损失](../../../source/推理系统/投机解码/DSpark/03-DSpark-Markov-Head/06-loss.png)

## 9. 梯度如何学习转移偏置
设 g=dL/dz 为 CE 与分布匹配产生的综合梯度。z=u+eW2，所以 dL/du=g，dL/dW2=e^T g，dL/de=g W2^T；W1 对应查表行累加梯度。冻结 LM Head 不阻断向 Backbone 的梯度。对其他行的直接 lookup 梯度为零，但优化器可能有额外更新。

![梯度](../../../source/推理系统/投机解码/DSpark/03-DSpark-Markov-Head/07-gradient.png)

## 10. DSpark 联合训练
论文 §3.3 随机采样多个 anchor，主模型、共享 Embedding 和 LM Head 冻结，训练草稿 Backbone、Sequential Head、Confidence Head。三个损失均位置加权：

$$L=0.1 L_{ce}+0.9 L_{tv}+1.0 L_{conf}$$

Confidence 分支的标签与预测细节留给第四篇；具体代码的 detach/stop-gradient 策略不从联合训练字样推断。生产训练还涉及 anchor packing 和激活缓存。

## 11. 工程开销
单位置 Markov 投影 2rV=76.8 MFLOPs，LM Head 2HV=1228.8 MFLOPs，比值 6.25%。这不是延迟比；串行小矩阵、带宽、kernel launch、采样、TP 通信均可能影响运行时。论文 §4.3.2 的实验可用于理解端到端开销，不能直接外推到所有硬件。本报告未复现实验。

## 12. RNN Head 与局限
![依赖](../../../source/推理系统/投机解码/DSpark/03-DSpark-Markov-Head/08-rnn.png)
Markov 只直接依赖上一 ID，偏置本身与上下文无关；不同上下文通过 Base Logits 区分。RNN 可维护跨位置状态，代价是更多串行计算与状态管理。低秩、训练推理前缀差异、访存和串行依赖均可能限制收益。

## 13. PyTorch 教学实现
```python
import torch
from torch import nn

class MarkovHead(nn.Module):
    def __init__(self, V, r=256):
        super().__init__()
        self.w1 = nn.Embedding(V, r)
        self.w2 = nn.Linear(r, V, bias=False)
    def forward(self, previous_ids, base_logits):
        return base_logits + self.w2(self.w1(previous_ids))

# Training: ids = [anchor, x1, ..., xK]
# hidden = backbone([anchor, MASK, ..., MASK], context_features)
# hidden.shape = [B,K,H]; ids.shape = [B,K+1]
previous_ids = ids[:, :-1]
labels = ids[:, 1:]
base_logits = lm_head(hidden)
z = markov(previous_ids, base_logits)
logp = z.float().log_softmax(-1)
p = logp.exp()
ce = -logp.gather(-1, labels.unsqueeze(-1)).squeeze(-1)
tv = (p - target_probs.detach()).abs().sum(-1)
w = torch.exp(-torch.arange(labels.size(1), device=z.device)/labels.size(1))
loss = ((0.1*ce + 0.9*tv)*w).sum(-1).mean()
loss.backward()
```
以上片段依赖已定义的 backbone、lm_head、markov、ids、target_probs；不是独立运行脚本。省略 padding mask、confidence loss、分布式训练。nn.Linear 存储权重为 [V,r]，数学右乘 W2 为 [r,V]。

推理：`previous = anchor`，循环 `z = markov(previous, base_logits[:,k]); previous = sample(z)`，无需重复 Backbone。

## 14. 总结
![闭环](../../../source/推理系统/投机解码/DSpark/03-DSpark-Markov-Head/10-summary.png)
移位预测决定 h_{k−1} 预测什么；Teacher Forcing 决定训练时前序 ID 从哪里来；CE + 分布匹配决定两个低秩矩阵如何学习；推理时真实采样 ID 替代训练前序 ID。四者必须结合理解。

## 参考资料
- [DSpark 原论文 v1](https://arxiv.org/html/2607.05147v1)，§3.1、§3.3、§4.3.2。
- [DeepSpec](https://github.com/deepseek-ai/DeepSpec)
- [Speculators DSpark](https://docs.vllm.ai/projects/speculators/en/v0.8.1/user_guide/algorithms/dspark/)

图示为自行绘制，公式下标统一为物理位置，与原论文预测步下标不同。
