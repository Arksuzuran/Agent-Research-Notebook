# STELLA: A Multimodal LLM for Protein Functional Annotation via Unified Sequence-Structure Encoding

## 0. 论文基本信息与研究定位

Hongwang Xiao、Wenjun Lin 等（北京智源人工智能研究院等）的 STELLA 见 Findings of ACL 2026。用 ESM3 联合编码序列和结构，再由 Llama 生成蛋白功能描述或预测催化反应。

| 项目 | 内容 |
|---|---|
| 模型或系统 | ESM3、Llama-3.1-8B-Instruct |
| 方法定位 | 序列结构联合对齐及功能 SFT |
| 数据与任务 | OPI-Struc、Swiss-Prot 时间留出、酶任务 |

## 1. Background & Problem

功能描述是自由生成，酶预测按精确标签匹配。组织蛋白结构可以提供局部折叠与邻域信息。只有序列或将两路独立向量拼接时，字母位置与局部几何关系更难在后面恢复。示意：一段保守序列的位置接近另一段结构，可共同影响功能。

## 2. Core Idea & Contribution

贡献包括统一序列—结构输入接口、OPI-Struc 指令资源和结构降质/时间泛化实验。ESM3 和语言模型是引入的组件，联合表示如何进入语言任务是本文的设计点。

## 3. Method

序列、结构 → ESM3 的对应位置联合表征 → 模态投影 → Llama-3.1-8B-Instruct。结构用离散表示，让每个残基可关联几何。两阶段监督先对齐模态，再适配功能说明、酶预测等任务。按目标 token 做生成目标，酶任务通过输出适配标签。推理一次接收蛋白材料和任务提示；不调用动态工具，训练轮数和配置见 Appendix E。

## 4. Experiments

| 表 1（PDF 6，ROUGE-L） | 完整 | 缺失结构 | 相对降幅 |
|---|---:|---:|---:|
| Prot2Text Large | .5140 | .4438 | 13.7% |
| STELLA 3+3 | .5041 | .4805 | 4.7% |

完整结构条件下，3+3 低于 Prot2Text Large .0099；缺失结构时反超 .0367。Fig. 3 的 STELLA 3+6 ROUGE-L .5257、BLEU-4 .4300、BERTScore .8564，属于较长微调。表 2 的酶预测中 3+3 为 88.06%、3+6 为 88.85%、CDConv 与 Sable 均 88.50%。表 3 的 3+3 固定训练比较多编码器和 LLM，ROUGE/BERTScore 的排序不同。Fig. 4 的 Swiss-Prot 时间切分弱于常规留出。表 5 结构同源密度最低、最高两档 ROUGE-L .4323、.6691。

## 5. Limitations & Critical Analysis

结构被离散化，细微差异可能无法保留。去掉端部模拟缺失与真实实验结构的噪声有不同分布。不同训练时长、蛋白骨干和资料都应单独控制。官方代码版本未独立核对。

## 6. Research Insights & Potential Extensions

固定同样的序列和解码器，构造完整结构、带自然缺口的结构、错配结构和无结构四个评测输入，以剥离结构可用性与表示质量。

## 7. 综合评价与后续阅读重点

适合作为联合蛋白编码的对照，而非工具工作流。优先看 Fig. 3–4、表 1–5 以及附录 N/O 的完整结果。

### 文献版本与原文

Findings of ACL 2026。[本地 PDF](<STELLA： A Multimodal LLM for Protein Functional Annotation via Unified Sequence-Structure Encoding.pdf>)（20 页） [论文来源](https://aclanthology.org/2026.findings-acl.1254/)。
