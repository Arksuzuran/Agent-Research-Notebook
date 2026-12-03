# When Do Biological Reasoning Models Use Their Biological Inputs?

## 0. 论文基本信息与研究定位

Ada Fang、Nikitha Thoduguli 等（Harvard、MIT）的 2026 arXiv 论文提出 BioMiRAGE，诊断带生物输入的语言模型是否依赖序列或表征。它评估已有模型，并研究额外监督能否改变输入依赖。

| 项目 | 内容 |
|---|---|
| 模型或系统 | BioReason、BioReason-Pro、Prot2Text-V2 等 |
| 方法定位 | 模态反事实评测 |
| 数据与任务 | 六模型及各自任务数据 |

## 1. Background & Problem

设模型读取同一问题和多条证据。一个模型给出准确答案，可能只用了文本，也可能融合了序列。研究希望分别度量是否改变预测、是否改善得分，以及在证据矛盾时更偏向谁。示意：蛋白表示与文中候选功能互相冲突时，想知道模型的结论是否跟随换入的表示。

## 2. Core Idea & Contribution

贡献是受控输入干预和对六种生物模型的诊断。序列扰动、线性 probe 与证据交换本身是常见思想，本文将它们用于 DNA、蛋白和单细胞表征，并区分可解码信息与生成模型实际使用。

## 3. Method

固定问题 $q$ 和其他输入 $Z_{-i}$，比较真实 $Z_i$ 与扰动后的 $Z'_i$。可交换样本之间的表征，也可去掉强文字字段。记录答案变化量、任务分差、互相冲突时跟随哪边。训练线性预测器测试给定向量是否含目标信号，若 probe 可读而 LLM 不随之改答，则问题可能位于模态连接或融合决策。另有辅助监督让模型显式读取内容，测它是否提高下游依赖。具体评测对象与检查点见表 1。

**代码核对**（公开树 467d7d08）。input_use/models 中有候选打分和 BioReason 运行入口；experiments/auxiliary_supervision/evaluate_generation.py 有 perturb 与答案提取函数。代码区分预测候选评分与生成干预。 [版本源码](https://github.com/mims-harvard/bio-mirage/tree/467d7d081fd1c97f03639241e8b089814d7d8518)

## 4. Experiments

| §4.1（PDF 5 及后续） | 观察 |
|---|---|
| BioReason 打乱 DNA | 准确率 .847 → .847；101/1,449 条答案改变 |
| BioReason 文本冲突 | 97.9% 的输出跟随文本 |
| BioReason-Pro 文本冲突 | 99.7% 的输出跟随文本 |
| ChatNT splice donor 扰动 | 准确率 .988 → .502 |
| Prot2Text-V2 等 | 分子表征对任务结果有可见贡献 |

准确率不变仍有 7.0% 答案改变，说明要同时报告敏感性和净收益。作者对 BioReason 的 42 个检查点进行比较，整体准确率增长与分子模态贡献并不总同步。辅助训练及生成文本的证据检查见后续 RQ；单纯看解释是否表达分子特性，无法判断最终结论是否受它影响。

Fig. 3 的 BioReason-Pro 冲突中，99.7% 指跟随 GO-GPT 候选；具有实验 GO NOT 注释的子组有 106 对冲突，98.1% 跟随 GO-GPT 与 InterPro 来源。Prot2Text-V2 在交换蛋白名且固定物种时，97.0% 反而跟随序列。对两篇功能模型做相同类型的干预后，仍可能出现截然不同的依赖。Fig. 4 的线性 probe 将“信号可解码”和“生成模型实际使用”分开；例如 BioReason 的相关子集中原始 Evo2 和投影后的精度 0.736、0.735，文字对照为 0.708。

## 5. Limitations & Critical Analysis

反事实冲突是一种人为分布，不能推出现实中二者出错比例。文字有时是准确且应优先使用的强证据。表征的可读性取决于 probe 任务，复杂非线性知识还可能被低估。

## 6. Research Insights & Potential Extensions

可做蛋白问题的配对评测，每对仅改变有实验解释的一项序列证据，同时保持问题措辞稳定。加入“文字证据可靠”和“应当核验文字”的条件，评测何时应该依据哪种来源。

## 7. 综合评价与后续阅读重点

把它与 BioReason-Pro、CoKE 及 PFUA 一起读，尤其是表 1 和四个 RQ。最值得复用的是固定其他信号后做反事实及过程评价。

### 文献版本与原文

arXiv 2026 预印本。[本地 PDF](<When Do Biological Reasoning Models Use Their Biological Inputs？.pdf>)（29 页） [论文来源](https://arxiv.org/abs/2610.00898)。
