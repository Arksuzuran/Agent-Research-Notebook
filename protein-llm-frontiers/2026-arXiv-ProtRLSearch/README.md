# ProtRLSearch: A Multi-Round Multimodal Protein Search Agent with Large Language Models Trained via Reinforcement Learning

**略读 · 从序列条件下的搜索走到搜索策略训练。**

只用文本检索容易忽略序列信息，而只奖励最终答案，难以直接约束检索关键词和工具选择。本文希望让蛋白序列参与每轮搜索决策，并训练模型逐步获得有用证据。

输入是序列与问题，Planner 计划检索，Retriever 取得信息，Executor 判断证据是否足够并生成报告，必要时给出下一轮查询。RL 的奖励包含答案、关键词、工具和格式四项：分别约束回答与参考的一致性、检索词、工具分配及结构化输出。答案奖励使用 LLM 评分，其他部分依据规定规则比对。

**核心贡献**
- 把蛋白与文本多模态输入引入多轮搜索流程。
- 设计多维训练反馈，并构建 3,000 道、三级难度的 ProtMCQs。

评测包含 ProtMCQs、BioMedMCQs，及 MedMCQA／MedQA，主要看选择题准确率，也比较 token 消耗和时间。去掉序列模态、去掉 RL 的消融分别检查两项设计是否有贡献。医学 QA 成绩用于观察迁移，蛋白方向最值得看的是 ProtMCQs 及其难度划分。

原文看方法总览、四项奖励和消融表。与 ProtAgent 对照时，注意“奖励包含哪些内容”和“奖励如何分配到每一步”是两个不同的设计问题。

## 原文与版本

- 年份与发表 · 2026 · arXiv 预印本；截至核验日期未核实正式录用
- 定位 · Agentic · 多轮搜索 · RL · 基准
- [发表状态来源](https://arxiv.org/abs/2603.01464) · 核验日期 2026-11-19

[PDF 原件](ProtRLSearch%EF%BC%9A%20A%20Multi-Round%20Multimodal%20Protein%20Search%20Agent%20with%20Large%20Language%20Models%20Trained%20via%20Reinforcement%20Learning.pdf)

[原件下载来源](https://arxiv.org/pdf/2603.01464v1)
