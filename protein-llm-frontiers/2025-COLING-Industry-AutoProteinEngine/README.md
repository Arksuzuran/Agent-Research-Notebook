# AutoProteinEngine: A Large Language Model Driven Agent Framework for Multimodal AutoML in Protein Engineering

**略读 · 看 agent 如何自动组织建模实验。**

生物学研究者可能有实验数据和预测需求，却不熟悉模型选择、数据处理和调参。AutoPE 把自然语言任务转成 AutoML 流程：读取用户数据，选择序列或结构图模型，训练、搜索超参数，再解释结果。输入是带标签的数据和任务要求，输出是预测模型、结果及分析。

它的执行价值主要来自把已有建模步骤连接起来。LLM 负责理解请求和调用模块，具体预测仍由蛋白模型完成。HPO 即超参数优化，是自动尝试不同学习率、模型配置等设置，依据验证表现选择方案。

**核心贡献**
- 为蛋白序列与图建模提供自然语言驱动的自动工作流。
- 将数据库检索、建模和自动调参整合，并用真实任务与消融检验效果。

实验是 Brazzein 甜度分类和 STM1221 酶活回归。分类看 F1、准确率、排序相关等，回归看 RMSE、MAE 和 R²；前两者衡量预测误差，R² 衡量解释目标变化的程度。表 1 中自动调参的 F1 最好，但人工微调的准确率更高，说明类别分布和指标选择会影响结论。表 2 比较酶活预测误差，另有去掉 HPO 的对照。

原文看图 2、表 1、表 2 即可。把它放在邻近阅读位置，理解 agent 如何执行一个建模任务。

## 原文与版本

- 年份与发表 · 2025 · COLING 2025，Industry Track
- 定位 · Agentic · 邻近任务 · AutoML · 工具编排
- [发表状态来源](https://aclanthology.org/2025.coling-industry.36/) · 核验日期 2026-11-19

[PDF 原件](AutoProteinEngine%EF%BC%9A%20A%20Large%20Language%20Model%20Driven%20Agent%20Framework%20for%20Multimodal%20AutoML%20in%20Protein%20Engineering.pdf)

[原件下载来源](https://aclanthology.org/2025.coling-industry.36.pdf)
