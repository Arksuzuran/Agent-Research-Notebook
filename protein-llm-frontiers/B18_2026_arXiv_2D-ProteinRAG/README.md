# Unlocking Biological Workflows for Robust Protein-Text Question Answering: A Dual-Dimensional RAG Framework

## 0. 论文基本信息与研究定位

Li Ding 等，四川大学与新加坡国立大学。2026 年 5 月 17 日 arXiv v1。首页 ACM 会名、年份和 DOI 支持字段仍是模板占位，仓库按已核实的 arXiv 版本登记。B 类，研究怎样从固定同源检索结果中提炼可以用于蛋白问答的证据。[本地 PDF](<Unlocking Biological Workflows for Robust Protein-Text Question Answering： A Dual-Dimensional RAG Framework.pdf>) · [arXiv v1](https://arxiv.org/abs/2605.17261v1)

## 1. 背景与问题

给定一个蛋白序列和“它有什么分子功能”之类的问题，BLAST 可以找到相似序列，但每条命中记录可能同时包含名称、结构域、定位和功能说明。这些字段有的与问题无关，多个近邻之间又可能出现重述或不一致的注释。如果全部塞进提示，语言模型要同时判断哪些字段切题、哪些说法能够迁移到当前序列。

## 2. 核心思路与贡献

- **将证据筛选拆成两个维度。** 横向看一条记录内部有哪些字段与问题相关，纵向看不同近邻的相关注释是否重复、互相支持或存在分歧。
- **把真实数据库检索和固定流水线接起来。** BLAST、分类过滤、聚类和文本生成已有成熟做法。论文的贡献是将它们组织成两阶段证据筛选，并在同一个生成器下设置直接输入检索结果的对照。
- **单独测远同源情形。** 除两个问答数据集外，作者进一步限制外部检索库中的近邻，用来观察证据减少时的性能变化。

## 3. 方法

输入为氨基酸序列和文字问题，输出为功能描述、催化活性、结构域等文字答案。先用 BLAST 查近邻；横向筛选用轻量判别模块，根据问题意图保留有用注释字段；纵向处理中将不同命中的相近语义聚在一起，减少重复与冲突描述对最终输入的干扰。生成器读取整理后的上下文。这是有固定步骤的 RAG。训练主要针对意图与字段的匹配，实验更换底座来考察同一套取证流程。

## 4. 实验

Table 1 使用 Mol-Instructions，Table 2 使用 Prot-Inst-OOD。对照包含微调、few-shot、直接 BLAST 提示和 RAPM，指标包含 Entity-BLEU-2/4、普通 BLEU-4 与 ROUGE-L。Entity-BLEU 先抽取生物实体再比较，可降低模板句对得分的影响。

| 对照场景 | 直接 BLAST 的 Entity-BLEU-4 | 2D-ProteinRAG 的 Entity-BLEU-4 |
| --- | ---: | ---: |
| Mol-Instructions · 蛋白功能 · Llama-3.1-8B | 8.7 | 35.4 |
| Prot-Inst-OOD · 催化活性 · Llama-3.1-8B | 12.1 | 66.5 |

Fig. 2 进一步改变可查证据的同源上限。40% 上限下，催化活性子任务的图示分数降到约 3.48，直接 BLAST 约 0.02。严格过滤后仍有相对优势，但绝对表现远低于主表，这对理解方法的外推边界很重要。

## 5. 局限与关键分析

Prot-Inst-OOD 本身限制训练和测试的重叠，外部 BLAST 数据库能提供哪些记录则要另外核查。与训练集索引 RAG 横比时，应区分扩大数据库覆盖与提高证据筛选质量。匹配生成器的直接 BLAST 对照更能回答筛选有没有用。近邻在功能上有真实差异时，聚类后的主流说法也可能遮蔽值得保留的少数证据。

## 6. 对后续阅读的启发

和 [RAPM](../B13_2025_EMNLP_RAPM/README.md) 对照数据库口径，再与 [ProtQueSt](../B14_2026_ICML-Workshop_ProtQueSt/README.md) 对照问题进入系统的位置。ProtQueSt 在检索阶段就改变相似性排序，这篇更适合研究取回之后怎样整理证据。两者可以成为工具型 agent 的静态基线。

## 7. 综合评价

建议重点对照 Table 2 和 Fig. 2。先理解取证的收益，再看近邻减少时保留了多少能力。
