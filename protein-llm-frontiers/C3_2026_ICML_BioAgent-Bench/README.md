# BioAgent Bench: An AI Agent Evaluation Suite for Bioinformatics

## 0. 论文基本信息与研究定位

Dionizije Fa、Marko Čuljak、Bruno Pandža、Mateo Čupić 的 BioAgent Bench 发表于 ICML 2026。它提供分析请求与本地数据，让多个现成 agent 交付可检查的文件，并在可控干扰下比较完成度和稳定性。

| 项目 | 内容 |
|---|---|
| 模型或系统 | 多个通用 LLM 和 harness |
| 方法定位 | Agentic Evaluation |
| 数据与任务 | 端到端生信分析及受控扰动 |

## 1. Background & Problem

科学计算请求的结果可能是列表、表格及图。输出可打开仅代表格式正确，统计方法、样本选择和文件对应关系还可能出错。目标是同时评价工作流按要求进行到什么程度，以及成果是否和参考材料相符。

## 2. Core Idea & Contribution

贡献是人工任务、可复核成果和干扰测试的结合。不同模型和 harness 的组合是评测对象，LLM 评分器是量化手段。没有为题集训练 agent。

## 3. Method

任务描述与输入 → agent 在 harness 内完成分析 → 保存产物 → 对照规定步骤，与参考文件验证。参考实现可供评审定位。评估既有 LLM 对任务进度和结果的判断，也有对中间文件的客观比较。扰动分为坏输入、诱饵文件和冗长提示，逐项测试系统是否发现资料不符。示例：放入同名风格的干扰输入，检查程序用的是任务要求的另一文件。四次重复用于估计产物稳定性，个别高资源题仅一次。

## 4. Experiments

| 表 3（PDF 15），完成率 % | Codex CLI | Claude Code | OpenCode |
|---|---:|---:|---:|
| Claude Opus 4.5 | 100.0 | 96.0 | 93.33 |
| Claude Sonnet 4.5 | 92.5 | 90.0 | 83.33 |
| GPT-5.2 | 92.5 | — | 87.5 |

原表包含更多开闭源模型。表 2 中冗长提示下若干任务完成率下降 100 点，另有任务却上升；平均完成步骤较无扰动少 28%。表 4 用 Jaccard 比较相同记录 ID 的交并比，用 Pearson 衡量可匹配数值的线性一致程度。Jaccard 高也可能持续重复错误结果。完成率是步骤评分，不能直接等同最终发现正确。

## 5. Limitations & Critical Analysis

作者承认 LLM 评分的主观性与成本限制。不同系统受依赖环境、提示和运行次数影响；单次完成率不适合表示罕见失败风险。此轮未对作者代码定版复核。

## 6. Research Insights & Potential Extensions

构造证据文件缺失和表格列错名的成对任务，记录“识别了错误”和“给出可重复结果”两个终点。重复运行比只打一次答案能更直接测环境稳健性。

## 7. 综合评价与后续阅读重点

值得迁移的是表 2 的扰动与产物级协议。看 §4–5、Appendix A.8 和表 3–4，可以据此设计蛋白证据审核。

### 文献版本与原文

ICML 2026 主会。[本地 PDF](<BioAgent Bench： An AI Agent Evaluation Suite for Bioinformatics.pdf>)（18 页） [论文来源](https://proceedings.mlr.press/v306/fa26a.html)。
