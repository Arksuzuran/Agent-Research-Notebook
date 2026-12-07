# Protein Agent

1.RL 动态数据合成还有没有可能，做Agentic RL for Protein，对于这个细分类下的paper，考察一下实现方式，特别是缺点，本质上是不是在学调用工具的固定顺序，原因又是什么。而我们用一套固定的范式，就能能打败这个范式，或者使用可解释性的方式，优化AgenticRL

2.对比ProtAgent和ProtRLSearch，还有没有没关注到的点，比如蛋白质模态的引入

3.SKILL和Protein，RSI + Protein Agent

4.专门用于Protein Agent的真正动态Environment，主要是数据合成。

**General RL coding gaming working的environment合成数据搭建**，

领域完成度上来说，coding > working & **gaming** > scientific，

离基模最近的。







# 从蛋白质表征到自主取证 · Protein-LLM 论文地图

**整理日期 2026-12-03。** 主问题是给定一条蛋白质序列，预测或解释它的功能，输出可以是自由文本、GO、EC 或定位等结构化标签。三张榜分别回答三个问题，分别是模型怎样得到功能信息、哪些团队持续推进了这件事，以及训练和评测的答案从哪里来。

这条脉络起初是 **序列预训练 → 下游预测**，随后分出两条至今并行的路线。多模态路线把蛋白表征送进生成模型，关注 LLM 能从序列和结构中读取什么。外部证据路线把同源、结构域和其他注释交给 LLM，关注系统能找到什么证据、如何综合、何时需要再查。二者可以结合。贯穿两条路线的第三个问题是怎样知道模型真的用了蛋白输入或工具证据。因此数据与评测各有独立章节。

**索引口径。** A/B/C 编号指向仓库目录，其他仓库条目给出具体路径，新增项链接原文。论文按其主要贡献放入一张技术表，重要交叉连接写在该行中。表内顺序按对当前课题的价值、你在讨论中的阅读深度和论文在技术脉络中的位置安排。目录内的 Codex 摘要与推荐顺序仅作为导航。发表状态区分主会、Findings、Workshop、预印本和内部稿，状态核验不到时显式标明。公开仓库核验记录见文末。

- [榜一 · 技术路线](#榜一--技术路线)
- [榜二 · 研究团队](#榜二--研究团队)
- [榜三 · 数据集与评测集](#榜三--数据集与评测集)

## 榜一 · 技术路线

### 1. Protein Foundation Models · 从序列预训练到功能预测

早期最常见的研究范式，可以概括为先在大规模蛋白序列上学习表征，再从这个表征读出特定性质。以 ESM-2 为例，掩码预测可以利用进化中保留下来的序列规律，预训练时无需为每条序列提供人工撰写的功能答案。遇到 GO、定位等任务时，用序列表征训练任务头，是一个典型的落地方式。标签空间和打分规则由任务预先定义。零样本变异评分、同源检索等是并行的读出方式，因此「早期都要训分类头」可以收窄为「功能标签预测的常见范式」。

这里容易混淆的是，同一篇 ESM-2 / ESMFold 论文涉及两层工作。ESM-2 提供表征，ESMFold 在此基础上预测结构。后来 SaProt 把结构信息移到预训练输入侧，让一个残基 token 同时携带氨基酸和局部结构信息。ESM3 又把序列、结构与功能提示放进多轨道生成模型。这里的功能轨道属于蛋白专用表示，与后文可以按问题生成自然语言解释的 Protein LLM 有不同接口。

| 论文 | 位置 | 核心方法 | 发表情况 |
| --- | --- | --- | --- |
| ESM-2 / ESMFold | [传统 / ESM-2](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/tree/main/protein-llm/structure/2022-ESM2-ESMFold) | 序列掩码预训练提供通用特征，ESMFold 将表征用于结构预测。 | [Science 2023](https://pubmed.ncbi.nlm.nih.gov/36927031/)，2022 预印本 |
| SaProt | [传统 / SaProt PDF](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/blob/main/protein-llm/2024-ICLR-saprot-protein-language-modeling-with-structure-aware-vocabulary-Paper-Conference.pdf) | 把氨基酸和 Foldseek 局部结构字母配成 token。是 Evolla 的蛋白编码器路线。 | [ICLR 2024 主会](https://proceedings.iclr.cc/paper_files/paper/2024/hash/1c42513b8895ab11fbbb5b7e8e6b6b02-Abstract-Conference.html) |
| ESM3 | [新增原文](https://www.science.org/doi/10.1126/science.ads0018) | 联合建模序列、结构、功能条件。BioReason-Pro 用其作为表征来源。 | Science 2025 |
| ESM-1b | [新增原文](https://www.pnas.org/doi/10.1073/pnas.2016239118) | 早期规模化证据，考察无监督序列表征中涌现的结构与功能规律。 | PNAS 2021 |
| ProtTrans | [新增原文](https://doi.org/10.1109/TPAMI.2021.3095381) | 比较大规模自监督 PLM，ProtT5 属于这一家族，与 ProtT3 是不同路线。 | IEEE TPAMI 2022 卷期，2021 在线 |
| ESMC / ESMFold2 | [新增技术报告与权重入口](https://github.com/Biohub/esm) | 新一代序列表征、结构模型与 ESM Atlas 平台，适合作为上游工具脉络看。 | Biohub 2026 技术发布 |

### 2. Protein–Language Modeling · 从跨模态对齐到原生多模态

2023 年前后，视觉多模态提供了三个已经有实验支撑的思路。CLIP 先解决图像与文字能否在共享空间匹配。BLIP-2、LLaVA 和 Flamingo 则分别展示，可以用查询压缩、输入序列投影或层间交叉注意力，让语言模型读取另一模态。蛋白领域已有 ESM 等可用的专用编码器，也有 Swiss-Prot 的序列与文字配对，这让迁移架构变得可行。随后的开放式问答又带出一个数据差异。一条数据库描述可以支持描述生成，但问法、目标和证据结构需要另行构造。 [CLIP](https://proceedings.mlr.press/v139/radford21a.html) · [BLIP-2](https://proceedings.mlr.press/v202/li23q.html) · [LLaVA](https://arxiv.org/abs/2304.08485) · [Flamingo](https://arxiv.org/abs/2204.14198)

### 2.0 Sequence-as-Language · 让序列直接进入语言模型

这条路线把蛋白质表示成模型词表中的序列符号，和自然语言共同进入同一模型。训练通常结合语料级预训练和指令微调。Galactica 给出了科学语料中的早期例子，ProLLaMA 更集中于蛋白继续预训练与多任务，BioT5+ 则把蛋白、小分子和文本放入统一的文本到文本接口。对我们的用途，这组工作可以回答一个基础对照问题。同样给序列和问题，专用蛋白编码器带来的增益有多大？

这里与 2d 的分界主要看论文主张。直接序列输入是实现层面的选择。AMix-2 等则把联合词表、训练方式与多种生成方向的原生能力作为论文中心，所以在后面单列。Mol-Instructions 常用于这条路线的指令微调，其主要贡献在数据榜中另有一行。

| 论文 | 位置 | 核心方法 | 发表情况 |
| --- | --- | --- | --- |
| ProLLaMA | [新增原文](https://www.computer.org/csdl/journal/ai/2026/02/10979347/26httrdzzdS) | 蛋白序列继续预训练与多任务指令微调，覆盖部分蛋白理解与生成任务。 | IEEE Transactions on Artificial Intelligence，2026 卷期，2024 预印本 |
| BioT5+ | [新增原文](https://arxiv.org/abs/2402.17810) | T5 式统一输入输出，蛋白序列、分子与自然语言任务共享模型。 | Findings of ACL 2024 |
| InstructProtein | [传统 / InstructProtein](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/tree/main/protein-llm/instruction-qa/2024-ACL-InstructProtein) | 用知识图谱生成指令，支持序列到说明及文本到序列的双向任务。兼见数据榜 OPI。 | [ACL 2024 主会](https://aclanthology.org/2024.acl-long.62/) |
| Galactica | [新增原文](https://arxiv.org/abs/2211.09085) | 科学语料中纳入蛋白等专门符号，以自回归语言建模统一处理。 | arXiv 2022 预印本 |

### 2a. Cross-modal Alignment · 从相似度检索到开放词汇功能注释

最自然的起点是把蛋白和文本编码成可比较的向量。ProtST 把蛋白描述引入训练，除了全局匹配，还考虑蛋白与文本的局部关系和掩码建模。ProTrek 把同一思路扩展到序列、结构与功能文本，支持任意模态间检索。它在这张图上同时是一个代表性对齐模型，也是在 Evolla、CoKE 中可以直接使用的证据工具。

还有一支从检索转到分类。ProtNote 将候选 GO 的文本描述作为模型输入，让模型给“这条序列是否具有这项功能”打分。这样测试时可以换入训练时未见过的 GO 标签描述。可以把它理解为按标签文本动态定义类别。开放词汇分类、跨模态检索和开放式生成共享部分表示技术，最终评测却分别关注标签命中、排序或答案事实。FAPM 也在这里主收，它的 Q-Former 和生成式预训练目标值得与 ProtT3 一起读，主要下游用途是功能注释匹配。

| 论文 | 位置 | 核心方法 | 发表情况 |
| --- | --- | --- | --- |
| ProtST | [传统 / ProtST](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/tree/main/protein-llm/sequence-text/2023-ProtST) | 序列与生物文本全局及局部对齐，用于零样本分类和跨模态检索。 | [ICML 2023 主会](https://proceedings.mlr.press/v202/xu23t.html) |
| ProTrek | [B9](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/tree/main/protein-llm-frontiers/B9_2026_Nature-Biotechnology_ProTrek) | 序列、结构及功能自然语言的三模态对比检索。 | [Nature Biotechnology](https://www.nature.com/articles/s41587-025-02836-0)，2025 在线 / 2026 卷期 |
| ProtNote | [B7](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/tree/main/protein-llm-frontiers/B7_2025_Bioinformatics_ProtNote) | 按蛋白序列和标签描述打匹配分，支持未见 GO 术语。 | [Bioinformatics 2025](https://academic.oup.com/bioinformatics/article/41/5/btaf170/8113843) |
| FAPM | [新增原文](https://academic.oup.com/bioinformatics/article/40/12/btae680/7900294) | 蛋白—文本 Q-Former，对齐后支持功能候选匹配。架构关联 2b。 | Bioinformatics 2024 |
| MZSGO | [新增原文](https://academic.oup.com/bioinformatics/article/42/5/btag168/8586736) | 将 PLM 的进化表征与语言模型提供的标签语义结合，做零样本 GO 注释。 | Bioinformatics 2026 |
| OPUS-GO | [新增原文](https://openreview.net/pdf/765133b912c78c43e077a6bd65418f02ad9d20f3.pdf) | 融合序列与 GO 术语信息做序列级功能注释，本组的标签预测参照。 | ICLR 2025 GEM Workshop |
| ProteinDT / ProteinCLAP | [新增原文](https://arxiv.org/abs/2302.04611) | ProteinCLAP 先对齐蛋白与文本，ProteinDT 用这个空间支持条件生成。 | arXiv 2023，正式录用未核实 |
| OntoProtein | [新增原文与数据入口](https://github.com/zjunlp/OntoProtein) | 把 GO 结构、文本和序列纳入预训练，提供 ProteinKG25。 | ICLR 2022 主会 |

### 2b. Cross-modal Generative LLM · 三种桥接架构

共同的计算路径是 `蛋白输入 → 专用编码器 → 跨模态桥接 → LLM 生成答案`。早期问题是把表征接通之后，模型能不能写出功能描述。等功能问答被纳入，桥接模块还要决定怎样保留细粒度证据，而指令数据要教会 LLM 针对同一条序列回答不同的问题。

下面的「类 BLIP-2」对应你说的「类 CLIP-2」。这里用 **BLIP-2** 原名，因为 ProtT3 迁移的是它的 **Q-Former 与两阶段桥接**。CLIP 式对比对齐主要是训练目标，也能出现在其他桥接架构中。三种归类看的是蛋白信息进入 LLM 的位置与形式：

| 桥接架构 | 信息怎样进入 LLM | 代表工作 |
| --- | --- | --- |
| **类 BLIP-2（Q-Former）** | 学习一组查询，从残基表示中提取有限数量的模态 token。常先训练对齐、匹配和生成，再接语言解码器。 | ProtT3 |
| **类 LLaVA（输入端投影）** | 用线性层、MLP、Adapter 或重采样器做成 LLM 可读的输入 embedding，再和文本指令共同进入输入序列。 | Adapter、OPUS-PLLM、Prot2Text-V2、EvoLlama |
| **类 Flamingo（层间交叉注意力）** | 将蛋白特征保留为独立的条件表示，解码器在中间层通过 cross-attention 读取。 | Evolla；Prot2Text 属于更宽泛的解码器 cross-attention 一类 |

ProtT3 和 Prot2Text 是两种早期解法。前者从变长的序列表征里用查询抽取信息，分别用对比、匹配和描述生成检验桥接。后者同时编码序列和结构图，把二者送到 GPT-2 生成固定类型的功能描述。Prot2Text-V2 延续原团队的任务，把主输入收敛到序列，并把研究重点转向对比对齐和低同源评测。这条前后关系有助于理解为何 V2 的主要价值在于让简单输入也能产出可评估的功能文本。

本组的路线可以读成 **Adapter → OPUS-PLLM**。Adapter 用对比学习改善 ESM-2 表征，再用短软 token 桥接 Llama。OPUS-PLLM 延续这套桥接和三阶段训练，把问题推进到同一生成接口能否覆盖描述、GO、EC 和定位，以及如何与专用判别模型公平比较。ProtSynGen 进一步把关注点移到开放问答监督，见第 4 节和团队榜。Evolla 的出发点与此并行，主要看更大规模的蛋白—文本语料、分层交叉注意力和可选的外部注释检索。

| 论文 | 位置 | 桥接架构细分 | 核心方法 | 发表情况 |
| --- | --- | --- | --- | --- |
| ProtT3 | [传统 / ProtT3](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/tree/main/protein-llm/instruction-qa/2024-ProtT3) | **类 BLIP-2** | ESM-2 与 Q-Former，训练对比、匹配、描述生成，再接 LLM。 | [ACL 2024 主会](https://aclanthology.org/2024.acl-long.324/) |
| OPUS-PLLM | [ours / OPUS-PLLM PDF](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/blob/main/ours/pllm2025_0617.pdf) | **类 LLaVA**，带对比对齐 | ESM-2 → Adapter → 8 个软 token，统一生成式功能任务，比较专用判别模型。 | [Genome Biology 2026](https://doi.org/10.1186/s13059-026-04109-8) |
| Cross-modal Adapter | [ours / Adapter PDF](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/blob/main/ours/EfficientlyBridgingProteinLanguageModelandLargeLanguageModel.pdf) | **类 LLaVA**，前置 CLIP 式对齐 | 冻结基础编码器，线性 Adapter 对齐，MLP 与 LoRA 接生成，同时评估改进的序列表征。 | 仓库手稿，正式录用未核实 |
| Evolla | [B10](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/tree/main/protein-llm-frontiers/B10_2025_bioRxiv_Evolla) | **类 Flamingo** | SaProt → latent compressor → 门控层间交叉注意力，另有可选 RAG。 | [bioRxiv 2025 首发、2026 更新](https://github.com/westlake-repl/Evolla) |
| Prot2Text | [传统 / Prot2Text](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/tree/main/protein-llm/function-prediction/2024-AAAI-Prot2Text) | **类 Flamingo（按注入位置）** | ESM-2 与结构 RGCN 联合编码，GPT-2 cross-attention 解码。未采用 Flamingo 式门控与重采样组合。 | [AAAI 2024 主会](https://ojs.aaai.org/index.php/AAAI/article/view/28948) |
| Prot2Text-V2 | [B1](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/tree/main/protein-llm-frontiers/B1_2025_NeurIPS_Prot2Text-V2) | **类 LLaVA**，带对比对齐 | 通过统计池化的对比学习与轻量非线性投影，从序列生成描述。 | [NeurIPS 2025 主会](https://proceedings.neurips.cc/paper_files/paper/2025/hash/25a3e5c979a5507fd534360ab04f72bd-Abstract-Conference.html) |
| Protein2Text | [B5](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/tree/main/protein-llm-frontiers/B5_2025_NAACL_Protein2Text) | **类 LLaVA + 重采样器** | 调整 LLaVA 输入桥接，用 PubMed 派生问答训练开放式描述。 | [NAACL 2025 Industry Track](https://aclanthology.org/2025.naacl-industry.68/) |
| EvoLlama | [新增原文](https://arxiv.org/abs/2412.11618) | **类 LLaVA** | 联合结构与序列表示并投影进 LLM，用蛋白指令和语言化属性任务训练。 | arXiv 2024，正式录用未核实 |
| STELLA | [B8](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/tree/main/protein-llm-frontiers/B8_2026_ACL-Findings_STELLA) | **类 LLaVA**，重点在统一编码 | 联合序列和结构编码，做功能描述及酶反应预测。 | [Findings of ACL 2026](https://aclanthology.org/2026.findings-acl.1254/) |
| ProtLLM | [传统 / ProtLLM](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/tree/main/protein-llm/sequence-text/2024-ACL-ProtLLM) | **类 LLaVA（输入端映射变体）** | protein-as-word，将多条蛋白表示与文本交错放入同一上下文。 | [ACL 2024 主会](https://aclanthology.org/2024.acl-long.484/) |

### 2c. Multimodal Biological Reasoning · 从直接作答到推理后训练

这里的变化是把「有一个能看序列的 LLM」进一步改成「有一个能根据序列与背景解释答案的推理模型」。BioReason 的 DNA 工作在多模态架构上加入推理训练。BioReason-Pro 把这一思路迁到蛋白，输入包括 ESM3 表征与预先获得的生物上下文，GO-GPT 等提供候选术语，LLM 生成解释和功能结果。BioReason-Pro 2 的公开版本继续沿用蛋白表征与生物背景组合，扩展训练并公开 SFT 和以 LLM judge 作为奖励的 RL checkpoint。

与第 3 节的交界有两个容易混淆的地方。第一，回答前推理若干步，属于生成策略；能够在推理途中决定向外部工具要什么资料，属于取证策略。第二，GO 命中可给训练一个可计算的目标，解释中每个生物学断言的真伪仍需要额外检查。BioMiRAGE 的输入扰动正好补充这类研究，测试当序列表征和文本证据冲突时，模型实际上跟随哪一项。

| 论文 | 位置 | 核心方法 | 发表情况 |
| --- | --- | --- | --- |
| BioReason-Pro | [B3](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/tree/main/protein-llm-frontiers/B3_2026_bioRxiv_BioReason-Pro) | ESM3 表征、GO 候选和生物上下文驱动功能推理，结合 SFT 与输出级 RL。 | [bioRxiv 2026 v2](https://www.biorxiv.org/content/10.64898/2026.03.19.712954v2.full) |
| BioReason-Pro 2 | [新增官方发布](https://github.com/NVIDIA-BioNeMo/BioReason-Pro-2) | 蛋白表征和上下文输入，公开 SFT/RL 权重，RL 版本使用 GRPO 和 LLM judge 奖励。 | 2026 官方模型发布，论文录用未核实 |
| BioReason | [新增原文与代码](https://github.com/bowang-lab/BioReason) | DNA foundation model 接 LLM，再做生物任务推理训练。属于蛋白版的可追踪前身。 | NeurIPS 2025 主会 |

### 2d. Native Multimodal Modeling · 在统一模型内学习蛋白与语言

2b 用一个外部蛋白编码器为文本 LLM 提供条件。原生多模态路线进一步把蛋白符号纳入统一模型的训练和输出，目标是既能理解序列和结构，也能生成相应模态。AMix-2 重点研究蛋白和语言的原生共训，以及以时间和同源切分测试模型理解。Trion-1 把骨架也纳入统一扩散语言模型，BioMatrix 更强调不同对象与模态的多方向建模。

这支与我们的交点在于 backbone。原生模型可能同时输出证据解释与蛋白相关结果，因此适合做 3d 的候选底座。读的时候要把序列理解的结果、生成方向的结果和工具调用能力分别找出来核对。统一词表能让模型接收蛋白输入，工具决策仍要看 harness、交互训练和闭环评测。

| 论文 | 位置 | 核心方法 | 发表情况 |
| --- | --- | --- | --- |
| AMix-2 | [B15](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/tree/main/protein-llm-frontiers/B15_2026_arXiv_AMix-2) | 统一蛋白—文本表示与块式扩散模型，配套 ProteinArena 检验时间和同源泛化。 | [arXiv 2026](https://arxiv.org/abs/2605.30963) |
| Trion-1 | [B17](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/tree/main/protein-llm-frontiers/B17_2026_arXiv_Trion-1) | 在扩散语言模型中统一自然语言、序列和蛋白骨架。 | [arXiv 2026](https://arxiv.org/abs/2610.31215) |
| BioMatrix | [B16](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/tree/main/protein-llm-frontiers/B16_2026_arXiv_BioMatrix) | 蛋白、小分子、多种序列或结构表示与语言的统一建模。 | [arXiv 2026](https://arxiv.org/abs/2606.22138) |

### 3. Context-Driven Protein Understanding · 把专业工具的输出交给 LLM

这条路线把蛋白模态识别的一部分交给生物工具，让 LLM 处理带生物语义的证据。同一蛋白可用 ESM 表征做索引，也可以用 BLASTp 找同源，用 InterProScan 找结构域，得到可读的功能线索。用不用 ESM 并非判别条件。生成器读取的可以是**序列隐藏向量**，也可以是**可检查的工具证据**。Evolla 说明两种输入完全可以共存。

我们已有的 PFUA 三组实验给这条脉络一个具体切口。一组是一次给齐，一组按固定顺序逐轮给，第三组让模型自主取证。后两组都可能出现多轮调用，只有最后一组把下一步证据选择交给模型。将这三个设置与同预算、同协议的结果一起看，比单独比较是否叫 Agent 更能说明自适应取证的增量。

### 3a. Static RAG · 固定流程检索与证据筛选

RAPM 建立了训练外的检索与生成基线，并把问题引向评测。如果最近邻本来就能交出答案，单看文本相似度容易把注释迁移误读成模型推理。CoKE 则把范围扩展到不同类型的生信证据，以同源和结构域为主，并有条件回退到 ProTrek。正式版附录写的是预设取证与优先级，所以这里与 RAPM 同列。

后续可以沿着「问题在何时影响证据」来读。ProtQueSt 在召回前让问题改变检索表征。QProtFuse 进一步让问题决定更重视 ESM-2 的哪些层。2D-ProteinRAG 把改进放在取回之后，一方面筛掉与问题无关的字段，另一方面处理多个同源条目间的冗余和冲突。这些方法为多轮 Agent 提供强对照。即使流程固定，证据质量也能通过查询条件化和去噪明显改变。

| 论文 | 位置 | 核心方法 | 发表情况 |
| --- | --- | --- | --- |
| RAPM | [B13](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/tree/main/protein-llm-frontiers/B13_2025_EMNLP_RAPM) | 序列/表征双索引与文本证据，提出 Prot-Inst-OOD 和 Entity-BLEU。 | [EMNLP 2025 主会](https://aclanthology.org/2025.emnlp-main.1211/) |
| CoKE | [B2](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/tree/main/protein-llm-frontiers/B2_2026_ICLR_CoKE) | 固定规则组合近缘 GO 与结构域证据，ProTrek 回退。也是表征来源对照。 | [ICLR 2026 主会](https://proceedings.iclr.cc/paper_files/paper/2026/hash/e19ab2dde2e60cf68d1ded18c38938f4-Abstract-Conference.html) |
| ProtQueSt | [B14](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/tree/main/protein-llm-frontiers/B14_2026_ICML-Workshop_ProtQueSt) | 问题条件检索与结构感知支路融合，在 Prot-Inst-OOD 上比较 RAG。 | [ICML 2026 FM4LS Workshop](https://icml2026fm4ls.github.io/pages/accepted-paper.html) |
| 2D-ProteinRAG | [B18](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/tree/main/protein-llm-frontiers/B18_2026_arXiv_2D-ProteinRAG) | 同源检索之后做问题维度筛选与同源条目维度去噪。 | [arXiv 2026](https://arxiv.org/abs/2605.17261) |
| QProtFuse | [B19](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/tree/main/protein-llm-frontiers/B19_2026_arXiv_QProtFuse) | 问题引导的 ESM-2 层融合与证据排序。 | [arXiv 2026](https://arxiv.org/abs/2610.30180) |
| Protein as a Second Language | [B6](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/tree/main/protein-llm-frontiers/B6_2025_arXiv_Protein-as-a-Second-Language) | 冻结 LLM，用选出的序列—问答示例做上下文学习。是示例检索的对照。 | arXiv 2025 |

### 3b. Agentic Inference · 模型在推理时自主取证

PFUA 与固定 RAG 的关键区别，是下一次工具调用可以依赖已经返回的结果。因而它真正值得对照的是在同一模型、工具、答案指令和预算下，自主决定工具时机、次序与停止条件的收益。论文也有 SFT/GRPO 实验，相关训练针对文中的文本推理模型，不能直接用来证明在线 PFUA 骨干学会了闭环工具策略。原文支持「工具调用与推理交替」，阅读和复现实验时也无需把每轮强制提出、总结并更新假设当成它统一执行的规则。

PSB 的 GO-Agent 是另一种更具体的用法。它面对已有 GO 候选，在工具证据、分类群约束和本体关系下修订分数，并给出理由。因而它与 PFUA 的不同不只在工具，各自的答案空间和可检查对象也不同。前者可检查标签与更新过程，后者还要检查自由文本中的功能断言。

| 论文 | 位置 | 核心方法 | 发表情况 |
| --- | --- | --- | --- |
| PFUA | [A1](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/tree/main/protein-llm-frontiers/A1_2026_ACL_PFUA) | 多轮交替推理与调用生信工具，比较静态证据与自主取证。 | [ACL 2026 主会](https://aclanthology.org/2026.acl-long.592/) |
| GO-Agent（PSB） | [A2](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/tree/main/protein-llm-frontiers/A2_2026_PSB_GO-Agent) | 结合初始 GO 分数、工具证据和本体约束，更新预测及理由。 | [PSB 2026 论文集](https://pubmed.ncbi.nlm.nih.gov/41758164/) |
| ProtFunAgent | [A6](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/tree/main/protein-llm-frontiers/A6_2025_NeurIPS-Workshop_ProtFunAgent) | 同源证据、GO 约束和生成后复核，关注注释稀缺情形。 | [NeurIPS 2025 Efficient Reasoning Workshop 公开稿](https://openreview.net/pdf?id=nbhVlT9lbl)，录用状态待核 |

### 3c. Agentic Post-training · 训练取证行为本身

这里进一步要求训练数据能把模型的一次输出映射到真实工具动作，工具观察回到上下文，当前策略继续决策。与只奖励最终答案相比，交互过程还能提供工具使用、重复调用或无效动作等反馈，但要进一步证明这些反馈能改善最后的功能注释。

ProtAgent 最值得看的是相同闭环协议下的信用分配实验，整条轨迹统一赋值和按轮回传给模型带来不同的学习信号。ICML Workshop 的 GOAgent 把策略训练落到 GO 配置，有整条蛋白和结构域级证据。设计方向的 ProtoCycle 也有相关的工具规划与反思奖励，放在第 6 节作为邻域参照。

| 论文 | 位置 | 核心方法 | 发表情况 |
| --- | --- | --- | --- |
| ProtAgent | [A4](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/tree/main/protein-llm-frontiers/A4_2026_arXiv_ProtAgent) | 小模型 SFT 学接口，再用真实工具交互的 on-policy REINFORCE；对比逐步回报和轨迹级回报。 | [arXiv 2026](https://arxiv.org/abs/2610.33746) |
| GOAgent（Tool-Orchestrating） | [A3](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/tree/main/protein-llm-frontiers/A3_2026_OpenReview_GOAgent-Tool-Orchestrating) | 多轮策略训练面向 GO 注释，组织整条蛋白与结构域证据。 | [ICML 2026 GenBio Workshop](https://aiworkshoptracker.com/workshop/icml-2026-genbio/) |

### 3d. Omni + Agent · 让同一个模型读蛋白并决定怎样搜索

这里要看两个接口。第一，蛋白 embedding 是否真正送进决策模型。第二，下一轮搜索是否可以随观察改变，以及策略有没有经过交互训练。ProtRLSearch 提供了目前值得优先读的组合案例，序列与问题一起作为条件，通过多轮检索写成报告，并有 RL。仍要从消融里问清序列模态贡献了什么，以及相同的搜索证据给文本型骨干后差多少。它展示了「多模态条件 + Agent」，更严格的「原生多模态统一 backbone + Agentic RL」则需同时核对 2d 的架构和这里的训练协议。

| 论文 | 位置 | 核心方法 | 发表情况 |
| --- | --- | --- | --- |
| ProtRLSearch | [A5](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/tree/main/protein-llm-frontiers/A5_2026_arXiv_ProtRLSearch) | 蛋白和文本共同作为条件，多轮搜索；多维奖励训练搜索与报告生成。 | [arXiv 2026](https://arxiv.org/abs/2603.01464) |
| BioMedSearch | [新增原文](https://arxiv.org/abs/2510.13926) | **前置工作 · 通用生医多源搜索**。提供多源检索与报告原型，是 ProtRLSearch 论文的对照。 | arXiv 2025，正式录用未核实 |
| Speak to a Protein | [C1](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/tree/main/protein-llm-frontiers/C1_2026_JCIM_Speak-to-a-Protein) | 交互式蛋白分析助手，结合工具、文献、三维界面和代码执行。适合对照 harness 与交互方式。 | JCIM 2026，见仓库原文 |

### 4. Data Evolution & Verification · 从注释字段到交互环境

数据线可以写成 **注释配对 → 指令化 → 知识组合 → 带解释的样本 → 交互轨迹与环境**。这五步可以共享同一底层事实。Swiss-Prot 中一条催化注释，既能作为配对文本，也能写成题目的答案，或和文献证据一起变成一道开放题。多一种问法是数据形式变了。增加可交叉核实的文献或新的实验记录，才是新证据。

Mol-Instructions 解决了数据库字段难以直接用于指令微调的问题。ProtSynGen 的关键进展是从蛋白中心的图谱里挑选一组相关事实，以原子、聚合、复杂等粒度组织问题，并做事实核查。ProteinLMDataset-Reason 补上了显式的解释字段。要把这些资源用于 Agentic RL，还需要定义模型在每一步能看见什么、可以发出哪些动作，以及什么样的结果算成功。缓存真实工具输出同样可以建立可交互环境，只要模型动作决定读到哪条观察、何时停止。GenEnv 和 EnvScaler 有额外的变化维度，包括根据当前能力调难度、生成任务实例和验证可执行性。

| 论文 | 位置 | 核心方法 | 发表情况 |
| --- | --- | --- | --- |
| ProtSynGen | [ours / ProtSynGen PDF](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/blob/main/ours/ProtSynGen%20Knowledge%20Graph-Guided%20Open-Ended%20Data%20Synthesis.pdf) | 用数据库注释和文献构造蛋白知识图谱，分层采样合成开放 QA 并审核事实。 | [Findings of EMNLP 2026](https://aclanthology.org/2026.findings-emnlp.826/) |
| Mol-Instructions | [传统 / Mol-Instructions](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/tree/main/protein-llm/instruction-qa/2024-ICLR-Mol-Instructions) | 将生物数据库条目转成多个领域的指令任务，蛋白子集成为多篇工作的共用基线。 | [ICLR 2024 主会](https://proceedings.iclr.cc/paper_files/paper/2024/hash/d346d91999074dd8d6073d4c3b13733b-Abstract-Conference.html) |
| ProteinLMDataset-Reason | [B4](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/tree/main/protein-llm-frontiers/B4_2026_Scientific-Data_ProteinLMDataset-Reason) | 按 Swiss-Prot 事实生成多层问答、解释和难度标注，并发布独立评测集。 | [Scientific Data 2026](https://www.nature.com/articles/s41597-026-08175-2) |
| Pika / PQA | [传统 / Pika](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/tree/main/protein-llm/instruction-qa/2024-NeurIPS-Workshop-Pika) | 构造开放式蛋白问答，强调同源去偏及生化内容评价。 | [NeurIPS 2024 Workshop](https://openreview.net/pdf?id=z54ZEqbU2m) |
| EnvScaler | [通用 / EnvScaler](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/tree/main/llm-frontiers/2026-EnvScaler) | 程序化合成交互工具环境、任务与验证器，适合借鉴静态资源变成可运行任务的方法。 | Findings of ACL 2026，见仓库原文 |
| GenEnv | [C2](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/tree/main/protein-llm-frontiers/C2_2026_NeurIPS_GenEnv) | 环境生成器和 Agent 随任务难度对齐共同演进。重点是环境构造和课程机制。 | NeurIPS 2026，见仓库收录版本 |

### 5. Evaluation · 从答对标签到验证用了什么证据

CAFA 的长处是把功能落到可比较的 GO 术语，并利用随时间新增的可评价注释。它回答标准标签预测做得如何。开放文本任务中，ROUGE 或 BERTScore 可以量文本相似度，RAPM 的 Entity-BLEU 则检查关键生物实体，对套话的依赖较小。两者仍都需要区分「提到了正确实体」「把正确关系说清楚」和「给出了可核实证据」。ProtSynGen 的开放 QA 与 BioMiRAGE 的输入冲突实验分开处理了其中一些问题。

对于 Agent，建议按三种观测理解已有论文的结果。**结论层**看 GO、EC 或开放回答的事实。**证据层**检查引用能否支持断言，以及换掉某个工具是否改变答案。**执行层**记录取证成功率、预算、失败归因和重复运行的一致性。这样能解释为什么 Agent 有时 ROUGE 一般却提供更可核查的证据，也能解释为何更长的轨迹本身给不了质量结论。

| 论文或基准 | 位置 | 核心方法 | 发表情况 |
| --- | --- | --- | --- |
| CAFA 系列 | [CAFA3 论文](https://doi.org/10.1186/s13059-019-1835-8) · [CAFA5](https://www.kaggle.com/competitions/cafa-5-protein-function-prediction) | 时间切分、实验支持的新增 GO 注释、按术语体系计分。 | Genome Biology 2019（CAFA3）；CAFA5 竞赛 2023 |
| BioMiRAGE | [B12](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/tree/main/protein-llm-frontiers/B12_2026_arXiv_BioMiRAGE) | 固定其他变量，替换或冲突配对生物表征，测试模型用的是哪个输入。 | [arXiv 2026](https://arxiv.org/abs/2610.00898) |
| Protein-Set Annotation Benchmark | [A7](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/tree/main/protein-llm-frontiers/A7_2026_bioRxiv_Protein-Set-Annotation-Benchmark) | 蛋白组级功能注释，检查证据解释、覆盖率与重复运行稳定性。 | [bioRxiv 2026](https://www.biorxiv.org/content/10.64898/2026.04.18.719404v1) |
| PROBE | [B11](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/tree/main/protein-llm-frontiers/B11_2026_BMC-Bioinformatics_PROBE) | 从给定功能文字映射到实验支持的 GO 标签，可作为语言侧注释对照。 | [BMC Bioinformatics 2026](https://doi.org/10.1186/s12859-026-06697-5) |
| BioAgent Bench | [C3](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/tree/main/protein-llm-frontiers/C3_2026_ICML_BioAgent-Bench) | 通用生信工作流，基于可核查产物及扰动前后表现评测。 | [ICML 2026 主会](https://proceedings.mlr.press/v306/fa26a.html) |
| ScienceAgentBench | [通用 / ScienceAgentBench](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/tree/main/llm-frontiers/2024-ScienceAgentBench) | 以科学数据任务中的代码和可执行产物衡量 Agent。 | ICLR 2025，见仓库原文 |
| BixBench | [C4](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/tree/main/protein-llm-frontiers/C4_2025_arXiv_BixBench) | 多步骤计算生物学分析，适合参考真实文件和多步题目的组织形式。 | arXiv 2025，见仓库原文 |

### 6. 邻域参考 · 蛋白设计、科研 Agent 与训练方法

这些工作回答的主要任务与序列到功能预测不同，但能提供可以迁移的实验设计。ProtoCycle 的启发是如何让工具反馈和反思参与策略优化。ORI 的启发是实验信号怎样进入迭代评估。AgentFold 和 MSA Auto-Research Agent 对应闭环搜索与计算预算，Paper2Agent 对应如何把研究代码变成可执行的工具接口。设计方向只收与证据、训练或评测有联系的代表论文。

| 论文 | 位置 | 可以借鉴的问题 | 发表情况 |
| --- | --- | --- | --- |
| ProtoCycle | [C5](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/tree/main/protein-llm-frontiers/C5_2026_ACL-Findings_ProtoCycle) | **蛋白质设计 Agent**。多轮反馈和反思在何处增加信息，过程奖励如何消融。 | Findings of ACL 2026，见仓库原文 |
| ORI | [C6](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/tree/main/protein-llm-frontiers/C6_2026_Nature-Communications_ORI) | **蛋白功能设计与增强**。本体与实验反馈结合时如何解释迭代结果。 | Nature Communications 2026，见仓库原文 |
| Paper2Agent | [通用 / Paper2Agent PDF](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/blob/main/llm-frontiers/2026-Nature-Paper2Agent.pdf) | **通用科研 Agent**。论文、代码和材料如何包装成可执行工具与可检查输出。 | [Nature 2026](https://www.nature.com/articles/s41586-026-11044-y) |
| AgentFold | [C9](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/tree/main/protein-llm-frontiers/C9_2026_EMNLP_AgentFold) | **折叠模型研发 Agent**。比较闭环与独立提案时，控制总评估次数。 | EMNLP 2026 主会，见仓库原文 |
| MSA Auto-Research Agent | [C11](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/tree/main/protein-llm-frontiers/C11_2026_arXiv_MSA-Auto-Research-Agent) | **结构预测输入搜索**。固定下游预测器，考察推理时迭代调整带来的增益。 | arXiv 2026，见仓库原文 |
| StoiAgent | [C8](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/tree/main/protein-llm-frontiers/C8_2026_bioRxiv_StoiAgent) | **复合物化学计量推断**。对照序列、结构和文献证据如何汇合到候选排序。 | bioRxiv 2026，见仓库索引 |
| BioDesignBench | [C10](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/tree/main/protein-llm-frontiers/C10_2026_bioRxiv_BioDesignBench) | **蛋白设计 Agent 评测**。分析工具轨迹、探索深度和停止行为。 | bioRxiv 2026，见仓库索引 |
| AgentPLM | [C12](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/tree/main/protein-llm-frontiers/C12_2026_ICML-Workshop_AgentPLM) | **蛋白序列设计**。观察计算反馈如何进入解码和轨迹评估。 | ICML 2026 GenBio Workshop，见仓库原文 |
| AutoProteinEngine | [C7](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/tree/main/protein-llm-frontiers/C7_2025_COLING_AutoProteinEngine) | **蛋白建模 AutoML**。把自然语言任务拆成数据处理、建模和调参操作。 | COLING 2025 Industry Track，见仓库原文 |
| XRPO | [通用 / XRPO](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/tree/main/llm-frontiers/2025-XRPO) | **通用 RL 方法**。看采样预算中探索、利用和有效训练信号的关系。 | ICML 2026，见仓库原文 |

## 榜二 · 研究团队

直接相关的工作以**给定蛋白序列，产出功能说明或标签**为判断标准。某模型只在部分任务满足这个条件时标为「部分直接」。学习可检索表征、提供数据或做标签候选预测的工作写明具体产物。蛋白设计、突变效应预测、结构预测、分子动力学和计算工作流分别写明。团队按有连续论文或合作作者关系整理，一所机构出现在两篇论文中只说明机构重合。

### 1. 复旦马剑鹏团队 · Adapter、统一功能预测与开放问答

OPUS-GO 从可标准化评测的 GO 注释切入。Cross-modal Adapter 把问题移到表征接口，先用蛋白—文本对齐改善表示，再选择下游预测头或语言生成。OPUS-PLLM 的直接方法前身是 Adapter，延续 ESM-2、对比对齐、软 token 投影与 LLM 的三阶段路线，同时把描述生成和 GO、EC、定位等任务拉到一个框架里，重点增加生成式模型与专用模型的比较。ProtSynGen 又进一步处理数据问题，希望让模型练习从多条证据回答新问题。这样串起来，你组的研究脉络是从预测目标、模型接口到监督覆盖逐步展开。ProtRNA 是同一团队的跨模态迁移支线。

| 论文 | 与本课题的关系 | 这项工作回答什么 | 发表 |
| --- | --- | --- | --- |
| OPUS-PLLM · [ours / OPUS-PLLM PDF](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/blob/main/ours/pllm2025_0617.pdf) | **直接 · 多任务功能生成** | 一套生成接口如何覆盖自由文本和 GO、EC 等受约束输出。 | [Genome Biology 2026](https://doi.org/10.1186/s13059-026-04109-8) |
| Adapter · [ours / Adapter PDF](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/blob/main/ours/EfficientlyBridgingProteinLanguageModelandLargeLanguageModel.pdf) | **直接 · 功能描述与表征迁移** | 对齐如何同时帮助生成式描述和传统任务头。 | 手稿，正式录用未核实 |
| ProtSynGen · [ours / ProtSynGen PDF](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/blob/main/ours/ProtSynGen%20Knowledge%20Graph-Guided%20Open-Ended%20Data%20Synthesis.pdf) | **直接支撑 · 开放功能问答数据** | 如何从数据库与文献合成更有知识组合要求的 QA。 | [Findings of EMNLP 2026](https://aclanthology.org/2026.findings-emnlp.826/) |
| [OPUS-GO](https://openreview.net/pdf/765133b912c78c43e077a6bd65418f02ad9d20f3.pdf) | **直接 · GO 功能标签** | 序列级 GO 预测，适合作为标准标签分支的参照。 | ICLR 2025 GEM Workshop |
| [ProtRNA](https://pubmed.ncbi.nlm.nih.gov/40848715/) | **邻域 · RNA 表征与迁移** | 研究蛋白预训练模型怎样迁移到 RNA。 | Cell Systems 2025 |

### 2. 西湖大学袁法杰团队及合作者 · SaProt、ProTrek 与 Evolla

SaProt 学会读序列和结构。ProTrek 在这个方向上加入功能文本，提供可单独部署的跨模态检索。Evolla 既用 SaProt 作蛋白编码器，也可借 ProTrek 取外部证据，所以能从同一条研究线里看到表示学习、生成和检索怎样复用。SaProtHub 将使用门槛进一步降到可访问的模型与任务平台。PRIME 与 Pinal 分别走向计算工作流编排和蛋白质设计，属于同一合作网络的邻域产出。 [团队论文列表](https://fajieyuan.github.io/) · [港科大广州 Lu Lab 合作论文列表](https://lulab.hkust-gz.edu.cn/publications/)

| 论文 | 与本课题的关系 | 这项工作回答什么 | 发表 |
| --- | --- | --- | --- |
| Evolla · [B10](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/tree/main/protein-llm-frontiers/B10_2025_bioRxiv_Evolla) | **直接 · 开放式功能问答** | 蛋白表征、问题和可选注释证据怎样共同驱动回答。 | [bioRxiv 2025，2026 更新](https://github.com/westlake-repl/Evolla) |
| ProTrek · [B9](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/tree/main/protein-llm-frontiers/B9_2026_Nature-Biotechnology_ProTrek) | **组件 · 蛋白—功能文本互检索** | 怎样找语义上相关、序列不一定相近的功能证据。 | [Nature Biotechnology](https://www.nature.com/articles/s41587-025-02836-0)，2025 在线 / 2026 卷期 |
| SaProt · [传统 / SaProt PDF](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/blob/main/protein-llm/2024-ICLR-saprot-protein-language-modeling-with-structure-aware-vocabulary-Paper-Conference.pdf) | **组件 · 蛋白序列与结构表征** | 给以结构字母表示的蛋白输入提供可复用的编码器。 | ICLR 2024 主会 |
| [SaProtHub](https://www.nature.com/articles/s41587-025-02859-7) | **平台 · 模型共享、微调和推理** | SaProt 家族怎样供下游用户使用。 | Nature Biotechnology，2025 在线发表 |
| [PRIME](https://doi.org/10.1101/2025.09.22.677756) | **邻域 · 蛋白工程科研 Agent** | 多工具计算工作流怎样按工程目标组织。 | bioRxiv 2025 |
| [Pinal](https://www.nature.com/articles/s41586-026-11205-z) | **邻域 · 文本引导蛋白质设计** | 给定功能文字如何生成候选，任务方向与 Evolla 的功能问答相反。 | Nature 2026 |

### 3. 北大深圳 × IDEA 合作线 · 从序列语言化到检索基线

ProLLaMA 代表直接把蛋白当语言的阶段。RAPM 则拿多种预训练和对齐模型与检索基线对照，最后把更多注意力放到外部注释和数据划分上。两篇论文有机构和研究方向上的延续，其具体模型路线各自独立。沿研究者的后续合作还可追到 ProteinOPD 与 BioMD，前者是设计模型偏好对齐，后者是分子动力学。对于我们，最值得优先读的是 RAPM 的实验口径、训练侧检索库和 OOD 筛选。

| 论文 | 与本课题的关系 | 这项工作回答什么 | 发表 |
| --- | --- | --- | --- |
| RAPM · [B13](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/tree/main/protein-llm-frontiers/B13_2025_EMNLP_RAPM) | **直接 · 外部证据驱动功能问答** | 纯检索、固定 RAG 与微调模型各能提供多少效果。 | EMNLP 2025 主会 |
| [ProLLaMA](https://www.computer.org/csdl/journal/ai/2026/02/10979347/26httrdzzdS) | **部分直接 · 蛋白理解，与生成任务并列** | 无专用模态桥接时，语言模型能处理哪些蛋白任务。 | IEEE TAI 2026 卷期，2024 预印本 |
| [ProteinOPD](https://arxiv.org/abs/2605.10189) | **邻域 · 蛋白质设计的多目标偏好对齐** | 如何协调多个设计偏好与原有生成能力。 | arXiv 2026，见合作者项目 |
| [BioMD](https://yu-li.github.io/#publications) | **邻域 · 生物分子动力学** | 如何生成全原子动力学信息。 | ICLR 2026 |

### 4. Bo Wang Lab × Arc × NVIDIA 合作线 · 多模态推理到蛋白功能

BioReason 最早把 DNA 表征和语言模型绑到同一个推理任务中。蛋白版本把输入切换到蛋白表征，并在答案中保留 GO 标签与自然语言两条通道。GO-GPT 提供初步的术语候选，因此可以在同一系统里观察专用注释模型与生成模型如何分工。BioReason-Pro 2 的模型卡公开了 teacher、训练条数和评测口径，给版本间比较提供依据。它是讨论「显式解释有没有帮助」的主线，和 ProtAgent 的训练动作空间可以并排看。 [BioReason](https://github.com/bowang-lab/BioReason) · [BioReason-Pro 2 模型卡](https://huggingface.co/nvidia/BioReason-Pro-2-9B-SFT)

| 论文 | 与本课题的关系 | 这项工作回答什么 | 发表 |
| --- | --- | --- | --- |
| BioReason-Pro · [B3](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/tree/main/protein-llm-frontiers/B3_2026_bioRxiv_BioReason-Pro) | **直接 · 自然语言解释与 GO 功能预测** | 预先收集的信息与蛋白表征如何共同支持功能推理。 | bioRxiv 2026 |
| [BioReason-Pro 2](https://github.com/NVIDIA-BioNeMo/BioReason-Pro-2) | **直接 · 推理后训练及功能预测** | 合成推理 SFT、judge 奖励的 RL 及输入消融。 | 2026 官方发布，正式录用未核实 |
| [GO-GPT](https://bioreason.net/gogpt) | **直接组件 · 序列 → GO 候选** | 在组合系统里先提供候选术语。 | BioReason-Pro 所用组件 |
| [BioReason](https://github.com/bowang-lab/BioReason) | **邻域 · DNA–LLM 生物推理** | 追踪多模态推理架构的直接前身。 | NeurIPS 2025 主会 |

### 5. Prot2Text 作者线 · 从序列加结构到序列单输入

两代工作共享 Chatzianastasis、Abdine、Vazirgiannis 等作者。首代用序列加结构图生成自由文本，把研究问题从固定标签扩展到可读的功能描述。V2 用单条序列作为主输入，通过对比目标改善对齐和低同源条件下的生成。二者是少数可以把团队演进与同一输入输出任务清楚串起来的工作。另有 Jararweh 等人的 **Protein2Text**，其名字中多了 `ein`，是 PubMed 派生问答与重采样路线，作者组独立。 [首代](https://ojs.aaai.org/index.php/AAAI/article/view/28948) · [第二代](https://proceedings.neurips.cc/paper_files/paper/2025/hash/25a3e5c979a5507fd534360ab04f72bd-Abstract-Conference.html) · [Protein2Text](https://aclanthology.org/2025.naacl-industry.68/)

| 论文 | 与本课题的关系 | 这项工作回答什么 | 发表 |
| --- | --- | --- | --- |
| Prot2Text · [传统 / Prot2Text](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/tree/main/protein-llm/function-prediction/2024-AAAI-Prot2Text) | **直接 · 序列和结构 → 功能描述** | 两种蛋白模态如何融合进文本解码器。 | AAAI 2024 主会 |
| Prot2Text-V2 · [B1](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/tree/main/protein-llm-frontiers/B1_2025_NeurIPS_Prot2Text-V2) | **直接 · 序列 → 功能描述** | 精简输入后如何靠对齐和训练提高文本预测，且检验低同源表现。 | NeurIPS 2025 主会 |

### 6. 浙大 SciPilots / ZJUNLP · 用知识与指令组织蛋白任务

OntoProtein、Mol-Instructions 与 InstructProtein 给出了三个不同的数据接口。OntoProtein 学知识图谱关系，Mol-Instructions 把原始字段改写成可微调的指令，InstructProtein 又把结构化知识用于构造蛋白—文本双向指令。把它们和本组 ProtSynGen 对照，可以看到同样使用数据库注释时，较早的问题是覆盖哪些任务和标签，后来的目标进一步包括跨记录证据组合、题型开放性和答案审计。这是同一研究生态中的工作脉络，具体作者和合作归属以每篇为准。

| 论文 | 与本课题的关系 | 这项工作回答什么 | 发表 |
| --- | --- | --- | --- |
| InstructProtein · [传统 / InstructProtein](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/tree/main/protein-llm/instruction-qa/2024-ACL-InstructProtein) | **部分直接 · 序列到功能说明，另有反向生成** | 怎样用知识指令让同一个模型双向使用蛋白和文本。 | ACL 2024 主会 |
| Mol-Instructions · [传统 / Mol-Instructions](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/tree/main/protein-llm/instruction-qa/2024-ICLR-Mol-Instructions) | **直接支撑 · 指令数据** | 怎样把数据库字段变成预测、理解及生成任务。 | ICLR 2024 主会 |
| [OntoProtein](https://github.com/zjunlp/OntoProtein) | **组件 · GO 知识增强预训练** | 如何在预训练中显式使用本体关系，并提供 ProteinKG25。 | ICLR 2022 主会 |

### 7. 新加坡国立大学相关工作线 · Q-Former 路线与独立 RAG 合作

ProtT3 的核心作者组把视觉领域的两阶段桥接迁移到蛋白，建立了描述、问答和检索三类任务的对照。后来四川大学与 NUS 合作的 2D-ProteinRAG 聚焦实际同源证据的筛选。二者适合观念上并读，前者理解什么进入模型，后者研究查到的证据该怎样提供。这里有机构层面的接点，尚无依据把后者写成 ProtT3 同组的直接后继。

| 论文 | 与本课题的关系 | 这项工作回答什么 | 发表 |
| --- | --- | --- | --- |
| ProtT3 · [传统 / ProtT3](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/tree/main/protein-llm/instruction-qa/2024-ProtT3) | **直接 · 序列到描述与问答** | Q-Former 的组件和对齐目标怎样影响序列到语言的能力。 | ACL 2024 主会 |
| 2D-ProteinRAG · [B18](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/tree/main/protein-llm-frontiers/B18_2026_arXiv_2D-ProteinRAG) | **直接 · 同源证据支持的功能问答** | 多同源注释的筛选与去噪对最终回答有何增益。 | arXiv 2026 |

### 8. 华东师大相关工作线 · 输入序列与结构，或者从功能文字出发

EvoLlama 直接回应序列语言化的局限，组合结构和序列编码器来增强蛋白理解。PDFBench 把方向倒过来，考察从功能描述出发的设计任务。两者放在一节便于追踪机构内相邻问题，回答类型和评价协议应按各自原文理解。

| 论文 | 与本课题的关系 | 这项工作回答什么 | 发表 |
| --- | --- | --- | --- |
| [EvoLlama](https://arxiv.org/abs/2412.11618) | **直接 · 蛋白属性与功能理解** | 序列和结构的双输入对语言模型有什么帮助。 | arXiv 2024，正式录用未核实 |
| [PDFBench](https://proceedings.mlr.press/v306/kuang26d.html) | **邻域 · 功能约束下的蛋白设计评测** | 怎样评估从功能描述出发的设计能力。 | ICML 2026 主会 |

### 9. 上海交大洪亮团队及合作者 · 从序列结构表征到蛋白工程工作流

ProSST 与 ProtSSN 主要表明蛋白结构和序列表示怎样支持后续预测，VenusREM 将检索用于突变效应，因而它与 RAPM 共享检索增强的思想，但输出是变体效应。VenusX 把问题推进到更细粒度的功能语义，这一点和我们从「整条序列的一个总描述」走向局部证据的需求更接近。VenusFactory 将检索与微调整合成可用平台，VenusRAR 和 VenusFactory2 又分别涉及突变排序 Agent 和迭代的工程工作流。 [团队论文列表](https://ins.sjtu.edu.cn/people/lhong/papers.html)

| 论文 | 与本课题的关系 | 这项工作回答什么 | 发表 |
| --- | --- | --- | --- |
| [VenusX](https://ins.sjtu.edu.cn/people/lhong/papers.html) | **近邻 · 细粒度蛋白功能理解** | 残基和局部结构层面的功能语义怎样进入下游评测。 | ICLR 2026 |
| [ProSST](https://proceedings.neurips.cc/paper_files/paper/2024/file/3ed57b293db0aab7cc30c44f45262348-Paper-Conference.pdf) | **组件 · 序列结构 PLM** | 量化结构符号怎样进入序列模型和表示学习。 | NeurIPS 2024 主会 |
| [ProtSSN](https://doi.org/10.7554/eLife.98033) | **组件 · 序列结构建模、突变效应** | 结构感知的蛋白表征如何支持零样本变体评分。 | eLife 2025 |
| [VenusREM](https://doi.org/10.1093/bioinformatics/btaf189) | **邻域 · 突变效应预测** | 评估检索证据给突变评分增加的信息。 | Bioinformatics 2025，ISMB/ECCB |
| [VenusFactory](https://aclanthology.org/2025.acl-demo.23/) | **平台 · 蛋白工程数据和微调** | 将数据检索、模型与训练接口放在一起。 | ACL 2025 System Demonstrations |
| [VenusRAR](https://arxiv.org/abs/2602.00197) | **邻域 · 多 Agent 突变排序** | 候选排序与证据解释怎样分工。 | arXiv 2026 |
| [VenusFactory2](https://www.venusfactory.cn/) | **邻域 · 蛋白工程迭代 Agent** | 观察工程系统如何组织多轮任务。 | 2026 平台发布，论文录用未核实 |

### 10. Stanford × 港中文相关合作线 · 从蛋白 RL 到提案验证

这条线的目标主要是生成或优化候选蛋白。*From Supervision to Exploration* 用不同设计场景问蛋白模型在 RL 中能学到什么。Proteo-R1 将功能意图理解和结构生成分开，ProteoCraft 把工作组织为提案与验证。与我们最相通的是过程设计：区分一个能够提出新动作的策略，和一个能判断动作是否达标的验证器。它们的最终设计成功率与我们的功能标注分数分别解释。

| 论文 | 与本课题的关系 | 这项工作回答什么 | 发表 |
| --- | --- | --- | --- |
| [From Supervision to Exploration](https://arxiv.org/abs/2510.01571) | **邻域 · 蛋白设计及变体优化的 RL** | 监督预训练与策略探索分别改变哪些行为。 | arXiv 2025，正式录用未核实 |
| [Proteo-R1](https://proceedings.mlr.press/v306/wu26bq.html) | **邻域 · 推理引导蛋白设计** | 功能推理和几何生成如何分工。 | ICML 2026 主会 |
| [ProteoCraft](https://arxiv.org/abs/2611.03963) | **邻域 · 蛋白设计的提案—验证搜索** | 如何组织候选提案及独立验证。 | arXiv 2026 |

### 11. ESM 团队谱系 · Meta、EvolutionaryScale 与 Biohub

ESM-1b、ESM-2 与 ESMFold 是表示和结构建模的基础阶段。ESM3 开始显式统一序列、结构和功能条件。到 Biohub 的 World Model，ESMC、ESMFold2 与 Atlas 分别承担表征、结构和大规模参考资源。持续追这条谱系，主要为了理解许多功能模型复用的 encoder 从哪来、外部证据索引可以覆盖多大空间，以及结构输入的可得性怎样影响对照实验。 [Biohub 项目页](https://biohub.ai/esm/protein/about)

| 论文或版本 | 与本课题的关系 | 这项工作回答什么 | 发表 |
| --- | --- | --- | --- |
| ESM-1b / ESM-2 / ESMFold · [传统 / ESM-2](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/tree/main/protein-llm/structure/2022-ESM2-ESMFold) | **组件 · 序列表示与结构** | 可迁移的蛋白表示怎样随预训练规模提升。 | PNAS 2021 / Science 2023 |
| [ESM3](https://www.science.org/doi/10.1126/science.ads0018) | **组件 · 多轨道表征与条件生成** | 怎样统一蛋白序列、结构、功能条件。 | Science 2025 |
| [ESMC / ESMFold2 / Atlas](https://github.com/Biohub/esm) | **组件与平台 · 序列、结构和参考集合** | 新一代蛋白基础资源怎样支持表示和检索。 | Biohub 2026 技术发布 |

### 12. Brian Hie / Stanford–Arc 相关线 · 实验偏好如何进入模型

蛋白演化相关工作主要研究候选排序、优化与后训练，ProteinDPO 将实验适应度偏好用于更新蛋白生成模型。Evo 是基因组尺度的基础模型，提供更宽的序列模型背景。对我们，最能迁移的是如何设计监督信号。实验测得的候选差异与标注文本的相似度是两种不同信号，它们分别适合不同训练目标。

| 论文 | 与本课题的关系 | 这项工作回答什么 | 发表 |
| --- | --- | --- | --- |
| [Unsupervised Evolution](https://pubmed.ncbi.nlm.nih.gov/38963838/) | **邻域 · 蛋白复合物优化** | 结构感知的序列模型如何支持候选排序。 | Science 2024 |
| [Evo](https://www.science.org/doi/10.1126/science.ado9336) | **邻域 · 基因组基础模型** | 基因组尺度的预测和生成怎样共用模型。 | Science 2024 |
| [ProteinDPO](https://doi.org/10.1038/s41592-026-03137-3) | **邻域 · 蛋白生成模型的偏好后训练** | 怎样把实验适应度反馈编码成偏好。 | Nature Methods 2026 |

### 13. Agent 主线的独立作者群 · PFUA、ProtAgent 与 GO-Agent

这三条工作值得跟踪，但公开材料支持的是**方法递进**，团队间可各自查共同作者与机构。PFUA 的价值在推理时证据选择及其基线，ProtAgent 把焦点变成小模型的闭环训练和逐步信用分配，KAUST 的工作聚焦已有 GO 结果的受约束更新。它们最有价值的共同坐标是把预测质量和取证行为放在同一个测试协议里比较。

| 团队与工作 | 与本课题的关系 | 这项工作回答什么 | 发表 |
| --- | --- | --- | --- |
| 苏州大学等合作者 · PFUA [A1](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/tree/main/protein-llm-frontiers/A1_2026_ACL_PFUA) | **直接 · 开放功能问答 Agent** | 自主取证相对静态证据与固定顺序的价值。 | [ACL 2026 主会](https://aclanthology.org/2026.acl-long.592/) |
| Wang 等 · ProtAgent [A4](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/tree/main/protein-llm-frontiers/A4_2026_arXiv_ProtAgent) | **直接 · 功能注释 Agent 后训练** | 使用真实工具训练小模型时如何分配回报。 | [arXiv 2026](https://arxiv.org/abs/2610.33746) |
| KAUST 相关作者群 · GO-Agent [A2](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/tree/main/protein-llm-frontiers/A2_2026_PSB_GO-Agent) | **直接 · GO 标签更新 Agent** | 证据与本体约束怎样修正初始预测。 | [PSB 2026](https://pubmed.ncbi.nlm.nih.gov/41758164/) |

## 榜三 · 数据集与评测集

蛋白功能的数据来源要分三层看。**生物事实**可能来自 Swiss-Prot、GOA、文献或专用数据库。**样本加工**决定一条事实变成描述、选择题、开放问答还是工具监督。**评测协议**决定哪些序列、文献和注释可以从训练集或运行时知识库查到。Swiss-Prot 是许多功能文本的上游，PDB 提供的是结构或结构记录，InterPro 提供的是蛋白家族、位点与结构域，GO 则同时涉及术语体系和具体蛋白的注释来源。这些名字出现在同一篇论文中，承担的角色可以完全不同。

表中每行是一份有明确用途的数据资源。同一论文的训练集和独立测试集分行。元组写任务中的主要对象，检索库、工具轨迹、真值和模型生成解释可以由不同来源构成。数量以指定版本的论文或作者发布页为准。具体版本的数据格式或样本总量无法核验时，保留不同口径或注明。

### 3.1 表征对齐、静态指令和开放问答

| 数据集 · 提出论文 | 年份 | 事实来源 | 单条样本 | 构建目的 | 规模 |
| --- | ---: | --- | --- | --- | --- |
| **ProteinKG25** · [OntoProtein](https://zjunlp.github.io/project/ProteinKG25/) | 2022 | UniProt 蛋白序列、蛋白—GO 注释和 GO 本体。 | `(蛋白或GO, 关系, GO)`，另有蛋白序列及 GO 描述。 | 图谱增强预训练，联合表示关系、序列和文本。 | **4,990,097 条三元组 / 612,483 个实体**。ProtT3/RAPM 的描述子集另有规模。 |
| **ProtDescribe** · [ProtST](https://proceedings.mlr.press/v202/xu23t.html) | 2023 | Swiss-Prot 的名称、功能、亚细胞定位、相似性字段。 | `(序列, 属性描述)` | 把生物文本引入 PLM 的对齐和联合建模。 | ProtST 原版 **553,052 对**。OPUS-PLLM 文中所用版本 **546,026 对**。 |
| **Mol-Instructions 蛋白部分** · [Mol-Instructions](https://proceedings.iclr.cc/paper_files/paper/2024/hash/d346d91999074dd8d6073d4c3b13733b-Abstract-Conference.html) | 2024 | UniProtKB，功能理解主要来自 Swiss-Prot；不同子任务的来源与规模不同。 | `(指令, 输入, 答案)`；理解子任务以序列为输入、注释文本为答案。 | 将数据库字段转为多种可训练指令。 | **约 50.5 万条蛋白指令**，含理解和设计。 |
| **Prot2Text 序列—结构—功能配对** · [Prot2Text](https://ojs.aaai.org/index.php/AAAI/article/download/28948/29802) | 2024 | Swiss-Prot 2022_04 功能文本，AlphaFoldDB 预测结构。 | `(序列, AlphaFold结构, 功能描述)` | 评估序列和结构如何共同支持自由文本功能生成。 | **256,690 条去重蛋白记录**。 |
| **OPI** · [InstructProtein](https://aclanthology.org/2024.acl-long.62/) | 2024 | 蛋白注释以及关联 GO 与本体知识。 | `(指令, 蛋白序列或文本输入, 文本或序列输出)` | 以知识图谱组织双向指令，缓解注释分布不均与指令不足。 | **约 178 万条指令**，见 ProtSynGen 对照统计。 |
| **InterPT** · [ProtLLM](https://aclanthology.org/2024.acl-long.484/) | 2024 | PubMed、UniProt、STRING、Mol-Instructions。 | 交错的 `(文本片段, 蛋白引用/序列, …)`；部分是注释或指令对。 | 训练模型把多条蛋白与多段自然语言放在同一上下文中。 | 论文表 1 分项为 **165,206 / 64,634 / 25,682 / 173,973**，依次对应四个来源。 |
| **PDB-QA** · ProteinChat，见 [ProtT3 数据说明](https://aclanthology.org/2024.acl-long.324.pdf) | 2023 公开，2024 被 ProtT3 复用 | PDB 结构条目和记录字段。 | `(蛋白输入, 问题, 答案)`；问题可以问组装体、结合分子或关键词。 | 结构条目问答与蛋白多模态基线。 | ProtSynGen 的对照统计约 **336 万条**；ProtT3 使用的训练、验证与测试规模按其表 3。 |
| **UniProtQA** · [BioMedGPT](https://doi.org/10.1109/JBHI.2024.3505955) | 2024 在线 / 2026 卷期 | UniProt 的结构化蛋白注释。 | `(序列, 模板问题, 注释答案)` | 建立可直接用于蛋白 QA SFT 的功能、定位等数据；后来被 PFUA 用于评测。 | **约 151 万 QA**，见 ProtSynGen 对照统计。 |
| **Pika-DS** · [Pika / PQA](https://arxiv.org/abs/2402.13653) | 2024 | 蛋白属性及注释标签，主要以 UniProt 注释作为问答生成依据。 | `(蛋白序列, 问题, 答案)`，构造时使用生化属性标签。 | 生成更自然的问答，并处理同源偏差、检验答案生化内容。 | **约 171 万条**，见 ProtSynGen 对照统计。 |
| **Protein2Text 文献问答** · [Protein2Text](https://pmc.ncbi.nlm.nih.gov/articles/PMC12281053/#T10) | 2025 | 与蛋白关联的文献记录、蛋白标识与序列，表 10 报告 PMC 文献标识。 | `(序列, 问题, 答案)`，可追溯到蛋白及文献。 | 让开放问答包含文献细节，按蛋白切分。 | 微调 **209,847 QA / 5,556 序列**，常规测试 **38,585 QA / 1,044 序列**，另有预训练和零样本子集。 |
| **Evolla 蛋白问答语料** · [Evolla](https://github.com/westlake-repl/Evolla) | 2025 / 2026 | Swiss-Prot 2023_03 信息单元；经 ProTrek 检索迁移到 TrEMBL50 代表序列。 | `(蛋白输入, 问题, 答案)` | 将人工整理的事实和迁移后的注释转成大规模指令，对同一蛋白覆盖多问法。 | v4 口径约 **5.46 亿三元组**，约 **4,180 万个蛋白**。 |
| **OPUS-InstructionCorpus** · [OPUS-PLLM](https://doi.org/10.1186/s13059-026-04109-8) | 2026 | Swiss-Prot 2022_01 注释；EC 使用 CLEAN 划分；定位按 DeepLoc 标签规则归并。 | `(指令, 序列, 回答)` | 将六类注释统一到可生成的多任务格式。 | **211 万条**，六类主题。 |
| **OPUS-InstructionCorpus-Evol** · [OPUS-PLLM](https://doi.org/10.1186/s13059-026-04109-8) | 2026 | 继承 OPUS 核心事实，以 GLM4-Plus 生成更开放的训练任务。 | `(指令或对话, 序列, 回答)`，部分为带选项的 MCQA。 | 扩展常规预测任务以外的对话和选择题。 | **375 万条**，其中新增约 **164 万条** Chat 形式样本。 |
| **ProtSynGen-SFT** · [ProtSynGen](https://aclanthology.org/2026.findings-emnlp.826.pdf) | 2026 | Swiss-Prot 注释、相关 PubMed 摘要、整合后的蛋白知识图谱。 | `(蛋白条目, 问题, 答案, 推理层级)`。 | 从结构化证据分层采样，扩大题型和推理范围，做事实审核。 | **516 万条 QA / 483,954 条蛋白序列**。实验还用 **106K** 训练子集。 |

### 3.2 推理说明、交互轨迹和策略训练

| 数据集 · 提出论文 | 年份 | 事实来源 | 单条样本 | 构建目的 | 规模 |
| --- | ---: | --- | --- | --- | --- |
| **ProteinLMDataset-Reason** · [同名论文](https://www.nature.com/articles/s41597-026-08175-2) | 2026 | Swiss-Prot 的注释；解释由模型生成，并对照来源进行过滤。 | `(序列/蛋白记录, 问题, 参考答案, 解释)` | 让 SFT 和评测同时覆盖功能答案与可读解释。 | **1,932,728 条候选 → 14,044 条保留**，其中 **700 条**用于独立评测。 |
| **BioReason-Pro 合成推理数据** · [BioReason-Pro](https://www.biorxiv.org/content/10.64898/2026.03.19.712954v2.full) | 2026 | UniProt 的实验 GO，另结合 InterPro、STRING、PDB 等背景。GPT-5 合成说明。 | `(蛋白输入, 生物背景, 推理说明, 功能结论/GO)` | 对序列和背景做功能推理监督，同时以 GO 提供可程序评分的目标。 | 事实语料 **133,492 个蛋白 / 3,135 个物种**，报告 **逾 13 万条**合成推理。 |
| **BioReason-Pro 2 SFT corpus** · [官方模型卡](https://huggingface.co/nvidia/BioReason-Pro-2-9B-SFT) | 2026 | GO 2023-01-01、UniProtKB 2026_02；Kimi K3 生成推理。 | `(蛋白输入, 生物背景, 合成推理, 功能答案)` | 扩大功能推理监督。公开模型卡提供来源和口径，teacher 轨迹未公开。 | **278,800 个蛋白记录**，**272,688 条 SFT 轨迹**，**6,112 个测试蛋白**。 |
| **文本推理冷启动数据** · [PFUA](https://aclanthology.org/2026.acl-long.592.pdf) | 2026 | 蛋白问答参考与 Kimi 生成的推理示范，见原文训练章节及附录。 | `(序列, 问题, 文本推理, 答案)` | 冷启动文本推理模型，为检验纯文本 RL 的价值提供训练条件。 | **约 2,000 条**。与在线 PFUA 执行时的工具观察分开看。 |
| **Closed-loop SFT demonstrations** · [ProtAgent](https://arxiv.org/abs/2610.33746) | 2026 | 人工整理的动作与证据示范，以及同一工具环境中的 DeepSeek-V3.2 rollout。 | `(序列, 问题, 动作/观察序列, 答案)` | 学习接口与证据用法，供后续真实工具环境的 on-policy RL 使用。 | **987 训练 + 64 验证条轨迹**；RL 报告 **780 个蛋白**的训练池。 |
| **ProtRLSearch 多轮训练样本** · [ProtRLSearch](https://arxiv.org/abs/2603.01464) | 2026 | 蛋白数据库和文献；包含搜索结果、标准答案与参考搜索信息。 | `(序列, 问题, 搜索计划/结果, 推理, 答案)` | 训练和评分多轮搜索、关键词提取、工具选择与最终报告。 | **3,000 条 RL 样本**。 |

### 3.3 泛化与证据评测集

| 数据集 · 提出论文 | 年份 | 事实来源 | 单条样本 | 构建目的 | 规模 |
| --- | ---: | --- | --- | --- | --- |
| **CAFA5** · [竞赛数据](https://www.kaggle.com/competitions/cafa-5-protein-function-prediction) | 2023 | UniProtKB 蛋白序列、GO/GOA 注释；按时点核验新增的有效标签。 | `(序列, 分本体的 GO 标签集合)` | 测量新注释条件下的多标签功能预测，使用时间等待协议。 | **142,246 条训练序列 / 141,864 条待预测序列**，最终仅对满足新增注释条件的蛋白评分。 [FASTA 计数](https://github.com/zongmingchua/cafa5) |
| **Prot-Inst-OOD** · [RAPM](https://aclanthology.org/2025.emnlp-main.1211.pdf) | 2025 | Mol-Instructions 四类理解数据与 Swiss-Prot 描述任务。 | `(序列, 指令, 参考答案, split, metadata)` | 序列簇划分后，将训练侧最近邻已能找回同标签的测试项移回训练侧，降低直接答案转移。 | 表 10 合计 **299,029 条**，训练 **284,526**，测试 **14,503**。 |
| **Swiss2024-MCQA** · [OPUS-PLLM](https://doi.org/10.1186/s13059-026-04109-8) | 2026 | Swiss2024 系列测试数据和原有功能注释，经 GLM4-Plus 构造问题。 | `(序列, 题目, 四个选项, 正确选项)` | 统一可客观判分的多任务格式。 | **1,684 道选择题**。 |
| **LiveProtQA** · [ProtSynGen](https://aclanthology.org/2026.findings-emnlp.826.pdf) | 2026 | 后续 Swiss-Prot 快照及对应公开文献；处理序列和 PMID 重叠。 | `(蛋白输入, 开放问题, 参考答案)` | 按时间切分检验开放蛋白问答，关注与训练事实的重叠。 | **1,800 道问题 / 935 条蛋白序列**。 |
| **ExpertProtQA** · [ProtSynGen](https://aclanthology.org/2026.findings-emnlp.826.pdf) | 2026 | 蛋白事实及文献，专家参与编审。 | `(蛋白输入, 专家编审问题, 参考答案)` | 检查真实开放问题的解释与知识组合能力。 | **118 道问题 / 99 个蛋白**。 |
| **ProteinLMBench-Reason** · [ProteinLMDataset-Reason](https://www.nature.com/articles/s41597-026-08175-2) | 2026 | Swiss-Prot 事实及经筛选的问答。 | `(蛋白输入, 问题, 参考答案, 解释)` | 从保留数据划出固定评测口径。 | **700 QA**，已计入 14,044 条保留样本。 |
| **OOD-100 / OOD-1000** · [ProtAgent](https://arxiv.org/abs/2610.33746) | 2026 | Mol-Instructions 对应注释，另含 DisProt 与 SignalP 5.0 生成参考；五类任务。 | `(序列, 任务问题, 参考注释)`；运行时生成工具轨迹。 | 对齐工具接口、预算、评分并做开发/测试留出；审计闭环训练池近邻。 | **100 开发 + 1,000 测试**，来源母集 **2,000**；另有独立 PFUA-compatible 协议。 |
| **ProtMCQs** · [ProtRLSearch](https://arxiv.org/abs/2603.01464) | 2026 | 蛋白记录及研究文献，含序列约束和有近似证据的备选项。 | `(序列, 问题, 选项, 正确项)` | 比较蛋白输入与检索证据在不同难度的选择题上的作用。 | **3,000 题**，三档难度。 |
| **ProteinArena** · [AMix-2](https://arxiv.org/abs/2605.30963) | 2026 | 理解部分来自较新 Swiss-Prot 条目，分类任务带 EC/CATH 标签。 | `(序列, 问题或分类任务, 参考答案)`；不同子任务另有格式。 | 时间和同源切分，检验模型自身的蛋白理解。 | **General Protein QA 481 条、16 类**，另有分类和设计分轨。 |
| **PROBE** · [PROBE](https://doi.org/10.1186/s12859-026-06697-5) | 2026 | Swiss-Prot 功能文本、实验支持 GO 注释和 GO 术语。 | `(蛋白条目/功能文本, GO分支, 参考GO集合)` | 衡量通用 LLM 的文字到 GO 能力、格式影响和注释错误。 | **1,000 个蛋白**；重复提示与模型产生的 **150,000 条响应**是预测记录。 |
| **Protein-Set Annotation** · [Protein-Set Annotation Benchmark](https://www.biorxiv.org/content/10.64898/2026.04.18.719404v1) | 2026 | 同源基因组群，附 Swiss-Prot 命中、结构域、拓扑与分泌预测。 | `(正交组及多序列, 固定证据包, 专家审计的注释)` | 测试蛋白组级证据综合和重复运行一致性。 | **73 个正交组 / 1,705 条序列**；论文对同一任务比较 **9 次运行**。 |
| **BioAgent Bench** · [BioAgent Bench](https://proceedings.mlr.press/v306/fa26a.html) | 2026 | 人工选定的真实生信任务、公开样本和参考计算产物。 | `(任务指令, 输入文件, 参考产物, 验证规则)` | 评估端到端任务、执行稳健性和对输入扰动的响应。 | **10 个核心工作流任务**；扰动与重复执行另计。 |
| **BixBench** · [BixBench](https://arxiv.org/abs/2503.00096) | 2025 | 公开可执行的真实计算生物学分析案例。 | `(分析案例及输入文件, 问题, 参考答案)` | 衡量解释数据和做多步计算分析的能力。 | 仓库收录版本：**205 问 / 61 个分析案例**。 |

### 这张地图如何收束到我们的问题

如果要先为现有功能预测实验挑三种对照，可以分别选 **OPUS-PLLM 或 Prot2Text-V2 的序列到功能文本、RAPM 或 CoKE 的固定证据流程、PFUA 或 ProtAgent 的闭环取证**。三者依次回答蛋白表征能提供多少信息、专业工具证据能加多少、根据已见证据决定下一步能再增加多少。后两个问题最好固定基础模型、数据库快照和证据预算。否则最终得分很难归因到检索、推理或策略。

数据上，**Prot-Inst-OOD 回答能否绕开直接转移答案，LiveProtQA 回答跨时间的数据质量，ProtAgent OOD 测试回答固定工具协议下能否完成注释**。这三者的候选库、参考答案和指标不同。做新实验时，先写清哪部分信息可以随工具调用进入模型，再分别报最终功能质量与取证过程。这样才能判断改进来自更好的蛋白表示、更好的证据，还是更好的多轮决策。

### 仓库核验与版本说明

本稿生成时公开 `main` 指向 [10577c0](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/commit/10577c0ab5dda76a67a25f48d69cbef7c1799978)。GitHub 页面、远端分支和目录索引均返回 [`ours/`](https://github.com/Arksuzuran/Protein-LLM-Paper-Reading/tree/main/ours) 下的 Adapter、ProtSynGen、OPUS-PLLM 三个 PDF。个人 Markdown 笔记在本次可见版本中尚未出现。已读与排序依据来自此前的论文讨论，未把各目录下 Codex 编写的 README 认作个人笔记。OPUS-PLLM 的 PDF 文件名沿用旧名，但文件正文对应 **Genome Biology 2026** 的正式论文。
