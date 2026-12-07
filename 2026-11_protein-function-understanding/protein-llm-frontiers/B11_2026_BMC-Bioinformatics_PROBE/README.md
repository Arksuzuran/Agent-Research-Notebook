# PROBE: a multi-organism benchmark for evaluating general-purpose large language models on Gene Ontology protein function annotation

## 0. 论文基本信息与研究定位

Kallol Naha 和 Hasan Jamil（University of Idaho）的 PROBE 收录于 BMC Bioinformatics 2026，本地 PDF 为 Article in Press。它测通用 LLM 能否把已知功能文字映射到 GO，切分开“读懂说明”与“选对术语”。

| 项目 | 内容 |
|---|---|
| 模型或系统 | Mistral Large、Llama 等 |
| 方法定位 | 静态 GO 标签评测 |
| 数据与任务 | 五物种 Swiss-Prot，1,000 蛋白 |

## 1. Background & Problem

任务是 $d\to\{g_1,\ldots,g_k\}$。$d$ 是功能描述，参考 GO 术语限实验证据。比如“与金属离子结合”可对应多个宽窄不一的术语，同义、上下位和错误本体需要分开计。直接输出正确概念仍可能发生 ID 错误。

## 2. Core Idea & Contribution

贡献是实验注释过滤、多物种提示对照和未匹配结果复核。通用模型、频率基线及 GO 相似度都为已有技术。

## 3. Method

Swiss-Prot 选择五个物种共 1,000 个蛋白。每个模型按三类 GO、五种提示查询，共 150,000 次请求。常见格式给功能说明，实验也检查不同条件；P5 给候选术语让模型选择。解析器抽取 GO ID 后检查精确结果，也做语义匹配和时间回查。无新增训练。

**代码核对** [87394c2e](https://github.com/utpoln/PROBE/tree/87394c2edd5a67b1d8036169adf92080e6fe70f7) 下 scripts/evaluation.py 提供参考集合构建、解析、计算和聚合；closed_source_eval.py 提供 P5 构造和闭源模型评估入口。闭源子集与主实验分别报告。

## 4. Experiments

| 表 4–5（PDF 9），macro F1 | 数值 |
|---|---:|
| Mistral Large 123B | .093 |
| Llama 3.3 70B | .092 |
| Most frequent-5 | .062 |
| Gemma3 12B | .032 |
| 随机 GO | .000 |

最前两名的配对显著性不足（$p=.511$），高频基线胜过四种模型。P5 把未匹配比例相对开放提示降低 33.5 个百分点。模型预测的语义相似度为随机的约 2.1–2.6 倍。对未匹配结果的后续快照复核仅新增极少支持，原文报告 1.25%。这是不同层级的局部相近和精确标签。候选提示改变任务输入，应把候选召回率与选择准确率一起计。

## 5. Limitations & Critical Analysis

参考只含已确认标签，未匹配包含预测错误及知识库未完善两种情况；时间回查缓解但不消除。五个物种的差异难单独归因。该任务的参考信息已经以描述提供，因此不能用来断言从序列推断的能力。

## 6. Research Insights & Potential Extensions

可把完整候选、低召回候选和无候选三组独立控制，另报告生物领域错误和纯术语规范化错误。利用可执行 GO 图查询时，以同一候选集为更公平的静态基线。

## 7. 综合评价与后续阅读重点

可复用的主要是 GO 映射评测和候选提示控制。定位 Tables 3–5、未匹配与语义相似度分析。

### 文献版本与原文

BMC Bioinformatics 2026，已录用早期公开稿。[本地 PDF](<PROBE： a multi-organism benchmark for evaluating general-purpose large language models on Gene Ontology protein function annotation.pdf>)（27 页） [论文来源](https://link.springer.com/article/10.1186/s12859-026-06697-5)。

[出版方早期稿 PDF](https://link.springer.com/content/pdf/10.1186/s12859-026-06697-5_reference.pdf) · [作者仓库](https://github.com/utpoln/PROBE)
