# ProteinLMDataset-Reason: A Large-Scale Dataset and Benchmark for Protein Reasoning in Large Language Models

## 0. 论文基本信息与研究定位

Chong Wang、Shaolei Geng 等的 ProteinLMDataset-Reason 发表于 Scientific Data 2026。本地为 Article in Press。文章把 Swiss-Prot 人工注释加工为带证据模板、合成解释和明确终答的监督数据，并比较同模型用结构化与原始材料训练的区别。

| 项目 | 内容 |
|---|---|
| 模型或系统 | QwQ-32B |
| 方法定位 | 数据合成及 LoRA SFT |
| 数据与任务 | ProteinLMDataset-Reason、ProteinLMBench-Reason |

## 1. Background & Problem

对给定序列提问，例如“它在哪个细胞区室发挥作用？”，目标是输出参考注释支持的解释与回答。数据库的字段有权威材料，但没有问答序列或中间解释。直接把数据库条目作为训练文本，模型未必学到如何针对问题选证据。

## 2. Core Idea & Contribution

本文创新主要是数据：构建 Basic Protein Template、筛选带解释的问答、固定训练与评测格式。LoRA、评审模型和自动文本评分为已有工具。模板可同时充当合成生成的事实边界及后续评价的来源。

## 3. Method

### 从静态记录到可评分实例（Tables 1–3）

Swiss-Prot 2024_06 的 572,619 条记录 → 提取序列、定位、功能等 → 按字段构造分级问题 → 生成约 193 万候选 → DeepSeek-R1 写解释 → Doubao 与规则过滤 → 留 14,044 条 → 留出 700。训练输出分别包含模板、合成解释及终答。QwQ-32B 进行 LoRA 的生成式 SFT，目标文本逐 token 学习。可选结构图未进入主实验；推理给相同问题与序列，模板另用作来源一致性评分。按蛋白及聚类组切分，训练和测试的序列及 accession 交集为 0；这和查无近缘不是一回事。

**代码核对** [3a3dcbf](https://github.com/DeepBxM/ProteinLMDataset-Reason/tree/3a3dcbf1d327caa64a7f064e5eb791423febb2c2) 公开树有格式化、训练和评估目录，已核对 evaluation/bertscore_eval.py 的指标入口。文章产物是静态 SFT 数据，没有可执行动作和环境奖励。

## 4. Experiments

| 表 4，PDF 16 | 有效答案/AlignScore 分母 | R1 F1 | RL F1 | BERT F1 | AlignScore | SummaC |
|---|---|---:|---:|---:|---:|---:|
| QwQ 原版 | 625/579 | .0913 | .0630 | .5062 | .1597 | .2238 |
| DeepSeek-R1-Distill | 689/577 | .1070 | .0728 | .5018 | .1500 | .2214 |
| QwQ + Swiss-Prot 原始文本 | 577/573 | .1560 | .0974 | .5337 | .1611 | .2263 |
| QwQ + 模板 | 677/609 | .2007 | .1397 | .5590 | .1680 | .2341 |

略去分离的 precision/recall 和置信区间。模板相对原始文本 R1 F1 提升 .0447；配对校正后 $p=8.29\times10^{-8}$，Precision 变化不显著。AlignScore 和 SummaC 衡量和模板资料相容性，变化小于参考重叠，分母也不同。表 5 的 PubMedQA 支持有限，原版对模板版 balanced accuracy 差 .008，未显示稳定的一般迁移。

## 5. Limitations & Critical Analysis

大量候选被筛掉，保留部分受人工阈值和单一评审器影响；专家只抽验部分解释。输出解析分母不同会改变比较，对空答也需要统一报告。该实验支持模板化 SFT 有助于答案覆盖，事实一致性提升幅度较小。

## 6. Research Insights & Potential Extensions

可从相同源资料组出三类训练记录：答案、答案加解释、答案加标注过的证据句。训练 token 预算一致，先用静态评测做来源核验，再决定是否有必要开放证据查询。设置未知问题，避免鼓励模型为任何问题都编出解释。

## 7. 综合评价与后续阅读重点

值得和 ProtSynGen 直接比较，重点是表 1–4、数据切分与有效分母处理。可先复用数据审计口径，再做静态到交互的转换。

### 文献版本与原文

Scientific Data 2026。[本地 PDF](<ProteinLMDataset-Reason： A Large-Scale Dataset and Benchmark for Protein Reasoning in Large Language Models.pdf>)（28 页） [论文来源](https://www.nature.com/articles/s41597-026-08175-2)。

本地 PDF 为出版方 Article in Press 稿。 [数据与实验代码](https://github.com/DeepBxM/ProteinLMDataset-Reason)
