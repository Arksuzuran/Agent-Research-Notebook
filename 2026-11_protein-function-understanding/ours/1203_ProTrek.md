# **ProTrek：A trimodal protein language model enables advanced protein searches**

> 2025 年 10 月 2 日在线发表于 **Nature Biotechnology**，正式编入 2026 年 8 月刊，文章类型为 Brief Communication。
>
> - 论文：[Nature Biotechnology](https://doi.org/10.1038/s41587-025-02836-0?utm_source=chatgpt.com)
> - 在线检索平台：[ProTrek Server](https://www.search-protrek.com/?utm_source=chatgpt.com)
> - 研究方向：多模态蛋白质表征学习、跨模态检索、蛋白质功能预测

## Background

（1）传统蛋白质功能预测（BLASTp，MMseqs2，Foldseek）一般是通过序列/结构相似性，找到相似的蛋白质，从而借助相似蛋白质的功能进行间接推断。然而这种推断不总是成立，结构相似不等于功能相似。

（2）传统工具无法直接处理人的自然语言检索需求



## **Core Idea & Contribution**

（1）**统一了序列、结构、自然语言三个模态。** 相比于我们之前阅读的 ProtST，ProTrek 额外显式地引入了结构 Encoder，并实现了任意两个模态之间的检索。

（2）**大规模蛋白质—文本对齐数据的构建。** 作者通过 Swiss-Prot 和 TrEMBL 构建了约 3900 万条蛋白质—文本配对数据，并通过模型自身进行低质量数据筛选。

（3）**以功能语义相似性为核心的蛋白质检索。** ProTrek 不局限于传统同源性搜索，能够检索序列和结构差异较大，但功能相近的蛋白质。