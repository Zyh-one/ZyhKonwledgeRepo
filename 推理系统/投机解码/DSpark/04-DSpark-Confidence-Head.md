# DSpark 04｜Confidence Head 原理与训练机制

> 系列第四篇 · 从移位预测、理论接受概率到硬件感知调度。依据本系列第四部分已确认的会话整理。所有数值示例与原理图均为教学用途，不是实测结果；论文相关实现细节未在本次打包中重新核验。

## 01 基本定位

Markov Head 负责改善草稿分布，Confidence Head 负责预测草稿被主模型接受的概率。两者共享前序 Token 的 Markov Embedding，后者还使用 Draft Backbone 的 Hidden State。Confidence Head 不修改最终采样分布，也不替代主模型验证。

![整体架构](../../../source/推理系统/投机解码/DSpark/04-DSpark-Confidence-Head/01-overview.png)

## 02 设计动机

投机解码只接受连续前缀。若八个草稿中第四个被拒绝，前三个有效，第四个用于拒绝判断及补偿采样，第五至八个的验证结果无法直接输出。提前估计接受概率可减少低收益验证，但是否值得缩短验证长度仍依赖硬件成本。

![固定验证](../../../source/推理系统/投机解码/DSpark/04-DSpark-Confidence-Head/02-verify.png)

Draft Softmax 概率不等于接受概率。例如草稿对某个 Token 的概率为 0.95，主模型概率为 0.05，标准随机投机解码下该 Token 被采样后的接受概率仅为 0.05/0.95≈5.26%。

## 03 输入与输出

统一教学参数：B=1，H=4096，r=256，V=150000，K=16。H、r、V 并非真实生产配置声明。

| 数据 | 形状 | 来源 |
|---|---|---|
| h_{k-1} | [B,H] | Draft Backbone 对应物理位置 |
| x_{k-1} | [B] | 前序真实 ID（训练）或采样 ID（推理） |
| e_{k-1} | [B,r] | W1 查表 |
| c_k | [B,1] | 当前预测步骤的接受概率估计 |

## 04 移位预测与位置对齐（重点）

物理位置从 0 开始，预测步骤从 1 开始。Anchor 对应 h0，用于预测第一个草稿，而非 Anchor 自身。后续 MASK 位置同理。

![移位对齐](../../../source/推理系统/投机解码/DSpark/04-DSpark-Confidence-Head/03-shift.png)

假设每个词恰好对应一个 Token：

| Backbone 输入 | Hidden | Teacher Forcing ID | 下一 Token Label | Confidence Label |
|---|---|---|---|---|
| 去 | h0 | 去 | 公司 | c1* |
| MASK1 | h1 | 公司 | 参加 | c2* |
| MASK2 | h2 | 参加 | 会议 | c3* |
| MASK3 | h3 | 会议 | 吧 | c4* |

$$p_k^d=\operatorname{softmax}(h_{k-1}W_{lm}+W_1[x^*_{k-1}]W_2)$$

$$c_k=\sigma([h_{k-1};W_1[x^*_{k-1}]]W_c)$$

关键：h1 来自 MASK1 的并行 Backbone 计算，不是将真实“公司”重新输入 Backbone 所得。真实前序 ID 仅通过 Teacher Forcing 进入顺序 Head。Target 分布则使用对应的真实因果前缀。两个 Head 的预测目标位置一致，但监督标签不同。

## 05 内部前向传播

![张量传播](../../../source/推理系统/投机解码/DSpark/04-DSpark-Confidence-Head/04-forward.png)

Concat 沿末维拼接 [1,4096] 与 [1,256]，得到 [1,4352]。线性权重 Wc 数学形状为 [4352,1]，输出标量 logit z；Sigmoid 将其映射到 (0,1)。论文式记法不显式包含 bias，具体实现可以不同。

$$z_k=[h_{k-1};e_{k-1}]W_c,\quad c_k=\frac{1}{1+e^{-z_k}}$$

例如 f=[0.8,-0.3,1.2,0.5,0.6,-0.2]，w=[0.5,-0.4,0.8,0.2,0.7,-0.5]，点积为 2.10，Sigmoid≈0.8909。

![Sigmoid](../../../source/推理系统/投机解码/DSpark/04-DSpark-Confidence-Head/05-sigmoid.png)

## 06 为什么拼接？

草稿预测分布由 h 和 e 共同决定。只使用 h 无法直接获知后来采样的前序 ID；只使用 e 缺少丰富上下文。Concat 保留两类特征而无需额外对齐维度。

$$[h;e]W_c=hW_h+eW_e$$

![等价计算](../../../source/推理系统/投机解码/DSpark/04-DSpark-Confidence-Head/06-concat.png)

线性投影实际是两类特征评分的加和，不包含复杂的非线性交互。可考虑提前计算所有 hWh，串行阶段仅补充 eWe；这是数学等价推导，不是已确认的官方算子实现。

## 07 为什么简单线性层能够预测概率？

Transformer 已经执行复杂非线性特征提取，Confidence Head 类似作用在高维特征上的逻辑回归。真正的预测能力来自监督训练，而非线性运算本身。其设计假设接受概率相关信息可由简单线性组合较好地提取，但没有数学保证；线性表达能力与数据分布均会影响准确性。

## 08 与 Markov Head 的依赖关系

![双分支](../../../source/推理系统/投机解码/DSpark/04-DSpark-Confidence-Head/07-heads.png)

同一预测位置，两分支共享 e，分别读取 h 或 Base Logits，可以在数据依赖上并行。第 k 步 Confidence 不依赖当前 x_k 的采样；第 k+1 步则需要 x_k。逻辑并行不等于实际 GPU Kernel 必然并发。

## 09 训练标签的概率含义

p^d 是经过 Markov 修正后的草稿采样分布，p^t 是同一真实前缀下主模型的采样分布。二者对应相同词表、相同预测位置。Confidence 标签预测当前一步在采样前的整体接受概率，而不是某个具体 Token 的条件接受概率，也不是多个位置同时接受的概率。

## 10 理论接受概率推导（核心）

标准随机投机解码中，给定草稿采样结果 v：

$$P(A\mid v)=\min(1,p^t(v)/p^d(v))$$

$$P(v,A)=p^d(v)P(A\mid v)=\min(p^d(v),p^t(v))$$

若 p^d(v)=0，该采样事件不发生，联合概率为零。所有 Token 的采样事件互斥且穷尽可能结果，因此由全概率公式：

$$P(A)=\sum_vP(v,A)=\sum_v\min(p^d(v),p^t(v))$$

![概率树](../../../source/推理系统/投机解码/DSpark/04-DSpark-Confidence-Head/08-tree.png)

利用恒等式 min(a,b)=(a+b-|a-b|)/2，以及两个分布各自和为 1：

$$c_k^*=1-\frac12\sum_v|p_k^d(v)-p_k^t(v)|=1-D_{TV}(p_k^d,p_k^t)$$

这是固定前缀下标准随机接受规则的理论期望。Greedy 或温度、Top-p 等采样策略改变时，必须使用与实际接受规则匹配的分布。

## 11 数值示例与张量计算

| Token | Draft | Target | 条件接受 | 联合接受 |
|---|---:|---:|---:|---:|
| A | 60% | 30% | 50% | 30% |
| B | 30% | 50% | 100% | 30% |
| C | 10% | 20% | 100% | 10% |

联合接受之和为 70%，TV Distance 为 0.30。对相同的前缀重复采样并验证，理论接受率为 70%。

![概率重叠](../../../source/推理系统/投机解码/DSpark/04-DSpark-Confidence-Head/09-overlap.png)

```python
# [B,K,V] -> [B,K,1]
label = torch.minimum(draft_probs, target_probs).sum(-1, keepdim=True)
```

## 12 完整训练流程（重点）

![联合训练计算图](../../../source/推理系统/投机解码/DSpark/04-DSpark-Confidence-Head/10-training.png)

1. 冻结主模型处理真实训练序列，提取历史上下文特征和对应目标位置概率。
2. Draft Backbone 使用 Anchor + Mask，不将真实未来 Token 泄漏给并行 Backbone。
3. Teacher Forcing 使用 previous_ids=token_ids[:,:-1]，next_labels=token_ids[:,1:]。
4. 一次批量查表得到 [B,K,r]，结合 [B,K,H] 生成草稿 logits 和 Confidence logits。
5. 对齐 Target 与 Draft 的 [B,K,V] 分布，逐位置计算 [B,K,1] 理论标签。
6. BCE 比较 Confidence 预测与标签，反向传播更新参数。

训练不需要等待逐位置采样；推理则存在实际前序 ID 的串行依赖。

![训练与推理](../../../source/推理系统/投机解码/DSpark/04-DSpark-Confidence-Head/11-teacher.png)

## 13 BCE Loss 与梯度

$$L_{conf,k}=-[c_k^*\log c_k+(1-c_k^*)\log(1-c_k)]$$

固定监督标签时，若 z=fWc，c=σ(z)，则：

$$\frac{\partial L}{\partial z}=c-c^*,\quad \frac{\partial L}{\partial W_c}=f^T(c-c^*)$$

![BCE 曲线](../../../source/推理系统/投机解码/DSpark/04-DSpark-Confidence-Head/12-bce.png)

标签 0.9、预测 0.6 时梯度为 -0.3；预测 0.95 时梯度为 +0.05。单样本最优预测为标签本身，但共享权重无法保证每个训练样本均达到最优。软标签可以降低采样监督的随机噪声。

## 14 整体联合训练

延续第三篇的论文口径：冻结 Target、共享 Embedding 和 LM Head，训练草稿 Backbone、特征融合、Sequential Head、Confidence Head。

$$L=0.1L_{ce}+0.9L_{tv}+1.0L_{conf}$$

本系列采用位置权重 $w_k=\exp(-(k-1)/K)$ 描述加权损失。CE 监督下一 Token，TV Loss 监督完整概率分布，Confidence Loss 监督接受概率。注意论文命名的单位置 TV Loss 使用 L1 距离，数学 TV Distance 为其一半。具体系数、归一化及 detach/梯度隔离以论文版本和实际训练代码为准，本次未重新核对源码。

## 15 资源开销

独立参数 H+r=4352，BF16 约 8.5 KiB，不含可选 bias。按乘加计 2 FLOPs，单位置约 8704 FLOPs。相比 Markov Head 的 7680 万参数非常小，但 FLOPs 不等于实际延迟。

![训练资源复用](../../../source/推理系统/投机解码/DSpark/04-DSpark-Confidence-Head/13-reuse.png)

标签构造依赖昂贵的 Target 和 Draft Forward，但可复用分布匹配已有结果：$c_k^*=1-0.5L_{tv,k}$。不必仅为 Confidence 再执行一次主模型。以 B=32、监督位置数 1024、V=150000 为例，两份完整 BF16 概率张量约 18.31 GiB；FP32 约 36.62 GiB。实际峰值受分块、融合算子和并行策略影响，不包含权重和其他激活。主模型激活缓存及通信值得进一步分析。

## 16 STS：Sequential Temperature Scaling

训练后概率可能失准。调度需要前缀存活概率，而非仅需要排序：

$$\hat c_k=\sigma(z_k/T_k),\quad a_k=\prod_{i=1}^k\hat c_i$$

严格链式法则需要正确的条件概率；实际路径上的预测累乘是估计值。假设每步预测 0.9、真实条件概率 0.8，则第八位置分别为 43.05% 与 16.78%，高估约 2.57 倍。

![累乘误差](../../../source/推理系统/投机解码/DSpark/04-DSpark-Confidence-Head/14-prefix.png)

![温度校准](../../../source/推理系统/投机解码/DSpark/04-DSpark-Confidence-Head/15-temperature.png)

T>1 将概率向 0.5 收缩，T<1 则使其更极端。延续会话中的 STS 描述，在独立验证集上从左至右搜索每个位置的温度，固定已校准的前序温度，以累计前缀 ECE 为目标。校准无需重新训练整个 Backbone；具体搜索实现本次未复核。

![顺序校准](../../../source/推理系统/投机解码/DSpark/04-DSpark-Confidence-Head/16-sts.png)

## 17 Hardware-aware Scheduler

选择验证长度 l，正常无终止情况下期望输出 $\tau=1+\sum_{k=1}^l a_k$，额外 1 是补偿或 bonus Token。多请求时，N=R+Σl_r，τ=R+Σ_rΣ_k a_{r,k}；吞吐量目标为 $\Theta=\tau\operatorname{SPS}(N)$。SPS 为对应主模型计算规模的步速，实际需要硬件 profiling。

![多请求优先级](../../../source/推理系统/投机解码/DSpark/04-DSpark-Confidence-Head/17-scheduler.png)

![硬件成本示例](../../../source/推理系统/投机解码/DSpark/04-DSpark-Confidence-Head/18-cost.png)

低负载下增加验证位置的边际成本可能较低；高负载时低收益位置可能挤占其他请求的资源。图中曲线完全是假设示例，并非真实硬件测量。

## 18 非预知性约束

是否将第 k 个草稿纳入验证的决策不能依赖该 Token 本身的采样结果。因为 c_{k+1} 依赖 x_k，不能借助 c_{k+1} 回溯决定是否纳入 k，否则可能引入选择偏差。逐步扩展与 Early Stopping 用于满足此信息约束；目标单峰时局部停止才有全局最优保证。

![因果调度约束](../../../source/推理系统/投机解码/DSpark/04-DSpark-Confidence-Head/19-causality.png)

## 19 PyTorch 机制示例

以下为教学实现，非官方源码。省略 padding mask、分布式处理、Anchor Packing、完整 Scheduler。示例 detach 标签，但保留预测分支的梯度，官方梯度隔离需另行核对。

```python
import torch
import torch.nn as nn
import torch.nn.functional as F

class ConfidenceHead(nn.Module):
    def __init__(self, H, r):
        super().__init__()
        self.proj = nn.Linear(H+r, 1, bias=False)
    def forward(self, h, e):
        return self.proj(torch.cat([h,e], dim=-1))

# training: token_ids contains anchor plus K true future IDs
previous_ids = token_ids[:, :-1]
next_labels = token_ids[:, 1:]
h = backbone(draft_block, target_features) # [B,K,H]
e = markov.w1(previous_ids)               # [B,K,r]
draft_logits = lm_head(h) + markov.w2(e)
pd = draft_logits.float().softmax(-1)
pt = target_logits.float().softmax(-1)     # already aligned
label = torch.minimum(pd, pt).sum(-1, keepdim=True).detach()
z = confidence_head(h,e).float()
loss = F.binary_cross_entropy_with_logits(z,label,reduction='none')
K = z.shape[1]
w = torch.exp(-torch.arange(K,device=z.device)/K)
loss_conf = (loss.squeeze(-1)*w).sum(-1).mean()

# inference: for a single prediction step k (zero-based temperature index)
z = confidence_head(hidden_state, markov_embedding)
c = torch.sigmoid(z / temperature[k])
a = previous_prefix_survival * c
```

## 20 局限性与总结

预测值不是精确接受概率；线性 Head 表达有限；训练与推理前缀分布可能不同；采样策略和校准数据会影响可靠性；Scheduler 依赖硬件性能曲线。Confidence 只能减少低收益验证，不能收回已执行的整个并行 Backbone 计算。

**核心闭环：移位 Hidden State + 前序 ID → Concat/Linear/Sigmoid → 理论接受概率软标签 → BCE 训练 → STS → 前缀概率 → 动态验证。**

系列参考入口（沿用此前会话，未在本次打包重新核验）：[DSpark 论文](https://arxiv.org/abs/2607.05147)、[DeepSpec](https://github.com/deepseek-ai/DeepSpec)、[Speculators](https://github.com/vllm-project/speculators)。
