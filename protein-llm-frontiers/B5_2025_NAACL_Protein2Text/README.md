# Protein2Text: Resampling Mechanism to Translate Protein Sequences into Human-Interpretable Text

## 0. 论文基本信息与研究定位

Ala Jararweh 等的 Protein2Text 发表在 NAACL 2025 Industry Track。模型回答序列相关的自然语言问题。主要贡献是重采样投影和从 PubMed 资料构建开放题，命名与 B1 的 Prot2Text-V2 相近但属于独立工作。

| 项目 | 内容 |
|---|---|
| 模型或系统 | 蛋白编码器、语言模型与重采样接口 |
| 方法定位 | 蛋白问答与监督适配 |
| 数据与任务 | Protein2Text-QA、ProteinKG25 |

## 1. Background & Problem

任务从 $(序列,问题)$ 到自由回答，参考来自与蛋白关联的文献。数据库模板是低成本监督，但某个空模板也可能与参考共享大量词。比如“该蛋白位于……”，真正的判断只在位置槽位。

## 2. Core Idea & Contribution

重采样把长度可变的残基表示变成可控的查询向量，沿用 LLaVA 等模态接口思路。贡献是将这个接口用于蛋白问答并增加文献式训练、未见蛋白和模板评测的比较。实验发现空模板指标膨胀是单独的价值点。

## 3. Method

编码器先表征序列。重采样器用有限组查询从残基向量中聚合证据，再送入 LLM 与问题一起解码。先对齐蛋白与文字，再做问答监督；后者按参考回答进行生成训练。构建问答时先检索与蛋白相关的 PubMed 内容，再以 LLaMA3 根据文本形成 QA。问题和序列在推理时已定，不需要在线论文搜索。Appendix A 记录生成与清洗。

**代码核对**（公开树 421e888b）。evaluation 的 conversation.py 与 inference_model.py 可定位蛋白序列的输入处理、提示构造和批量生成；未重跑原训练。 [版本源码](https://github.com/alaaj27/Protein2Text/tree/421e888bbcb138646c61047e42abd08f064f8620)

## 4. Experiments

| 表 1，PDF 5（本域测试，选列） | BLEU-4 | ROUGE-L | BERTScore | BioMedBERT |
|---|---:|---:|---:|---:|
| GPT4o-mini | .0088 | .0589 | .670 | .880 |
| BioMedGPT | .035 | .144 | .750 | .905 |
| Mol-Instructions | .036 | .168 | .743 | .878 |
| ProtT3 | .000001 | .061 | .768 | .843 |
| Protein2Text | .083 | .288 | .891 | .943 |

表 2 在未见蛋白上本模型的 ROUGE-L .239，BioMedGPT .1429，但 BioMedGPT 的 BLEU-4 .0347 高于本模型的 .0248。表 3–4 按引言、讨论来源测试迁移。ProteinKG25 的表 13 显示空模板也可能拿到高重叠，Fig. 2a 改为三类定位准确率后，专用 LitGene 分类器仍最强。

## 5. Limitations & Critical Analysis

文献与模型共同决定数据覆盖。对自己模型设未见蛋白，其他基线的训练暴露较难审计。回答正确与写法接近需要独立评估。

## 6. Research Insights & Potential Extensions

研究设想是比较同一批功能事实生成的模板问题、文献式问题和专家重写问题，在等训练量下报告槽位、自然语言和来源支持率。

## 7. 综合评价与后续阅读重点

数据研究优先看 Appendix A，评测研究看表 2、表 13 和 Fig. 2a。可作为文献生成问答的静态基线。

### 文献版本与原文

NAACL 2025 Industry Track。[本地 PDF](<Protein2Text： Resampling Mechanism to Translate Protein Sequences into Human-Interpretable Text.pdf>)（20 页） [论文来源](https://aclanthology.org/2025.naacl-industry.68/)。
