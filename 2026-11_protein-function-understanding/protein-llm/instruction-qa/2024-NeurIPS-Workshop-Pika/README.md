# PQA: Zero-shot Protein Question Answering for Free-form Scientific Enquiry with Language Models

**精读 · 从“会生成描述”进一步理解“怎样测问答质量”。**

Pika 研究给定序列与自然语言问题后生成回答。困难在于训练数据常含大量相近蛋白，问题又容易围绕固定字段重复；如果测试划分没有隔开相近序列，成绩会高估泛化。作者同时设计数据、模型和生化评测。

**核心贡献**
- 从 Swiss-Prot 构建含摘要、QA 和可评分属性的 Pika-DS，并按 UniRef50 组织去偏与划分。
- 提出 Biochem-Lite 和 Biochem-ReAct，使回答能按生化内容评价，并给出多模态基线。

1. **先看图 1 与 §3.1，PDF 第 3–4 页。** 追踪 Swiss-Prot 注释如何经筛选和 GPT-3.5 转成三个产物。图中的同一份注释可能同时生成训练答案和评测属性，留意它们各自用途。
2. **读数据划分与质控。** Pika-DS 包含 257,167 条序列，来自 185,128 个 UniRef50 簇。理解按序列簇划分为什么比随机分配记录更能考察新蛋白泛化。
3. **重点读 §3.2 和表 1、2，PDF 第 6 页。** Biochem-Lite 从回答提取分子量、辅因子、定位等信息评分；Biochem-ReAct 评价反应、结构域、辅因子等更开放的问题。此处 ReAct 是论文的评测名称，含义要按本节内容理解。
4. **读模型与无 PLM 对照，再看表 3。** 模型输入序列和问题，输出自然语言。比较带蛋白编码器、移除蛋白编码器，以及其他基线，观察生化指标是否变化。
5. **回看文本指标与生化指标的比较。** 找一个语言看着相近却关键属性不同的例子，体会为什么问答评测需要针对内容设计。

最后把它与 ProtT3 的 PDB-QA 样例对照。两篇都叫问答，但问题覆盖和评分对象有所不同，这会直接影响“模型理解了什么”的解释。

## 原文与版本

- 年份与发表 · 2024 · NeurIPS 2024 Workshop — AI for New Drug Modalities
- 定位 · 传统 · 开放式问答 · 数据与评测
- [发表状态来源](https://openreview.net/forum?id=z54ZEqbU2m) · 核验日期 2026-11-19
- 收录 NeurIPS Workshop 工作，使用作者公开的 arXiv 版本。

[PDF 原件](PQA%EF%BC%9A%20Zero-shot%20Protein%20Question%20Answering%20for%20Free-form%20Scientific%20Enquiry%20with%20Language%20Models.pdf)

[原件下载来源](https://arxiv.org/pdf/2402.13653)
