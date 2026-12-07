# ProtLLM: An Interleaved Protein-Language LLM with Protein-as-Word Pre-Training

**略读 · 一段文本里可以同时出现多个蛋白。**

单条“序列—描述”配对很适合学习蛋白自身属性，但文献常讨论多个蛋白之间的作用。ProtLLM 希望在同一上下文里混合蛋白和自然语言，并支持功能预测、相互作用判断和按描述寻找蛋白。

做法是把整个蛋白的编码表示映射成 LLM 可以接收的一个“词”，让蛋白表示与文本 token 交错出现。模型还建立候选蛋白词表，使生成过程既能预测文字，也能选择蛋白。这里的 protein-as-word 是接口设计，原始序列仍由蛋白编码器处理。

**核心贡献**
- 提出交错蛋白—文本建模和蛋白候选预测，使多蛋白上下文与示例学习成为可能。
- 构建 InterPT，包含 PubMed 多蛋白段落、UniProt／STRING 注释及 Mol-Instructions 指令数据。

表 1 列出各来源，能看到旧数据被重新组合。表 2 用 EC、GO 多标签预测的 AUPR／Fmax，以及蛋白相互作用预测准确率评测传统任务；另有上下文示例实验和功能蛋白检索案例。模型在常规任务上要经过监督训练，少样本示例实验则研究给提示中的例子能否改变预测。

原文看 §3.3、表 1 和表 2，再看上下文学习实验。注意它新增的能力是什么，以及支持该能力的数据长什么样。

## 原文与版本

- 年份与发表 · 2024 · ACL 2024，主会长文
- 定位 · 传统 · 蛋白—文本交错预训练
- [发表状态来源](https://aclanthology.org/2024.acl-long.484/) · 核验日期 2026-11-19

[PDF 原件](ProtLLM%EF%BC%9A%20An%20Interleaved%20Protein-Language%20LLM%20with%20Protein-as-Word%20Pre-Training.pdf)

[原件下载来源](https://aclanthology.org/2024.acl-long.484.pdf)
