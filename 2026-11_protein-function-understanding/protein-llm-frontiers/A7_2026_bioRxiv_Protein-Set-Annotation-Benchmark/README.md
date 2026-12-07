# Benchmarking Agentic Large Language Models for Complex Protein-Set Functional Annotation

## 0. 论文基本信息与研究定位

Xiaoyu Zhang（California State University San Marcos）的 2026 bioRxiv 预印本评估多套 agent 在相同蛋白集上的证据整合。输入是同源组序列与预计算分析，输出是功能说明与钙化关联等级。

| 项目 | 内容 |
|---|---|
| 模型或系统 | Claude Opus 4.7、GPT-5.4 |
| 方法定位 | Agentic Evaluation |
| 数据与任务 | 73 个同源蛋白组 |

## 1. Background & Problem

同源组（orthogroup）是由共同祖先基因关联起来的一组序列。批量注释既要完整处理所有组，也要保证每个功能判断有证据。同一份拓扑或定位预测有时只能解释蛋白在哪里，无法独自说明是否参与某个生物过程。

## 2. Core Idea & Contribution

文章提出受控审计思路：保留相同输入资料，重复运行，统一各系统自由文本输出，分别测覆盖、校准、证据错误和一致性。贡献位于评测协议与分析，而非训练模型。

## 3. Method

输入包括 73 个组、1,705 条序列、73 份 BLAST、73 份域报告、7 批跨膜拓扑和 2 批 SignalP。三套系统收到同一提示及资料，各执行三次。程序或人工先把输出对齐到统一分级，研究者再看细节主张对应哪个输入。没有为任务后训练模型。示例：同一结构域与分泌预测证据在某轮被解释为高关联，在另一次仅被视作线索，审计时应追问两套理由各依赖哪份证据。

## 4. Experiments

| 表 2，PDF 6 | 平均同配置精确一致 | 三个运行对的范围 |
|---|---:|---|
| Claude App Opus 4.7 | 0.562 | 0.397–0.685 |
| Claude Code Opus 4.7 + skills | 0.516 | 0.342–0.740 |
| Codex App GPT-5.4 + skills | 0.539 | 0.411–0.630 |

全九次都完成 73 组覆盖，等级却大幅波动。表 1 同一 Claude App 的高等级数从 11 到 1，平均评分 1.71 到 0.68，体现系统阈值漂移。计分按两轮归一等级完全相同的组占比，无法体现错开一档还是三档。表 3 给出审核后高关联 3 组、中关联 9 组，属于证据整合后的人工分类。

## 5. Limitations & Critical Analysis

作者指出配置同时改变模型、界面和技能，无法从商用系统横向比较中单独归因。特定钙化案例也不足以代表所有蛋白任务，最终人工表不等同于独立实验验证。未核实官方评测程序实现。

## 6. Research Insights & Potential Extensions

研究设想是等模型、等材料更换 harness，并构造同一证据被遮蔽或加入冲突的成对任务，报告有序等级一致性与证据支持率。覆盖和生物解释应独立评分。

## 7. 综合评价与后续阅读重点

适合作批量注释审计方法参考，重点是表 1–3 与 §3.1。对后续工具型评测来说，重复运行比单次成功率更容易暴露科学判断波动。

### 文献版本与原文

bioRxiv 2026 预印本。[本地 PDF](<Benchmarking Agentic Large Language Models for Complex Protein-Set Functional Annotation.pdf>)（16 页） [论文来源](https://www.biorxiv.org/content/10.64898/2026.04.18.719404v1)。
