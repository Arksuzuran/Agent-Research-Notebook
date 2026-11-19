# Benchmarking Agentic Large Language Models for Complex Protein-Set Functional Annotation

**略读 · 学会把任务完成和科学判断分别测量。**

同一组蛋白证据交给 agent，能否每次得到一致且合理的功能注释？本文围绕与钙化相关的同源蛋白群做受控审计。输入固定为 73 个 orthogroup、1,705 条序列，以及 Swiss-Prot BLASTP、Pfam/HMMER、DeepTMHMM、SignalP 结果；输出是功能描述和钙化相关性分级。

作者比较 Claude App、带科学技能的 Claude Code 与 Codex 配置，每种重复三次，逐项审核结果。BLAST 提供同源线索，Pfam 提供结构域，DeepTMHMM 和 SignalP 提供跨膜、分泌线索。科学判断需要把这些线索组合起来，检查它们是否足以支撑最终功能说法。

**核心贡献**
- 固定输入与提示，重复运行，建立可复查的蛋白群注释审计。
- 将覆盖率、证据缺失、过度具体的注释和运行间一致性拆开分析。

九次运行都覆盖了全部蛋白群，但相关性分级仍存在明显差异。这里的评测主要依靠证据审计、人工整理和分级一致性，数据是特定案例集合。它能揭示怎样发生过度解释，也提示自动化文件处理与生物学判断需要不同的检查方式。

原文看固定输入和审计规则，再选一个错误案例，追溯“工具结果说了什么、agent 多推断了什么”。这是理解科学 agent evaluation 很直观的一篇。

## 原文与版本

- 年份与发表 · 2026 · bioRxiv 预印本；截至核验日期未核实正式录用
- 定位 · Agentic · 注释可靠性 · 评测
- [发表状态来源](https://www.biorxiv.org/content/10.64898/2026.04.18.719404v1) · 核验日期 2026-11-19
- Protein-Set Annotation Benchmark 为本仓库简称。

[PDF 原件](Benchmarking%20Agentic%20Large%20Language%20Models%20for%20Complex%20Protein-Set%20Functional%20Annotation.pdf)

[原件下载来源](https://www.biorxiv.org/content/10.64898/2026.04.18.719404v1.full.pdf?download=1)
