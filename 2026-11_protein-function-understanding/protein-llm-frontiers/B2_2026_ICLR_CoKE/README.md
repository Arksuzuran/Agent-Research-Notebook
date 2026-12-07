# Lost in Tokenization: Context as the Key to Unlocking Biomolecular Understanding in Scientific LLMs

## 0. 论文基本信息与研究定位

Kai Zhuang、Jiawei Zhang、Yumou Liu 等（上海 AI Lab、西湖大学等）的 CoKE 论文发表于 ICLR 2026。固定流程将序列转换为生物学证据，通用或科学 LLM 根据上下文回答功能、通路、位置。研究的是输入信息表达形式，不训练 agent。

| 项目 | 内容 |
|---|---|
| 模型或系统 | Intern-S1、Evolla、DeepSeek 等 |
| 方法定位 | 固定工具增强；无额外训练 |
| 数据与任务 | 蛋白功能、通路与定位问答 |

## 1. Background & Problem

序列是低层输入，域、近缘 GO 和功能文字是已经解释的高层事实。任务是给 $(s,q)$ 或转换后的 $(c,q)$ 生成 $y$。只有源记录字段存在时作者才构造对应题目，参考直接来自注释。示例“位于哪个细胞区室”可以由同源定位和域信息支持；如果两个信号冲突，需要区分证据强度。

## 2. Core Idea & Contribution

论文的贡献是训练外的上下文构造、输入形态对照与“序列难以直接进入 LLM”的分析。传统对齐和检索仍是底层组件。和 A1 相比，区别是步骤由规则预先执行，模型一次读取组织好的资料。

## 3. Method

### 数据流（Fig. 1、Appendix A）

输入序列 → 固定生信工具提取 → 按条件筛选和组合上下文 → 语言模型作答。BLASTp 提供同源条目的 GO，InterProScan 提供域等证据；ProTrek 提供基于学习表示的语义线索。论文限制近缘注释来自同源而非读取目标自身记录。多个来源并非无条件拼接，低质量信息可以被排除。实验比较 Sequence-Only、两者同时输入、Context-Only。编码、搜索及语言模型权重均未为本方法更新。

**代码核对**（公开树 d74a0e27）。integrated_pipeline.py 将运行工具、GO 整理、生成提示和 LLM 作答写成分开的程序步骤。这个入口支持将 CoKE 的流程理解为预处理驱动，而非将每个工具交由回答模型自行调度。 [版本源码](https://github.com/OpenRaiser/CoKE/tree/d74a0e273ef3e8d902cfd5370ea43d8fca8eb54f)

## 4. Experiments

| 表 1（PDF 6，三任务汇总 LLM-Score） | 仅序列 | 序列与上下文 | 仅上下文 |
|---|---:|---:|---:|
| Intern-S1 | 43.33 | 84.03 | 86.15 |
| Evolla | 59.93 | 70.53 | 74.02 |
| NatureLM | 6.82 | 38.86 | 39.50 |

原表另有通用 LLM 和分任务结果。评审模型比较开放回答，不是 GO 术语 F1。附录表 3 的 GO-only 84.02、Pfam-only 74.90、ProTrek-only 66.44；三者无条件组合 81.56，按规则组合 84.99。GO 单项已提供大部分增益。表 2 的单条设置中本方法约 70s、0.0030 美元，批处理约 0.13s、0.0005 美元，说明定量对比需说明是否预处理和批处理。§5 另分析表征区分能力，按同源簇评估时亦需留意目标定义与功能不是一一对应。

## 5. Limitations & Critical Analysis

作者承认孤儿蛋白证据不足和细微变异不易反映的限制。近缘 GO 和目标标签共享语义并不奇怪，所以很大的上下文收益可能包含注释迁移。待核实是否有相同任务但不同评审模型的稳健结论。未运行公开工具链。

## 6. Research Insights & Potential Extensions

在同一冻结库和问题上，以 CoKE 作为“固定证据预算”基线，加一个只读证据的短模型和一个动态工具模型。按同源置信度和证据冲突分层，观察动态流程是否在容易题上只增加成本。

## 7. 综合评价与后续阅读重点

值得复现条件证据筛选和三种输入对照，先看表 1、附录 A–C 和表 3。它直接服务于 PFUA/ProtAgent 研究中的外部证据归因。

### 文献版本与原文

ICLR 2026 主会。[本地 PDF](<Lost in Tokenization： Context as the Key to Unlocking Biomolecular Understanding in Scientific LLMs.pdf>)（39 页） [论文来源](https://proceedings.iclr.cc/paper_files/paper/2026/hash/e19ab2dde2e60cf68d1ded18c38938f4-Abstract-Conference.html)。
