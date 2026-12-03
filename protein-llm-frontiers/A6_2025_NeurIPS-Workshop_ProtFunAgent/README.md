# ProtFunAgent: Agentic LLM Cascades for Low-Resource Protein Function Gap-Filling via Homology RAG and Ontology-Constrained Decoding

## 0. 论文基本信息与研究定位

Sajib Acharjee Dip、John S. Choy、Liqing Zhang 的 ProtFunAgent 获 NeurIPS 2025 Efficient Reasoning Workshop 录用。它给注释稀缺的蛋白生成说明与 GO 标签，并让复核器决定接受或重试。方法和实验依据同题 OpenReview 公开稿与补充材料整理。

| 项目 | 内容 |
|---|---|
| 模型或系统 | 生成与评审 LLM |
| 方法定位 | 同源 RAG、复核与重试 |
| 数据与任务 | Swiss-Prot 派生样本 |

## 1. Background & Problem

标签稀缺蛋白的 Swiss-Prot 记录可能只有简短描述，目标是补全较具体的文字和 GO 集合。示意：只有“未充分表征的膜蛋白”，同源资料可能提示运输，但参考答案所需的底物功能仍缺信息。筛选出的可评估样本与真正未表征条目的可验证性不同。

## 2. Core Idea & Contribution

文章将同源 RAG、GO 规则、生成与复核组织成一套 cascade。各组件多为已有技术，贡献在于将草稿、重试和本体归一化与蛋白注释的可评估对照联系起来。

## 3. Method

### 资料流与决策

Swiss-Prot 的字段包含序列、功能描述、GO ID 和物种。按注释稀缺程度筛选后，工具池以同源结果提供相近蛋白的描述。LLM 草拟解释，另一评审角色检查证据支持和输出质量。低于规则阈值时可重试或走备选，终止条件由流程控制。GO 环节用官方名、同义表达与父子关系，归并多个候选来源并补齐层级。举例，草稿若从家族相似直接跳到特定机制，复核后可缩回有支持的较广泛术语。

这里的检索是程序准备证据，LLM 决定草稿内容及复核判断。没有可核实的策略梯度训练或随交互更新权重。

## 4. Experiments

UniProt 派生实验比较直接生成、加入检索、以及结合 GO 层级的完整流程。Flat Macro F1 对标签先分别计算 F1 再平均；Hierarchical Micro F1 按本体展开后汇总，能为部分层级重叠计分。稿件结果段列出完整版本 Flat Macro F1 0.48、Hierarchical Micro F1 0.19，强调相对于较弱对照的提升。两项评分口径不同，不能横向判断“哪个指标掉分”。正式 Workshop 同版表格尚未下载核对，因此不复录其余数值。

## 5. Limitations & Critical Analysis

高质量同源证据可能难以覆盖最稀缺的序列。判断角色也可能与草稿模型共享错误；层级扩展本身会影响评价分。实验结论宜按同源度及候选 GO 词表单列。已查阅在线公开稿，Workshop 原件及可确认的代码快照仍缺。

## 6. Research Insights & Potential Extensions

固定同源资料和候选术语，比较单轮、重复采样和有证据审核的重试。保留人工证据标签，并报告接受、拒绝、重试各自的准确率和调用成本。

## 7. 综合评价与后续阅读重点

最适合做“有反馈的推理期流程”对照。开放功能补全和 GO 表现需要分开，附录 A 可定位数据筛选。

### 文献版本与原文

NeurIPS 2025 Efficient Reasoning Workshop。本地 PDF 待补。 [论文来源](https://openreview.net/forum?id=nbhVIT9lbl)。

工作坊录用由第一作者公开确认。笔记同时参考载有相同题目和方法的公开稿及附录。 [作者说明](https://www.linkedin.com/posts/sajib006_neurips2025-efficientreasoning-bioinformatics-activity-7384630243526959104-v-ta) · [附录](https://openreview.net/attachment?id=KjyQhJUobQ&name=supplementary_material)
