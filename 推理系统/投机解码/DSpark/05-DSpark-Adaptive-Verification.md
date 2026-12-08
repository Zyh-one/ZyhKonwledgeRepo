# DSpark 第五部分：Adaptive Verification 与 Verification Budget 自动计算机制

> 技术学习报告｜从模型置信度到 vLLM 运行时调度

## 0. 整体架构

`enable_adaptive_verification: true` 启用自适应验证机制。在常规 Scheduler 确定本轮基础计算任务后，动态选择额外参与主模型验证的 Draft Token 数量，以最大化单轮预期有效输出吞吐量。

![整体架构](../../../source/推理系统/投机解码/DSpark/05-DSpark-Adaptive-Verification/01_architecture.png)

整个机制分为四部分：预期收益的描述、预期成本的计算、收益与成本的衡量、CPU/GPU 异步协同。前三部分属于算法设计，第四部分属于工程实现。

Verification Budget（记为 $B$）是本轮额外参与验证的 Draft Token 总数，不包括已调度的 Prefill Token 和 Decode 基础输入 Token。分配到零预算的 Decode 请求仍可正常执行单 Token Decode。

## 1. 预期收益的描述（Expected Reward）

### 1.1 Confidence Head 与 Survival Probability

Confidence Head 预测各候选位置的接受概率 $c_i$。投机解码只能连续接受前缀，因此用累乘估计第 $i$ 个候选位置的存活概率：

$$S_i=\prod_{j=1}^{i}c_j$$

![置信度与存活概率](../../../source/推理系统/投机解码/DSpark/05-DSpark-Adaptive-Verification/02_survival_probability.png)

若各位置置信度为 0.95、0.90、0.80、0.70、0.60，则对应的前缀存活概率为 0.95、0.855、0.684、0.4788、0.28728。这里的乘积是概率估计；若各置信度是给定前缀接受后的条件概率，则乘积对应概率链式法则。

### 1.2 全局 Top-B 与预期接受数

将当前 Batch 中所有可验证位置的存活概率降序排列，给定预算 $B$，选择最高的 $B$ 个位置（相同分数时需保持前缀约束）。由于每个请求的存活概率单调不增，选择结果可以保持连续前缀。

$$E_{\mathrm{draft}}(B)=\sum_{i=1}^{B}S_{(i)}$$

这是期望接受数，而非实际接受数。每个位置的接受指示变量期望等于其存活概率，因此可以直接求和，不要求这些指示变量彼此独立。

### 1.3 基础采样收益：不是 Anchor Token

| 请求类型 | 本轮基础输出收益 |
|---|---|
| Decode，全部 Draft 接受 | 1 个 Bonus Token |
| Decode，存在拒绝 | 1 个 Replacement Token |
| Decode，验证预算为 0 | 1 个普通采样 Token |
| Prefill，最后一个 Chunk | 1 个首次采样 Token |
| Prefill，中间 Chunk | 0 |

Anchor Token 是上一轮已经输出、本轮必须输入主模型的 Token，不计入本轮新增输出。若接受了 $k$ 个 Draft Token，本轮通常产生 $k+1$ 个新 Token（忽略 EOS、长度限制等提前终止条件）。概率式拒绝采样的 Replacement Token 来自修正后的分布。

设 $N_{\mathrm{sampling}}$ 为本轮能够产生新输出的请求数，则：

$$\boxed{E(B)=N_{\mathrm{sampling}}+\sum_{i=1}^{B}S_{(i)}}$$

**产物：** 给定 $B$，得到本轮预计有效输出 Token 数量。随着 $B$ 增大，预期收益增加、边际收益递减。

## 2. 预期成本的计算（Expected Cost）

$$\boxed{C(B)=C_{\mathrm{verify}}(T+B)+C_{\mathrm{draft}}(R)}$$

| 符号 | 含义 |
|---|---|
| $T$ | 本轮非 Draft Token 数，包括已调度 Prefill Token 和 Decode 基础输入 |
| $B$ | 额外参与验证的 Draft Token 数 |
| $R$ | 参与 Draft 生成的请求数 |
| $C_{\mathrm{verify}}$ | 主模型执行成本 |
| $C_{\mathrm{draft}}$ | Draft 模型执行成本 |

### 2.1 Hardware Profiling 与成本表

启动时构造不同 Shape 的 Dummy Batch，测量执行时间，建立成本查询表。此前报告描述每个 Shape 测量五次取中位数，并考虑 Graph Padding；具体实现应以对应版本源码为准。

![两类成本表](../../../source/推理系统/投机解码/DSpark/05-DSpark-Adaptive-Verification/03_cost_tables.png)

运行时直接查表，不需要每轮重新执行性能测试。在固定候选 Block 长度和 $R$ 的预算搜索中，Draft Cost 是常量；Verify Cost 随 $T+B$ 改变。即使预算为零，已经执行的 Draft 计算成本也不会消失。

### 2.2 CUDA Graph 的影响

![CUDA Graph 成本曲线](../../../source/推理系统/投机解码/DSpark/05-DSpark-Adaptive-Verification/04_graph_cost.png)

同一 Graph Shape 内增加 Token 的额外成本可能较低；跨越 Shape 边界可能导致明显的成本增加。成本表可以反映这种非线性、阶梯状特征。真实成本也取决于上下文长度、Attention Backend 和硬件等因素，查表仅为估计。

**产物：** 给定 $B$，估算当前 Step 的执行耗时。

## 3. 收益与成本的衡量（Budget Optimization）

目标是最大化预期输出吞吐量，而不是最大化单轮接受数或 Acceptance Rate。

$$Q(B)=\frac{E(B)}{C(B)}$$

$$\boxed{B^*=\arg\max_{0\leq B\leq M}\frac{N_{\mathrm{sampling}}+\sum_{i=1}^{B}S_{(i)}}{C_{\mathrm{verify}}(T+B)+C_{\mathrm{draft}}(R)}}$$

$M$ 是本轮可验证的候选总数，预算还受常规调度容量限制。

### 3.1 教学示例

3 个 Decode 请求，各最多 4 个 Draft Token，存活概率分别为：

- A：0.95、0.85、0.70、0.50
- B：0.90、0.75、0.40、0.20
- C：0.60、0.35、0.15、0.05

| B | 预期输出 | 总耗时 (ms) | 预期吞吐 (tok/s) |
|---:|---:|---:|---:|
| 0 | 3.00 | 12 | 250.0 |
| 2 | 4.85 | 12 | 404.2 |
| 4 | 6.45 | 12 | 537.5 |
| 6 | 7.75 | 14 | 553.6 |
| 8 | 8.65 | 14 | 617.9 |
| 10 | 9.20 | 20 | 460.0 |
| 12 | 9.40 | 20 | 470.0 |

![预算与吞吐量](../../../source/推理系统/投机解码/DSpark/05-DSpark-Adaptive-Verification/05_budget_optimization.png)

在该教学成本设定下，最优预算为 8。所有耗时和概率为假设数据，非真实 vLLM Profiling 结果。

### 3.2 等价算法伪代码

```python
survival = np.sort(survival_probs)[::-1]
budgets = np.arange(len(survival) + 1)
expected_outputs = N_sampling + np.concatenate([
    [0], np.cumsum(survival)
])
expected_costs = verify_cost_table[T + budgets] + draft_cost_table[R]
throughput = expected_outputs / expected_costs
best_budget = np.argmax(throughput)
```

这是原理伪代码，不是 vLLM 原始源码。核心操作为排序、累加、查表、除法、Argmax；不需要额外训练调度模型。置信度、并发、Prefill 基础负载和 Graph 边界变化都会影响最优预算。

**产物：** 当前 Step 的最优全局预算 $B^*$。

## 4. CPU/GPU 异步协同（Asynchronous Coordination）

### 4.1 问题与解决方案

Confidence Head 在 GPU 上执行。若 CPU 每次必须等待最新置信度 D2H 后才能计算预算，GPU 可能等待 CPU 的结果，破坏异步执行流水线。

将决策拆为两部分：

| | Budget Sizing | Budget Allocation |
|---|---|---|
| 设备 | CPU | GPU |
| 数据 | 较旧的 Confidence 和当前计算规模 | 最新候选存活概率 |
| 决策 | 总共验证多少 Token | 具体选择哪些候选位置 |
| 输出 | 全局预算 B | 各请求实际验证长度 |

![异步协同与逻辑时序](../../../source/推理系统/投机解码/DSpark/05-DSpark-Adaptive-Verification/06_async_coordination.png)

图为逻辑依赖关系，不代表精确的源码调用时序；省略 Stream、Buffer 等实现细节。

### 4.2 示例与正确性

CPU 依据旧概率估计总预算为 8，旧概率对应 A/B/C/D 的可能分配为 4/3/1/0；GPU 基于最新概率可重新分配为 1/4/2/1，总预算仍为 8。

旧数据可能使总预算偏离最优，但不会直接决定 Token 接受与否。正确实现的无损投机解码仍由主模型及拒绝采样完成实际验证。异步设计以预算估计的时效性换取更好的流水线效率。

**产物：** 基于当前候选概率的各请求实际验证长度。

## 5. 机制总结与设计边界

![运行时流程](../../../source/推理系统/投机解码/DSpark/05-DSpark-Adaptive-Verification/07_runtime_pipeline.png)

| 模块 | 输入 | 操作 | 输出 |
|---|---|---|---|
| 预期收益 | Confidence、采样请求数 | 累乘、排序、累加 | E(B) |
| 预期成本 | 基础计算量、Draft 请求数、成本表 | 查表 | C(B) |
| 收益成本衡量 | E(B)、C(B) | 吞吐量估计、Argmax | B* |
| 异步协同 | 旧 Confidence、最新 Confidence | CPU Sizing、GPU Allocation | 各请求验证长度 |

Adaptive Verification 不替代常规 Scheduler，不直接裁剪 Prefill 或 Anchor，不改变候选 Block 的最大长度。它优化预期输出吞吐量，并不直接优化 TTFT、TPOT 或 SLO Goodput。

核心工程价值：**模型感知 + 硬件感知 + 负载自适应 + 异步执行**。通过可解释的数学优化完成 Step-Level、Request-Level、Token-Level 的动态调度。

## 6. 参考资料与范围说明

以下链接沿用此前讨论，未在本次格式转换中重新验证：

- [vLLM Adaptive Verification 技术文章](https://vllm.ai/blog/2026-08-14-dspark-adaptive-verification)
- [vLLM Adaptive Verification 配置文档](https://docs.vllm.ai/en/stable/features/speculative_decoding/adaptive_verification/)
- [adaptive_verification.py 源码接口](https://docs.vllm.ai/en/latest/api/vllm/v1/worker/gpu/spec_decode/adaptive_verification/)

本文以此前讨论及六页 PDF 报告为基础，未独立核验 vLLM-MLU 分支的 Profiling、Graph 和异步机制。所有示例性能数据均为教学假设。图片为此前报告中矢量示意图的独立 PNG 导出，使用相对路径引用，可在 Markdown 阅读器中离线查看。
