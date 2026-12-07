# LLM Agent Based Protein Function Prediction

## 0. 论文基本信息与研究定位

KAUST 的 Fernando Zhapa-Camacho、Olga Mashkova、Robert Hoehndorf 和 Maxat Kulmanov 在 PSB 2026 报告用 agent 调整已生成的 GO 分数。输入为蛋白和初始候选，产物是修订分数及理由。骨干为 GPT-4.1 nano 或 Gemini-Flash 2.0，框架为 CAMEL-AI。

| 项目 | 内容 |
|---|---|
| 任务 | GO 多标签打分与证据解释 |
| 训练模块 | 监督 MLP；在线 LLM 用于推理 |
| 运行框架 | CAMEL-AI |
| 数据和证据 | Swiss-Prot、PubMed、InterPro、GO |

## 1. Background & Problem

GO 是功能本体，MF 描述分子活性，BP 描述参与过程，CC 描述所在位置，同一蛋白可以有多个标签。机器学习任务为序列到带分数的标签集合，参考是后来 Swiss-Prot 补录的 GO。传统预测器擅长初筛，常缺少能解释分数的文献和约束信息。

## 2. Core Idea & Contribution

贡献是把语言模型放在已有预测之后复核，使专用分数与文献、本体、域证据共享同一决策状态。MLP、DIAMOND 和各数据库属于已有组件；分阶段更新和时间切分的综合对照是本文特色。

## 3. Method

### 数据流（§2.1–2.3）

序列 → ESM 表征和 MLP 分类；序列 → DIAMOND 同源分；合并分数 → 候选 GO。UniProt 元数据和关联 PubMed 摘要先进入上下文，InterPro、GO 定义和本体限制可由 agent 查询。程序构造候选及更新接口，模型选择查哪条证据并决定是否写回调整。例如预测器给某候选高分，agent 获取物种限制后可压低不符合当前证据的候选。训练发生在上游 MLP；语言模型做推理期复核。

| 来源 | 用途 |
|---|---|
| Swiss-Prot 时间快照 | 训练和之后的参考标签 |
| ESM、DIAMOND | 初始分类分及同源支持 |
| PubMed、UniProt | 预取上下文 |
| InterPro、GO | 域定位和术语约束查询 |

**代码核对** [23325937](https://github.com/bio-ontology-research-group/go-agent/tree/233259370c8e31ad188a98f3da5790682a9f27ed) 下的 agents/coordinator_protein_centric.py 有按蛋白处理和生成 agent 的入口。执行训练或线上 API 未复跑。

### 两阶段更新约束（§2.3，PDF 6）

第一阶段浏览初始分至少 .1 的候选，同时看同源证据和训练频次。论文将频次低于 200 的罕见候选作为值得特别复核的情形，并提示模型检查域覆盖和资料冲突。第二阶段根据已做分析写回分数，单次修订幅度上限是 .2，论文通过有限随机搜索确定；输出包括现分、建议分及理由。这意味着系统过往候选仍决定主要搜索空间，并将改动幅度限制在人为规则里。

比如甲、乙两术语初始 .62/.59。查到较可靠证据后，如果甲减 .10、乙加 .05，名次会互换，而有的阈值下两者仍会同时保留。这是帮助理解排名与 Fmax 不同的**示意计算**，不是论文真实预测。

## 4. Experiments

Swiss-Prot v2023_05、v2024_06、v2025_03 用于训练、验证和测试，表 1 的 MF 子集分别 45,365、801、407。Fmax 取最佳阈值的精召调和均值。Smin 按 GO 的信息量处罚错加和漏加。AUPR 和 AUC 更侧重排名。

| 表 2，PDF 8，均按 MF/BP/CC | Fmax ↑ | Smin ↓ | AUPR ↑ | AUC ↑ |
|---|---|---|---|---|
| DIAMOND | .699/.452/.689 | 6.262/25.907/6.488 | .568/.320/.492 | .877/.727/.826 |
| DeepGOPlus | .695/.454/.719 | 6.313/25.873/6.456 | .688/.382/.746 | .931/.833/.906 |
| MLP | .642/.414/.693 | 7.364/27.440/7.530 | .642/.354/.723 | .957/.868/.936 |
| MLP+DS | .706/.463/.718 | 6.177/25.495/6.365 | .712/.402/.755 | .964/.874/.949 |
| GPT-4.1 nano | .709/.462/.722 | 6.132/25.515/6.332 | .704/.400/.748 | .964/.874/.949 |
| Gemini-Flash 2.0 | .718/.460/.737 | 5.935/25.381/6.190 | .695/.386/.728 | .945/.867/.946 |

原表另有频率、SPROF-GO、DeepGraphGO。Gemini 对 MLP+DS 的 Fmax 变化为 +1.2、−0.3、+1.9 个百分点，AUPR 与 AUC 三列全部下降，Smin 三列全部改善。表 3 报告五次运行，Gemini CC Fmax 为 .737 ± .005。表 4 拿掉元数据或摘要后，有些分支变差，有的指标持平或改善，收益依赖模型与本体。

## 5. Limitations & Critical Analysis

后处理收益在阈值和排序上方向不同。时间切分保护监督标签的日期，评测用的文章和工具库还应做独立日期审计。论文缺少给同样证据一次性调分的匹配对照；生成的理由也需要生物学证据核查。

## 6. Research Insights & Potential Extensions

研究设想：固定 MLP+DS，设原分数、纯校准、相同资料单轮调分和交互调分四组，比较排序、阈值迁移及邻近错误术语的校正。

## 7. 综合评价与后续阅读重点

优先复现表 2 的分数实验与表 4 的资料消融。若要研究在线策略优化，将此篇作为固定上游预测的系统对照，另读 A3。

### 文献版本与原文

PSB 2026 论文集。[本地 PDF](<LLM Agent Based Protein Function Prediction.pdf>)（12 页） [论文来源](https://psb.stanford.edu/psb-online/proceedings/psb26/zhapa-camacho.pdf)。
