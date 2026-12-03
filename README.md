# Protein-LLM-Paper-Reading

以蛋白质功能理解、描述、问答和证据推理为中心，追踪蛋白质—语言模型向工具型 agent 的发展，以及支撑它们的数据、训练和评测。先建立基础知识和任务地图，完成首轮阅读后，再回到 `ours/` 讨论稿件和实验。

## 阅读目录

| 目录 | 收录范围 | 阅读目标 |
| --- | --- | --- |
| [llm-frontiers/](llm-frontiers/) | 通用 LLM 方法，优先关注 Agentic RL、tool calling、harness、XRPO、Data Synthesis 和 Agentic Evaluation | 看懂工具、任务环境、训练信号和评测协议 |
| [protein-llm/](protein-llm/) | 传统蛋白质大模型，按具体任务组织 | 建立对输入模态、任务、数据来源、基线和指标的基本认识 |
| [protein-llm-frontiers/](protein-llm-frontiers/) | 蛋白功能理解专题，含 agent、静态对照与邻域方法 | 本轮重点。理解通用方法如何适配蛋白任务，以及论文如何验证收益 |

`ours/` 存放本组稿件，与外部论文阅读目录并列。

## 推荐阅读顺序

这条路线先建立蛋白—语言模型的基本认识，再看问答数据与评测，最后进入工具型 agent、训练和环境构建。专题论文均可先读各篇笔记，按需要打开原文。新的主题阅读顺序见 [蛋白质功能理解与 LLM 前沿](protein-llm-frontiers/README.md)。

第一段是第 1–4 篇，理解序列怎样进入文本模型。第二段是第 5–9 篇，理解同一批注释怎样成为不同任务和监督信号。第三段是第 10–15 篇，看工具、执行框架与证据评测。第四段是第 16–21 篇，再看策略训练和环境合成。每段读到概念能和具体输入输出对应，就继续下一段；公式和实现细节可以在第二轮返回。

| 顺序 | 论文与笔记 | 方式 | 读这一篇的目的 |
| --- | --- | --- | --- |
| 1 | [ESM-2 / ESMFold](protein-llm/structure/2022-ESM2-ESMFold/README.md) | 略读 | 认识蛋白编码器、结构预测与文本理解的关系 |
| 2 | [ProtST](protein-llm/sequence-text/2023-ProtST/README.md) | 略读 | 理解文字监督怎样改变蛋白表示 |
| 3 | [Prot2Text](protein-llm/function-prediction/2024-AAAI-Prot2Text/README.md) | 略读 | 认识序列／结构到功能描述的生成任务 |
| 4 | [ProtT3](protein-llm/instruction-qa/2024-ProtT3/README.md) | 精读 | 看懂连接模块、两阶段训练及模态消融 |
| 5 | [Mol-Instructions](protein-llm/instruction-qa/2024-ICLR-Mol-Instructions/README.md) | 略读 | 追踪数据库字段怎样变成指令样本 |
| 6 | [InstructProtein](protein-llm/instruction-qa/2024-ACL-InstructProtein/README.md) | 略读 | 比较知识图谱引导的数据组织 |
| 7 | [ProtLLM](protein-llm/sequence-text/2024-ACL-ProtLLM/README.md) | 略读 | 理解多蛋白上下文与蛋白—文本交错建模 |
| 8 | [Pika / PQA](protein-llm/instruction-qa/2024-NeurIPS-Workshop-Pika/README.md) | 精读 | 理解同源划分、生化内容评测与开放式 QA |
| 9 | [Protein as a Second Language for LLMs](protein-llm-frontiers/B6_2025_arXiv_Protein-as-a-Second-Language/README.md) | 略读 | 认识冻结模型加上下文示例的路线 |
| 10 | [GO-Agent](protein-llm-frontiers/A2_2026_PSB_GO-Agent/README.md) | 略读 | 先看工具证据怎样用于更新 GO 注释 |
| 11 | [Interleaved Tool-Call Reasoning for Protein Function Understanding](protein-llm-frontiers/A1_2026_ACL_PFUA/README.md) | 精读 | 观察推理、真实工具执行与证据整合 |
| 12 | [ScienceAgentBench](llm-frontiers/2024-ScienceAgentBench/README.md) | 精读 | 理解可执行科学任务的成功标准 |
| 13 | [Protein-Set Annotation Benchmark](protein-llm-frontiers/A7_2026_bioRxiv_Protein-Set-Annotation-Benchmark/README.md) | 略读 | 用具体案例理解注释过度解释与重复运行 |
| 14 | [Speak to a Protein](protein-llm-frontiers/C1_2026_JCIM_Speak-to-a-Protein/README.md) | 略读 | 认识 harness、三维交互与代码执行 |
| 15 | [AutoProteinEngine](protein-llm-frontiers/C7_2025_COLING_AutoProteinEngine/README.md) | 略读 | 补充了解自动建模与调参工作流 |
| 16 | [ProtAgent](protein-llm-frontiers/A4_2026_arXiv_ProtAgent/README.md) | 精读 | 学习 SFT→RL、回报分配和受控实验 |
| 17 | [ORI](protein-llm-frontiers/C6_2026_Nature-Communications_ORI/README.md) | 精读 | 区分 agent PPO 与生成器的湿实验偏好更新，理解实验分母 |
| 18 | [ProtoCycle](protein-llm-frontiers/C5_2026_ACL-Findings_ProtoCycle/README.md) | 精读 | 深入工具环境、反思、GRPO 奖励与设计评测 |
| 19 | [ProtRLSearch](protein-llm-frontiers/A5_2026_arXiv_ProtRLSearch/README.md) | 略读 | 对照多轮搜索、序列模态与过程奖励 |
| 20 | [EnvScaler](llm-frontiers/2026-EnvScaler/README.md) | 精读 | 理解环境、任务、轨迹和验证器的生成 |
| 21 | [XRPO](llm-frontiers/2025-XRPO/README.md) | 略读／第二轮选读 | 选读采样预算与探索方法，放到 RL 之后 |

精读支点共 8 篇。前两篇 ProtT3、Pika 帮助理解传统模型、数据与问答评测；PFUA、ScienceAgentBench、ProtAgent、EnvScaler 分别帮助理解工具证据、科学任务评测、交互训练和环境合成。新增 ORI、ProtoCycle 在 ProtAgent 后构成蛋白设计分支，分别关注湿实验反馈和工具规划训练；可以先从完整笔记了解论文，再按需要对照原文。它们承担不同问题，可以分几轮完成。

## 阅读时随手查的概念

- **PLM 与 LLM**：本文阅读语境里，PLM 通常指蛋白序列模型，LLM 通常指自然语言大模型。蛋白编码器把序列变成向量，连接模块把向量交给文本模型；也有直接把序列作为文本输入的路线。
- **训练数据与推理证据**：训练数据用于更新参数；推理时检索到的注释、文献或工具结果，进入当前上下文。比较论文时，先看模型究竟能读到哪些信息。
- **SFT、RL 与轨迹**：SFT 用已有输入输出或工具示例教模型；RL 让当前模型尝试行动并根据奖励更新。agent 的一条轨迹包含动作、工具观察和最后答案。Harness 负责实际执行这些动作、管理状态并返回结果。
- **分类、检索与生成**：分类选标签，检索在候选集合中排序，生成写出文本。GO 是有层级的多标签功能体系，EC 描述酶催化反应类型。对同一蛋白，三种任务可能使用同一数据源，却需要不同评分。
- **同源划分**：相近蛋白通常共享许多属性。把高度相近的序列放入训练和测试两边，任务可能变得很容易；按序列簇或时间划分，是常见的泛化检验方式。

## 先看懂实验在测什么

| 任务 | 常见指标 | 怎么理解 |
| --- | --- | --- |
| 标签预测 | Accuracy、F1、AUPR、Fmax | Accuracy 看分类是否选对；F1 平衡预测标签的查准与查全；AUPR 汇总阈值变化；Fmax 取最佳阈值的 F1 |
| 适应度或活性预测 | Spearman、RMSE、MAE | 分别关注排序是否一致，以及数值误差多大 |
| 功能描述与 QA | BLEU、ROUGE、BERTScore、属性评分、人工评分 | 前几项比较参考文本的词句或语义相似；属性和人工评分进一步检查关键生物内容 |
| 蛋白—文本检索 | Accuracy、Recall@k | 正确配对是否排第一，或是否进入前 k 个候选 |
| 工具型 agent | 任务成功率、执行率、成本、重复运行一致性 | 代码跑通、任务达标、科学结论合理分别需要检查。成功率的定义要回到各篇协议 |

读结果时按“任务 → 输入信息 → 数据划分 → 指标 → 对照”理解。模态消融拿掉序列或结构，检查它们的作用；训练消融拿掉某个目标或 RL，检查训练选择；工具消融拿掉运行时工具；同骨干比较减少基础模型差异的影响。随机种子重复实验用来观察结果是否稳定。

## 数据来源怎样串起来

Swiss-Prot 是 UniProtKB 中经过人工整理的部分，TrEMBL 主要包含自动注释。GO／EC 等是注释体系，不能只凭名称就认定某篇使用了全新的独立数据。ProtDescribe 把 Swiss-Prot 字段组织成描述；Mol-Instructions 把注释改造成指令；Pika 加入 QA、生化属性评分和序列簇处理；ProtLLM 的 InterPT 再加入 STRING 支持的多蛋白关系和 PubMed 段落。

结构与工具增加了另一层证据。PDB 提供实验结构，AlphaFoldDB 提供预测结构，Pfam 提供结构域家族信息；同源搜索、拓扑预测等工具产生运行时观察。PFUA 与 GO-Agent 学会利用这些观察，ProtAgent 进一步用交互训练策略。EnvScaler 则提供通用环境合成参照。这些路线并行发展，阅读时把“来源、加工、任务、评分”四项连起来，就能追踪不同论文的联系。

2025–2026 年专题增补见 [专题索引](protein-llm-frontiers/README.md)，其中按任务和研究方法列出了静态对照、工具型系统与评测。

## 每篇论文怎么存

每篇论文对应一个主目录。专题论文使用 `编号_年份_发表来源_标题/`，编号和阅读路线见 [专题索引](protein-llm-frontiers/README.md)。基础蛋白与通用 LLM 目录沿用各自的命名方式。目录里的 PDF 使用完整论文标题，Windows 不支持的标点采用全角形式。每篇专题 README 写明输入输出、背景、贡献、方法、实验、局限和版本。精读与略读表示阅读优先级，逐篇笔记都以可独立理解为目标。
