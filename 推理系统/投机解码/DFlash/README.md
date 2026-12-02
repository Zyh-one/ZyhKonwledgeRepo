# DFlash

DFlash（Block Diffusion for Flash Speculative Decoding，ICML 2026）是一种扩散式草稿网络的投机解码方案：用单次块级并行前向一次给出多个候选 token，再由目标模型因果验证。本目录按"背景与动机 → 推理流程与前向传播"两篇组织，不覆盖训练方法和后续变体（DSpark）。

## 阅读顺序

1. [01｜DFlash 基础](01-DFlash基础.md) —— 自回归 Decode 瓶颈、投机解码位置、与递归 MTP 和 Mask 扩散的关系、适用场景。
2. [02｜DFlash 推理与前向传播](02-DFlash推理与前向传播.md) —— 目标特征提取与融合、Anchor + Mask 块、双来源 QKV、`[1,32,16,1040]` Attention、增量缓存与计算量对比。

原始压缩包（`dflash_01.zip`、`dflash_02.zip`）保留在目录下，内容已拆分为上述两篇。
