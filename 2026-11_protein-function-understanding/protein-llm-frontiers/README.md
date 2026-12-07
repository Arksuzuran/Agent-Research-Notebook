# 蛋白质功能理解与 LLM 前沿

这里收录用语言模型理解、描述和注释蛋白功能的研究，以及相关的工具交互、数据和评测。每篇笔记都能独立阅读。精读和略读表示优先级，读完笔记后可按需要查看原文。

## 推荐阅读顺序

- **从直接回答到训练工具决策** · [B1 Prot2Text-V2](B1_2025_NeurIPS_Prot2Text-V2/README.md) → [B2 CoKE](B2_2026_ICLR_CoKE/README.md) → [A1 PFUA](A1_2026_ACL_PFUA/README.md) → [A2 GO-Agent](A2_2026_PSB_GO-Agent/README.md) → [A3 GOAgent-Tool-Orchestrating](A3_2026_OpenReview_GOAgent-Tool-Orchestrating/README.md) → [A4 ProtAgent](A4_2026_arXiv_ProtAgent/README.md)。看证据从哪里来、谁决定下一步，以及哪些工作训练了这个决策。
- **从资料到交互任务** · [B3 BioReason-Pro](B3_2026_bioRxiv_BioReason-Pro/README.md) → [B4 ProteinLMDataset-Reason](B4_2026_Scientific-Data_ProteinLMDataset-Reason/README.md) → [B5 Protein2Text](B5_2025_NAACL_Protein2Text/README.md) → [A5 ProtRLSearch](A5_2026_arXiv_ProtRLSearch/README.md) → [C2 GenEnv](C2_2026_NeurIPS_GenEnv/README.md)。分辨静态问答、带过程的训练样本和可交互的环境。
- **从正确答案到可信证据** · [B11 PROBE](B11_2026_BMC-Bioinformatics_PROBE/README.md) → [B12 BioMiRAGE](B12_2026_arXiv_BioMiRAGE/README.md) → [A7 Protein-Set-Annotation-Benchmark](A7_2026_bioRxiv_Protein-Set-Annotation-Benchmark/README.md) → [C3 BioAgent-Bench](C3_2026_ICML_BioAgent-Bench/README.md)。分别看标签命中、模态使用、证据可靠性和可检查的产物。

如果刚接触蛋白语言模型，可以先读 [传统蛋白语言模型](../protein-llm/README.md)。通用环境构建、评测和策略训练见 [LLM 热点](../llm-frontiers/README.md)。

## A · 主线 Agentic

| 编号与论文 | 收录理由 | 年份与发表状态 | 建议 | 一句话概括 |
| --- | --- | --- | --- | --- |
| [A1 PFUA](A1_2026_ACL_PFUA/README.md) | 工具调用与功能问答 | ACL 2026 主会 | 精读 | 让模型交替获取生信工具证据和分析，检验自适应工具调用对蛋白问答的价值。 |
| [A2 GO-Agent](A2_2026_PSB_GO-Agent/README.md) | 多源证据与 GO 注释 | PSB 2026 论文集 | 略读 | 用同源、元数据与本体证据修订已有 GO 分数，并写出理由。 |
| [A3 GOAgent-Tool-Orchestrating](A3_2026_OpenReview_GOAgent-Tool-Orchestrating/README.md) | 多轮工具调用与 Agent RL | 2026 · ICML GenBio Workshop（录用，非存档） | 精读 | 用多轮工具交互和 GRPO 训练 GO 注释策略，兼顾整条蛋白和结构域。 |
| [A4 ProtAgent](A4_2026_arXiv_ProtAgent/README.md) | 工具策略与逐步回报 | arXiv 2026 预印本 | 精读 | 比较整轮与逐步骤分配回报，研究小模型如何学会蛋白工具决策。 |
| [A5 ProtRLSearch](A5_2026_arXiv_ProtRLSearch/README.md) | 序列条件下的多轮检索与 RL | arXiv 2026 预印本 | 略读 | 将蛋白序列接入多轮搜索，用过程奖励训练检索与回答。 |
| [A6 ProtFunAgent](A6_2025_NeurIPS-Workshop_ProtFunAgent/README.md) | 同源证据与复核重试 | NeurIPS 2025 Efficient Reasoning Workshop · 本地 PDF 待补 | 略读 | 用同源检索、本体约束和生成后复核补全稀缺蛋白注释。 |
| [A7 Protein-Set-Annotation-Benchmark](A7_2026_bioRxiv_Protein-Set-Annotation-Benchmark/README.md) | Agent 评测与证据审计 | bioRxiv 2026 预印本 | 略读 | 固定证据、重复运行，区分批量注释的覆盖率和生物判断一致性。 |

## B · 主线非 Agentic

| 编号与论文 | 收录理由 | 年份与发表状态 | 建议 | 一句话概括 |
| --- | --- | --- | --- | --- |
| [B1 Prot2Text-V2](B1_2025_NeurIPS_Prot2Text-V2/README.md) | 序列到功能描述 | NeurIPS 2025 主会 | 略读 | 先对齐序列和功能文字，再用 LLM 生成自由文本说明。 |
| [B2 CoKE](B2_2026_ICLR_CoKE/README.md) | 固定工具证据对照 | ICLR 2026 主会 | 精读 | 把固定生信流程的输出整理成上下文，衡量外部证据对蛋白问答的作用。 |
| [B3 BioReason-Pro](B3_2026_bioRxiv_BioReason-Pro/README.md) | 多模态功能推理与输出级 RL | bioRxiv 2026 预印本（v2） | 精读 | 结合蛋白嵌入、GO 候选和背景生成注释与解释，比较监督训练和输出级 RL。 |
| [B4 ProteinLMDataset-Reason](B4_2026_Scientific-Data_ProteinLMDataset-Reason/README.md) | 静态问答与解释合成 | Scientific Data 2026 | 精读 | 将 Swiss-Prot 注释加工成带来源与解释的训练问答和独立评测集。 |
| [B5 Protein2Text](B5_2025_NAACL_Protein2Text/README.md) | 文献来源的开放问答 | NAACL 2025 Industry Track | 略读 | 用重采样器连接序列表征与 LLM，并用文献生成开放式问答。 |
| [B6 Protein-as-a-Second-Language](B6_2025_arXiv_Protein-as-a-Second-Language/README.md) | 冻结 LLM 的上下文学习 | arXiv 2025 预印本 | 略读 | 给冻结模型挑选序列—问题—答案示例，研究上下文学习的蛋白问答表现。 |
| [B7 ProtNote](B7_2025_Bioinformatics_ProtNote/README.md) | 零样本功能标签 | Bioinformatics 2025 | 略读 | 学习序列和功能描述的匹配分，支持测试新 GO 术语。 |
| [B8 STELLA](B8_2026_ACL-Findings_STELLA/README.md) | 序列与结构联合建模 | Findings of ACL 2026 | 略读 | 用统一编码器联合读取序列与结构，生成蛋白功能描述和酶反应预测。 |
| [B9 ProTrek](B9_2026_Nature-Biotechnology_ProTrek/README.md) | 序列、结构和文本跨模态检索 | Nature Biotechnology 2026 卷期，2025 在线 | 略读 | 把序列、结构和功能文字统一到可检索的共享向量空间。 |
| [B10 Evolla](B10_2025_bioRxiv_Evolla/README.md) | 大规模蛋白—语言对齐与问答 | bioRxiv 2025 初稿，2026 更新（v4） | 略读 | 大规模对齐蛋白与文字，让语言模型根据序列和结构回答蛋白问题。 |
| [B11 PROBE](B11_2026_BMC-Bioinformatics_PROBE/README.md) | 功能描述到 GO 的静态评测 | BMC Bioinformatics 2026，已录用早期公开稿 | 略读 | 用实验支持的标签检查一般 LLM 如何把功能文字映射到标准 GO。 |
| [B12 BioMiRAGE](B12_2026_arXiv_BioMiRAGE/README.md) | 扰动输入检验模态依赖 | arXiv 2026 预印本 | 略读 | 通过移除、扰动和冲突输入测量模型是否实际依赖生物模态。 |
| [B13 RAPM](B13_2025_EMNLP_RAPM/README.md) | 检索基线、同源泄漏与实体评测 | EMNLP 2025 主会 | 精读 | 重划蛋白问答数据，用实体指标比较固定检索增强与微调模型。 |
| [B14 ProtQueSt](B14_2026_ICML-Workshop_ProtQueSt/README.md) | 问题条件检索与功能注释 | ICML 2026 FM4LS Workshop | 略读 | 结合结构感知和问题条件检索，针对不同功能问题选择证据。 |
| [B15 AMix-2](B15_2026_arXiv_AMix-2/README.md) | 原生蛋白—文本建模与 ProteinArena | arXiv 2026 预印本 | 精读评测 | 在统一词表中比较自回归和块式扩散，并评估低同源蛋白理解。 |
| [B16 BioMatrix](B16_2026_arXiv_BioMatrix/README.md) | 多对象、多模态统一建模 | arXiv 2026 预印本 | 略读 | 用同一个自回归模型处理蛋白、小分子的序列、结构和文本。 |
| [B17 Trion-1](B17_2026_arXiv_Trion-1/README.md) | 序列、骨架与语言的扩散式建模 | arXiv 2026 预印本 | 精读理解实验 | 将序列、结构和文本纳入同一模型，分别评估序列与结构理解。 |
| [B18 2D-ProteinRAG](B18_2026_arXiv_2D-ProteinRAG/README.md) | 同源检索后的双维证据筛选 | arXiv 2026 预印本 | 精读证据与评测 | 同时筛掉不切题的注释字段和不同同源条目中的重复信息。 |
| [B19 QProtFuse](B19_2026_arXiv_QProtFuse/README.md) | 问题引导的蛋白表征融合与重排 | arXiv 2026 预印本 | 精读检索实验 | 根据问题加权 ESM2 的不同层，联合学习蛋白和注释检索。 |

## C · 邻域方法

| 编号与论文 | 收录理由 | 年份与发表状态 | 建议 | 一句话概括 |
| --- | --- | --- | --- | --- |
| [C1 Speak-to-a-Protein](C1_2026_JCIM_Speak-to-a-Protein/README.md) | 蛋白分析 harness | Journal of Chemical Information and Modeling 2026 | 略读 | 把可执行分析、文献和三维视图接进同一对话工作流。 |
| [C2 GenEnv](C2_2026_NeurIPS_GenEnv/README.md) | 动态环境合成与课程 | NeurIPS 2026；arXiv 2025 初稿 | 精读 | 让环境生成器根据 agent 的当前表现动态调整出题难度。 |
| [C3 BioAgent-Bench](C3_2026_ICML_BioAgent-Bench/README.md) | 生信 agent 的产物与稳健性评测 | ICML 2026 主会 | 略读 | 用参考产物与受控扰动衡量生信 agent 的完成度和稳健性。 |
| [C4 BixBench](C4_2025_arXiv_BixBench/README.md) | 真实生信分析案例 | arXiv 2025 预印本 | 略读 | 用真实生物数据案例测试多步分析和开放式回答。 |
| [C5 ProtoCycle](C5_2026_ACL-Findings_ProtoCycle/README.md) | 邻域：反思与工具规划 | Findings of ACL 2026 | 精读 | 在文本引导设计中检验多轮反馈和反思的作用。 |
| [C6 ORI](C6_2026_Nature-Communications_ORI/README.md) | 邻域：实验反馈与评测 | Nature Communications 2026 | 精读 | 把功能本体与实验反馈接入迭代研究，比较计算与实测结果。 |
| [C7 AutoProteinEngine](C7_2025_COLING_AutoProteinEngine/README.md) | 邻域：自然语言驱动 AutoML | COLING 2025 Industry Track | 略读 | 用自然语言安排蛋白预测建模、数据处理和自动调参。 |
| [C8 StoiAgent](C8_2026_bioRxiv_StoiAgent/README.md) | 多源证据与复合物亚基计数 | bioRxiv 2026 预印本 · 本地 PDF 待补 | 优先读 | 综合序列、结构与文献证据，对亚基拷贝数组合排序。 |
| [C9 AgentFold](C9_2026_EMNLP_AgentFold/README.md) | 闭环模型研发与预算对照 | EMNLP 2026 主会 | 精读实验 | 搜索可运行的折叠模型变体，在相同评估次数下比较闭环与独立提案。 |
| [C10 BioDesignBench](C10_2026_bioRxiv_BioDesignBench/README.md) | 工具轨迹、评估深度与终止行为 | bioRxiv 2026 预印本 · 本地 PDF 待补 | 略读评测 | 从工具轨迹分析 agent 在什么环节停止探索或遗漏检查。 |
| [C11 MSA Auto-Research Agent](C11_2026_arXiv_MSA-Auto-Research-Agent/README.md) | 测试时搜索与代理反馈 | arXiv 2026 预印本 | 略读 | 冻结结构预测器，研究 agent 怎样依据反馈比较输入方案。 |
| [C12 AgentPLM](C12_2026_ICML-Workshop_AgentPLM/README.md) | 序列生成中的反馈与轨迹级优化 | ICML 2026 GenBio Workshop | 略读 | 研究如何在蛋白序列生成过程中接入计算反馈，并检验各组件的作用。 |

## 维护约定

一篇论文对应一个目录，目录格式为 `编号_年份_发表来源_标题`。对外常用简称用于目录识别，完整标题及引用版本写在笔记里。后续新增论文在所属类续号；阅读顺序改动在上面的路线维护。已收预印本如确认正式发表，同步更新发表信息、目录名及引用路径。PDF 文件使用对应版本的论文标题，Windows 不支持的标点采用全角形式。

记录数据时，沿着原始来源、加工方式、训练或评测用途及评分一路追下去。Swiss-Prot 和文献可提供静态问答的参考资料，也可以供 agent 查询；交互环境另外要规定模型可做的动作、工具返回内容和可核验的结果。每篇笔记会注明论文本身覆盖了哪一段。
