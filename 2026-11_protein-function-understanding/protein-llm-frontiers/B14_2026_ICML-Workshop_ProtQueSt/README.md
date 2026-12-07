# ProtQueSt: Query-Conditioned Retrieval-Augmented Generation for Protein Function Annotation

## 0. 论文基本信息与研究定位

Linrui Ma、Yiwei Liang、Yishu Yu、Chuhan Joyce Qi。ICML 2026 的 Multi-modal Foundation Models and Large Language Models for Life Sciences 工作坊录用。本地收录 23 页的工作坊版本。属于主线非 Agentic，用户问题直接影响检索表示，系统按固定流程取证并回答。[本地 PDF](<ProtQueSt： Query-Conditioned Retrieval-Augmented Generation for Protein Function Annotation.pdf>) · [工作坊录用名单](https://icml2026fm4ls.github.io/pages/accepted-paper.html) · [OpenReview 原文](https://openreview.net/pdf?id=YKMnLFmkiv)

## 1. 背景与问题

同一个蛋白可以问催化什么、有什么结构域、整体功能是什么。一个只根据序列相似性检索的模型，无论用户问什么，都倾向找到同一批候选。序列相近的蛋白可能共享结构域，但未必都能为当前问题提供同样好的功能说明。ProtQueSt 把用户问题提前到检索阶段，让它改变模型比较哪些蛋白特征。

## 2. 核心思路与贡献

- **结构与问题条件两路检索。** 一路用序列及结构相关表示保留全局近邻，另一路专门学检索与问题相关的证据。两路候选再交给生成器。
- **训练时让检索器见到有区分度的反例。** 将问题条件化与按问题组织的负样本结合，让匹配模型看到题目相近但答案证据不匹配的例子。论文本身的创新集中在这一检索设置，FiLM、对比学习和检索增强生成都是既有方法。

## 3. 方法

输入为目标氨基酸序列和文字问题，输出为针对提问的功能注释。结构感知支路融合 ESM-2 与 ProstT5 表示，提供不依赖具体问法的近邻。另一支路用问题向量控制 FiLM 对蛋白特征逐维缩放和平移。例如，问结构域和问催化活性时，同一序列的检索向量会随问题变化。作者比较只调蛋白侧的 ProtFiLM 与两侧都调的 BiFiLM，并用 SigLIP 式对比目标训练匹配。基础编码器冻结。两路候选合并后进入 LLM 提示，最后生成文本。训练重点是检索器，推理阶段没有逐轮选择工具的策略。

## 4. 实验

主评测沿用 RAPM 的 Prot-Inst-OOD，包括催化活性、结构域或基序、一般功能和蛋白功能等任务。对照含 RAPM、结构感知检索以及不同检索训练配置。论文 Table 1 报告主配置 Entity-BLEU **48.79**，在该文评测口径下相对 RAPM 提升约 **37%**，并报告 LLM 评审分数的改善。这个数是论文内的汇总结果。[RAPM](../B13_2025_EMNLP_RAPM/README.md) 原文的 46.6 是其中一个分项。

消融比较了仅加入 FiLM 或仅改变负样本的设置。论文报告两者单独使用未超过结构支路基线，配合时收益更明显。附录还比较候选合并方式，并分别报告全量测试和 LLM 评委的抽样设置。读数时要确认任务、生成器以及评委用的是哪一批样本。

## 5. 局限与关键分析

检索可用信息取决于候选库及冻结编码器表示。问题能改变候选排序，但缺失的功能证据不会因此出现。Entity-BLEU 侧重术语，LLM 评审也只有代理效度。现有实验主要验证特定任务集合上的查询条件化，对全新问法、数据库改变或证据冲突的适用性仍需验证。

## 6. 对后续阅读的启发

先读 RAPM，理解固定检索加生成能得到多少收益，再看 ProtQueSt 增加问题条件后的增量。研究多轮 agent 时，可把“固定检索”“问题条件检索”“根据前一步证据调整下一步”做成三组，在相同生成器和检索预算下比较。前两篇正好提供前两种思路。

## 7. 综合评价

建议略读 Fig. 1、主结果表和消融。它适合评估自然语言问题有没有改变证据获取。继续读 [2D-ProteinRAG](../B18_2026_arXiv_2D-ProteinRAG/README.md) 可以看如何筛选已取回的证据，再读 [QProtFuse](../B19_2026_arXiv_QProtFuse/README.md) 可以比较问题如何调节同一个编码器不同层的权重。
