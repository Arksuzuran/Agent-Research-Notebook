# Mol-Instructions: A Large-Scale Biomolecular Instruction Dataset for Large Language Models

**略读 · 认识经常被后续论文复用的指令数据。**

通用 LLM 接受自然语言指令，但蛋白知识主要以序列和数据库字段保存。本文的切入点是把这些已有资源变成可用于监督微调的“指令—输入—答案”，覆盖分子、蛋白和生物医学文本三部分。

蛋白部分以 Swiss-Prot 为主要来源，并补充高质量 TrEMBL 注释。作者设计任务描述和模板，把功能、催化活性、结构域等字段转成训练答案，并用 MMseqs 聚类处理冗余。比如输入一条序列和“描述催化活性”的要求，输出注释对应的自然语言。模型通过学习这些样本获得领域任务能力。

**核心贡献**
- 发布覆盖多类生物分子任务的指令数据与模型。
- 提供数据提取、文本化和质控流程，让领域数据库能够进入指令微调。

蛋白理解实验比较微调模型与通用、科学语言模型，主要看参考文本重合类指标，包括 ROUGE；生成任务还有各自指标。看图 5 时要区分分子实验与蛋白实验。训练答案来自注释，因此提高对注释的复现能力，是理解这些实验结果的重要起点。

原文只看图 2、§3.3–3.5 与图 5。后续 PFUA 和 ProtAgent 再使用 Mol-Instructions 时，回来检查它们取了哪些任务、怎样划分以及如何评分。

## 原文与版本

- 年份与发表 · 2024 · ICLR 2024，主会
- 定位 · 传统 · 静态指令数据
- [发表状态来源](https://proceedings.iclr.cc/paper_files/paper/2024/hash/d346d91999074dd8d6073d4c3b13733b-Abstract-Conference.html) · 核验日期 2026-11-19

[PDF 原件](Mol-Instructions%EF%BC%9A%20A%20Large-Scale%20Biomolecular%20Instruction%20Dataset%20for%20Large%20Language%20Models.pdf)

首次预印本为 2023 年；本地 PDF 为 arXiv v5，包含 ICLR 2024 会议标注。

[原件下载来源](https://arxiv.org/pdf/2306.08018)
