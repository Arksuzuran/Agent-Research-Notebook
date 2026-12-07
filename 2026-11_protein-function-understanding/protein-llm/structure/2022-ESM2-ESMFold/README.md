# Evolutionary-scale prediction of atomic-level protein structure with a language model

**略读 · 先理解蛋白编码器提供什么能力。**

蛋白序列是氨基酸字母串，结构则是这些氨基酸在三维空间中的位置。此前高精度结构预测通常依赖多序列比对，即从许多相近序列中寻找共同变化。本文研究一个基础问题：只在大量序列上学习“哪些氨基酸会出现在什么位置”，能否学到足以预测结构的信息？

ESM-2 在 UniRef 蛋白序列上做掩码预训练：遮住一部分氨基酸，让模型根据上下文补全。训练后，每个残基对应一个向量，可以交给下游模型。ESMFold 再把这些表示转成原子坐标。输入是一条序列，输出是一份三维结构及置信度；后续蛋白—语言模型常只取 ESM 编码器的向量，再连接文本模型。

**核心贡献**
- 扩大序列模型规模，展示表示中结构信息随之增强，并建立直接从单序列预测结构的 ESMFold。
- 把更快的结构预测用于大规模宏基因组蛋白，构建 ESM Metagenomic Atlas。

实验用已知结构及 CASP、CAMEO 等结构预测测试考察准确度和速度。lDDT 衡量局部原子距离是否接近真实结构，TM-score 衡量整体折叠是否相似；模型自己给出的 pLDDT 是置信度。理解“有结构预测能力”与“能用自然语言解释功能”分别需要什么监督，就能明白后续连接 LLM 的动机。

原文看摘要和 ESMFold 方法总览即可。进入 ProtST、ProtT3 时，记住蛋白编码器输出的是向量序列。

## 原文与版本

**发表** · Science 2023，2022 年首次公开 · [论文来源](https://doi.org/10.1126/science.ade2574)

**PDF** · [Science 期刊版](Evolutionary-scale%20prediction%20of%20atomic-level%20protein%20structure%20with%20a%20language%20model.pdf) · [下载来源](https://rivaslab.org/teaching/MCB128_AIMB/downloads/Lin23.pdf)
