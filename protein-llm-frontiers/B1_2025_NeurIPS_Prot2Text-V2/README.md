# Prot2Text-V2: Protein Function Prediction with Multimodal Contrastive Alignment

## 0. 论文基本信息与研究定位

Xiao Fei 等（École Polytechnique、MBZUAI 等）的 NeurIPS 2025 论文将氨基酸序列转换为自然语言功能描述。主要比较在相同生成架构中，先对齐两种模态是否比直接训练回答更有效。

| 项目 | 内容 |
|---|---|
| 模型或系统 | ESM-3B、Llama-3.1-8B |
| 方法定位 | 对比对齐及生成 SFT |
| 数据与任务 | Swiss-Prot/Prot2Text |

## 1. Background & Problem

输入是序列 $s$，参考 $y$ 是 Swiss-Prot 人工功能说明；训练要最大化正确描述的条件概率。示意输出可以同时解释蛋白参与的反应和作用环境。开放文本自由度高，同一功能会有多种写法。直接让 LLM 从投影向量生成时，词面相似可能掩盖跨模态对齐失败。

## 2. Core Idea & Contribution

H-SCALE 将 ESM 的位置级表征先做整条序列的均值和标准差汇总，再学习与功能文字对齐。均值表征常见信号，标准差反映不同位置的变化。创新是具体的跨模态训练设计；ESM、Llama、LoRA 和对比学习本身均有先例。

## 3. Method

### 数据流与目标（§3、Fig. 2、Appendix B）

序列 → ESM-3B 表征 → 投影和均值/标准差池化 → 和对应描述对比 → 对齐向量与指令 → Llama-3.1-8B-Instruct 生成文本。对比损失使批次中的正确蛋白和文本更接近，并拉远同批错配。直观示意为 $-\log(\exp(s_+/\tau)/\sum_j\exp(s_j/\tau))$，$s$ 是配对相似度，温度 $\tau$ 控制的是真假配对差距多大才足以分开。

对齐之后做 LoRA 指令微调，语言模型学习按前缀预测正确后续 token。训练以约 25 万条 Swiss-Prot 人工说明为监督，不需要外部工具观察。主配置推理只给序列；加入蛋白名称是附录另一个信息设置。

本地主表同页的实现段报告 256,690 个有对应描述及 AlphaFold 结构的蛋白，主模型以序列编码为输入，结构还用于对照。对比学习 12 epochs，SFT 24 epochs。作者报告 LoRA 在 ESM 与 Llama 的 self-attention，rank 32、alpha 64。只把投影器视为唯一可训练部分会遗漏该实现。余弦学习率从 0.0002 衰减，细节见 PDF 7。

**代码核对**（公开树 0d75d464）。已核对 models 中 ESM2–Llama 及 ESM2–RGCN–Llama 的配置入口；仓库另含 scripts/train_contrast.py 与 benchmark.py。这里核对的是配置与入口，尚未用训练运行解释论文主表的数值差异。 [版本源码](https://github.com/ColinFX/Prot2Text-V2/tree/0d75d4642bd3d2aae1cce4c371635407598880a9)

## 4. Experiments

| 主表实际印刷值（表 1，PDF 7，选列） | BLEU-4 | ROUGE-L | BioBERT | GPT |
|---|---:|---:|---:|---:|
| Claude-3.5-Sonnet 1-shot | 1.54 | 12.14 | 71.79 | — |
| Prot2Text | 32.45 | 48.33 | 84.26 | 56.95 |
| RGCNxESM2LLaMA | 31.84 | 48.98 | 84.75 | 58.48 |
| V2 无 H-SCALE | 38.98 | 52.90 | 85.58 | 60.93 |
| V2 有 H-SCALE | 43.34 | 55.39 | 86.81 | 64.58 |

主表略去其他弱基线与额外变体。正文 §4.2 的部分数值（如 ROUGE-L 59.66）和表 1 不一致，附录表 5 又有单独的对齐消融，请勿混作同一行。相同 V2 框架下表 1 的 ROUGE-L 增加 2.49 点。表 2 在 ProtT3 原始划分对照，表 3–4 按 BLAST bitscore 分桶；最低一档 BLEU-4 为 11.89（V2）、6.58（Prot2Text）、6.19（ProtT3），绝对分依然不高。

## 5. Limitations & Critical Analysis

作者指出缺少湿实验验证。低相似切分也不能推断预训练不见过相关蛋白。相似度指标看措辞和语义，难区分一般性描述与某个错误的生化断言。数值有文字和表格冲突，记录实验时应先指定来源。

## 6. Research Insights & Potential Extensions

可在固定训练和 LLM 下比较只做对比、只做生成、组合方案，并增设随机调换序列与摘要的对照。功能主张级命中率、过度泛化错误率及低同源分桶能说明增益落在哪里。

## 7. 综合评价与后续阅读重点

适合做序列到开放描述的静态对照。定位 §3、表 1、按同源分层的表 3–4 与附录对齐消融。

### 文献版本与原文

NeurIPS 2025 主会。[本地 PDF](<Prot2Text-V2： Protein Function Prediction with Multimodal Contrastive Alignment.pdf>)（28 页） [论文来源](https://proceedings.neurips.cc/paper_files/paper/2025/hash/25a3e5c979a5507fd534360ab04f72bd-Abstract-Conference.html)。
