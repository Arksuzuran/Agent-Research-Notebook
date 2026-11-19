# 蛋白质大模型 × LLM 热点

## 2026-11-19 新增论文

| 论文 | 年份与发表 | 任务 |
| --- | --- | --- |
| [GO-Agent](2026-PSB-GO-Agent/README.md) | 2026 · Pacific Symposium on Biocomputing（PSB）2026，论文集 | Agentic · GO 注释 · 工具与证据 |
| [ProtRLSearch](2026-arXiv-ProtRLSearch/README.md) | 2026 · arXiv 预印本；截至核验日期未核实正式录用 | Agentic · 多轮搜索 · RL · 基准 |
| [Speak to a Protein](2026-JCIM-Speak-to-a-Protein/README.md) | 2026 · Journal of Chemical Information and Modeling（JCIM），66(19)，12391–12401 | Agentic · 交互分析 · Harness · 结构证据 |
| [Protein-Set Annotation Benchmark](2026-bioRxiv-Protein-Set-Annotation/README.md) | 2026 · bioRxiv 预印本；截至核验日期未核实正式录用 | Agentic · 注释可靠性 · 评测 |
| [AutoProteinEngine](2025-COLING-Industry-AutoProteinEngine/README.md) | 2025 · COLING 2025，Industry Track | Agentic · 邻近任务 · AutoML · 工具编排 |

## 首批论文

- [PFUA](2026-PFUA/README.md) · ACL 2026 主会长文
- [Protein as a Second Language for LLMs](2025-Protein-as-a-Second-Language/README.md) · 2025 年 arXiv 预印本
- [ProtAgent](2026-ProtAgent/README.md) · 2026 年 arXiv 预印本

本轮阅读重点。新论文直接按篇建 `年份-会议或期刊-简称/` 子目录，一篇论文可以有多个热点标签。

初筛时确认两件事：

1. **蛋白任务是什么？** 记清楚模型输入、产物、数据和评价标准。
2. **通用 LLM 方法改变了任务的哪个环节？** 可以是工具调用或 harness、训练策略、数据与环境构建，也可以是 agent 评测。优先收录这些方法是核心贡献、并在蛋白质任务上得到验证的工作。

读完后记一条最重要的结果，以及作者用什么对照把收益归因到该方法。数据合成类另外记录产物属于静态样本、预生成轨迹还是交互环境。邻近的通用方法可以链接到 [llm-frontiers/](../llm-frontiers/)，相关的传统任务基线可以链接到 [protein-llm/](../protein-llm/)。
