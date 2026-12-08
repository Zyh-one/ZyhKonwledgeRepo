# DSpark

DSpark 是 DFlash 之后的半自回归投机解码框架：一次并行 Backbone 给出全部草稿位置的特征，再用两个轻量串行 Head 修正分布与预测接受概率，最后由主模型因果验证。本目录按"背景 → 整体推理 → Markov Head → Confidence Head → Adaptive Verification"五篇组织，覆盖原理、训练与验证预算调度，全部图示与数值均为教学示例。

## 阅读顺序

1. [01｜基础介绍与发展背景](01-DSpark基础介绍与发展背景.md) —— 为什么需要 DSpark、它与投机解码 / DFlash 的关系、核心模块与离线/生产收益。
2. [02｜整体架构与前向推理流程](02-DSpark整体架构与前向推理流程.md) —— Target Prefill、特征融合、Anchor + Mask 草稿块、QKV、两个 Head、动态调度、验证与缓存提交的完整一轮。
3. [03｜Markov Head](03-DSpark-Markov-Head.md) —— 一阶移位预测、低秩偏置、Teacher Forcing 对齐、CE + 分布匹配训练，以及与 RNN 方案的取舍。
4. [04｜Confidence Head](04-DSpark-Confidence-Head.md) —— 理论接受概率的软标签、BCE 训练、STS 与前缀累乘、温度/顺序校准、硬件感知的因果调度。
5. [05｜Adaptive Verification 与 Verification Budget](05-DSpark-Adaptive-Verification.md) —— 置信度累乘的存活概率与预期收益、Hardware Profiling 成本表与 CUDA Graph 阶梯成本、以预期吞吐最大化求最优验证预算，以及 CPU 定预算规模、GPU 定分配的异步协同。

原始压缩包（`DSpark-01-background.zip` 至 `DSpark-04-confidence-head.zip`，以及 `DSpark_05_Adaptive_Verification (2).zip`）保留在目录下，内容已拆分为上述五篇。
