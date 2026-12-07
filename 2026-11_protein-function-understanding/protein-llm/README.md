# 传统蛋白质大模型

## 2026-11-19 新增论文

| 论文 | 年份与发表 | 任务 |
| --- | --- | --- |
| [Prot2Text](function-prediction/2024-AAAI-Prot2Text/README.md) | 2024 · AAAI 2024，主会 Technical Track | 传统 · 多模态功能描述 |
| [InstructProtein](instruction-qa/2024-ACL-InstructProtein/README.md) | 2024 · ACL 2024，主会长文 | 传统 · 知识指令 · 双向生成 |
| [ProtLLM](sequence-text/2024-ACL-ProtLLM/README.md) | 2024 · ACL 2024，主会长文 | 传统 · 蛋白—文本交错预训练 |
| [Mol-Instructions](instruction-qa/2024-ICLR-Mol-Instructions/README.md) | 2024 · ICLR 2024，主会 | 传统 · 静态指令数据 |
| [Pika / PQA](instruction-qa/2024-NeurIPS-Workshop-Pika/README.md) | 2024 · NeurIPS 2024 Workshop — AI for New Drug Modalities | 传统 · 开放式问答 · 数据与评测 |

## 首批论文

- [ESM-2 / ESMFold](structure/2022-ESM2-ESMFold/README.md) · Science 2023，2022 年首次公开
- [ProtST](sequence-text/2023-ProtST/README.md) · ICML 2023
- [ProtT3](instruction-qa/2024-ProtT3/README.md) · ACL 2024 主会长文

按任务放置论文，新论文路径用 `任务/年份-会议或期刊-简称/`。第一篇论文归入某个任务时，再创建对应的任务子目录。

| 任务子目录 | 主要阅读问题 |
| --- | --- |
| `sequence-representation/` | 如何学习蛋白质序列表示，预训练目标如何关联下游能力？ |
| `function-prediction/` | 如何从序列或结构预测功能、定位和其他性质，结果如何验证？ |
| `structure/` | 结构在模型中是输入、监督信号还是预测目标？ |
| `sequence-text/` | 序列或结构如何和文本对齐，如何做跨模态检索与描述？ |
| `instruction-qa/` | 如何构造蛋白指令数据，如何衡量问答与推理质量？ |
| `generation/` | 蛋白序列或结构生成工作以什么输入、输出和评估协议定义任务？ |

跨多个任务的工作按论文的主要研究问题归档，其余任务写进笔记标签。入门先读序列表示、功能预测、序列—文本和指令问答。
