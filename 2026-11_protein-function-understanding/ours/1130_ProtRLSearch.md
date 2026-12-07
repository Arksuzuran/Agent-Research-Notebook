# **ProtRLSearch：A Multi-Round Multimodal Protein Search Agent with Large Language Models Trained via Reinforcement Learning**

> - 论文时间：2026 年 3 月 2 日（arXiv v1）
> - 研究团队：中国科学院大学、中国科学院信息工程研究所等
> - 基座模型：Qwen3-8B
> - 论文链接：[arXiv:2603.01464](https://arxiv.org/abs/2603.01464?utm_source=chatgpt.com)
> - 研究方向：Multimodal Protein LLM + Agentic RL + Data Synthesis
> - 基于强化学习的多轮多模态蛋白质检索 Agent

多模态架构 + Agent，很有趣，但是 Method 细节严重不足，特别是数据合成部分，此外实验部分竟然只有选择题，而且部分数据集甚至没有蛋白质序列，很奇怪。



## Background

（1）传统多模态 Protein LLM 缺乏动态获取外部知识的能力。

（2）现有多轮搜索 Agent 主要依赖自然语言，无法直接利用蛋白质序列的深层表征指导搜索决策。

（3）现有 Agentic RL 主要依赖最终答案 Reward，缺乏对中间搜索行为的监督。



## Method

![image-20261201002947690](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261201002947690.png)

### 多模态模型架构

借鉴 ProtLLM，使用冻结的蛋白质 Encoder（如 ESM-2）提取蛋白质表征，通过可学习的 Linear Projector 将其映射至 Qwen3-8B 的输入空间，与自然语言 token 的 embedding 拼接。

使用 ProtLLM 发布的 InterPT 数据集进行模态对齐，使 LLM 能够理解蛋白质表征。

但没有交代具体的对齐损失、参数训练策略，以及模态对齐与后续 RL 训练之间的完整衔接方式。

### **Agent Harness**

Agent 采用 Planner、Retriever、Executor 三模块组成的多轮搜索范式。

**Planner：** 根据多模态输入提取搜索关键词，并为每个关键词分配工具，形成 DAG Search Plan。

**Retriever：** 执行三个类别的搜索工具，分别为 Web、Literature 和 UniProt。使用 PubMedBERT 向量相似度和 LLM Relevance Score 对检索结果进行排序，保留 Top-3 passages。

**Executor：** 基于检索结果进行 Reasoning，生成阶段性答案，并自主判断是否需要继续搜索。如果证据不足，则生成新的 Query，进入下一轮 Agent 循环。

### Reinforcement Learning

采用 GRPO 进行强化学习，核心设计是四种 Reward 的组合：
$$
 R=0.5R_{\mathrm{Ans}}+ 0.2R_{\mathrm{KW}}+ 0.2R_{\mathrm{Tool}}+ 0.1R_{\mathrm{Fmt}} 
$$


| Reward   | 作用                  | 评价方式                   |
| -------- | --------------------- | -------------------------- |
| Answer   | 最终答案正确性        | LLM-as-a-Judge             |
| Keywords | 第一轮搜索关键词选择  | 与 GT Keywords 匹配        |
| Tool     | 搜索工具选择          | 与 GT Tool Assignment 匹配 |
| Format   | 保证 Agent 输出可解析 | 检查结构化标签             |

其中，Keywords Reward 和 Tool Reward 带有模仿学习的思想，希望通过参考动作引导模型学习合理的搜索策略。

但这种方法也可能惩罚与参考动作不同、实际上同样有效的搜索路径。

此外，论文没有明确介绍多轮 RL Rollout 的具体实现、各轮 Reward 的分配方式，也没有专门评价 Biological Reasoning 正确性的 Reward。

## Data Synthesis

![image-20261201003138020](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261201003138020.png)

一条训练数据包含：

| 字段           | 内容                 |
| -------------- | -------------------- |
| Query          | 自然语言研究问题     |
| Sequence       | 蛋白质序列           |
| DAG            | 参考关键词及工具分配 |
| Search Results | 参考检索结果         |
| Reason         | 参考推理过程         |
| Answer         | Ground Truth Answer  |

训练任务分为四种类型：

| 任务                     | 任务示例                             |
| ------------------------ | ------------------------------------ |
| Variant-to-Phenotype     | 某个蛋白质变异为什么会导致疾病？     |
| Structure-to-Function    | 某个保守基序如何影响蛋白质功能？     |
| Cross-system Mechanism   | 某个蛋白质如何影响多个信号通路？     |
| Cross-species Comparison | 同一蛋白质在不同物种间有何功能差异？ |

作者展示的数据更接近**带有参考搜索计划的静态 RL 任务数据**，而不是完整的多轮 Agent 交互轨迹。

只是使用这个参考计划来计算Reward而已。

> 作者是否使用了 SFT？否则直接RL，模型得学多慢啊

作者没有披露 Teacher Model、合成 Prompt、完整数据样本及轨迹验证方式。

## Experiments

作者另外构建了包含 3,000 道选择题的 ProtMCQs Benchmark，并使用四个数据集进行评测。

| 数据集     | 任务                           |
| ---------- | ------------------------------ |
| BioMedMCQs | 生物医学机制推理，来自前置工作 |
| ProtMCQs   | 多模态蛋白质推理，自建数据集   |
| MedMCQA    | 通用医学知识问答               |
| MedQA      | 医学执照考试及临床推理         |

主要评价指标为 Accuracy，另外统计生成 Token 数量和推理时间。

### **Experiment 1：与其他方法比较**

ProtMCQs 上的实验结果：

| Method           | Level 1  | Level 2  | Level 3  |
| ---------------- | -------- | -------- | -------- |
| Baseline         | 35.7     | 30.5     | 26.1     |
| BioMedSearch     | 61.4     | 57.3     | 48.1     |
| BioReason        | 58.9     | 50.6     | 47.4     |
| Search-R1        | 65.6     | 58.1     | 49.2     |
| ProtLLM          | 72.1     | 62.8     | 59.1     |
| **ProtRLSearch** | **86.9** | **77.4** | **72.5** |

作者认为，多模态蛋白质表征与多轮搜索 Agent 的结合能够显著提升蛋白质推理能力，同时 RL 可以帮助模型减少冗余推理。

### **Experiment 2：消融实验**

作者得出的结论是，蛋白质模态与 RL 训练均能提高模型性能，其中蛋白质模态在复杂蛋白质推理任务中的作用更加明显。

但没有针对模态对齐、四种 Reward、不同搜索工具以及多轮交互本身进行独立消融。

### **Experiment 3：泛化能力**

在通用医学问答任务上，ProtRLSearch 分别取得 MedMCQA 90.4%、MedQA 87.4% 的 Accuracy。

但这两个数据集本身不包含蛋白质序列，作者没有解释多模态模型是如何处理这类纯文本任务的。此外，Baseline 设置也不够充分。

## **Limitations**

**（1）没有充分证明蛋白质模态对于 Agent 决策的作用。**

虽然多模态模型取得了更好的结果，但作者没有证明蛋白质 embedding 究竟改善了 Planner 的搜索决策，还是仅仅改善了 Executor 的最终答案生成。

**（2）RL Reward 的设计存在局限。**

通过匹配固定的参考 Keywords 和 Tools 评价 Agent 行为，可能限制模型探索其他合理路径。作者也没有针对 Biological Reasoning、证据获取质量及多轮搜索的信息增益设计独立 Reward。

**（3）数据合成与 RL 训练的披露程度较低。**

缺乏完整训练样本、Teacher Model、合成 Prompt、多轮 Rollout 实现及 Reward 分配方式等关键细节，难以复现。

**（4）工具系统的设计仍然比较简单。**

主要依赖 UniProt、文献检索和通用网络搜索，缺乏专业的序列及结构分析工具。对于网络检索，作者主要考虑信息相关性，没有充分考虑信息来源的可靠性与科学正确性。

**（5）实验设计不够充分。**

主要使用自建选择题数据集，缺乏完整的 Benchmark 样本、数据泄漏控制说明，以及与传统蛋白质功能预测模型在标准数据集上的比较。



## Conclusion：对我们研究的启示

这篇工作最重要的价值，在于它已经尝试将传统的多模态蛋白质语言模型与 Agentic RL 结合起来。因此，我们后续不能仅仅以这种技术组合本身作为创新点。

但这篇论文仍然留下了几个很值得研究的问题。

**（1）Sequence-aware Agent。** 如何真正让蛋白质多模态表征参与 Agent 的工具选择、搜索规划和生物学推理，并通过受控实验验证其作用。

**（2）Agentic Data Synthesis。** 如何从 Swiss-Prot 等静态事实来源构建能够支持动态交互、多条合理探索路径以及自动验证的 RL 环境，而不仅仅是合成参考答案和参考工具调用。

**（3）Agentic Reward & Evaluation。** 如何评价工具调用所带来的实际信息增益、证据可靠性及 Biological Reasoning 的正确性，而不是简单匹配 Teacher Model 生成的参考行为。

**（4）专业化的 Agent Environment。** 相比通用网络搜索，更值得考虑基于版本固定的蛋白质数据库、专业预测模型和科学文献构建稳定、可复现的 RL 环境。





## 前置：BioMedSearch

**BioMedSearch: A Multi-Source Biomedical Retrieval Framework Based on LLMs**

- 发表会议：IEEE BIBM 2025
- 会议级别：**CCF B 类**
- [论文原文](https://arxiv.org/abs/2510.13926?utm_source=chatgpt.com)
- [正式发表版本 DOI](https://doi.org/10.1109/BIBM66473.2025.11356779?utm_source=chatgpt.com)
- [GitHub 仓库](https://github.com/CyL-ucas/BioMed_Search?utm_source=chatgpt.com)

本质上是一套面向生物医学研究问题的多源 RAG 框架。

从研究思路上看，ProtRLSearch 可以理解为在 BioMedSearch 的检索框架基础上，引入 ProtLLM 的多模态建模思想和 Search-R1 的强化学习搜索思想。







> 我有如下疑问，我不清楚是我没理解好，还是作者压根就没写：
> （1）这篇论文同时结合了多模态大模型以及agent方法，我感觉很新颖，但我似乎没看出来多模态大模型的作用在哪里，以及这个多模态大模型是如何训练的。是先做模态对齐，用Projecter+例如Next Token Prediction的方式，让Qwen认识蛋白质序列，然后在后续 Agent框架下，Prompt里也输入这个蛋白序列本身，并拼接进对齐好的embedding吗？此外，有没有关于模态对齐的消融实验？
> （2）这篇文章的数据合成是如何做的，特别是RL轨迹合成？Teacher Model是谁，具体的合成Prompt是什么？有没有一条数据的完整记录？
> （3）对于一条完整的RL轨迹数据而言，正如“论文 Figure 3 展示了一条以人类 RAB1A 蛋白质为例的训练数据”，作者似乎限制死了模型搜索的关键词，因此你的质疑“对于同一个科学问题，往往存在多条合理的研究路径“我认为是成立的。此外，我注意到模型如果判断答案还不足以得出，那还会返工，即进行多轮交互，但这个Figure 3的示例里似乎只有一轮交互的结果，那么该怎么计算多轮的奖励？
> （4）关于任务分布，请你讲一下这个模型都有哪些任务，输入输出都是什么？
> （5）BioMedMCQs、ProtMCQs，MedMCQA、MedQA这几个数据集的任务是什么？又分布长什么样？请给出样本示例。此外，作者的正确性评价指标似乎主要是Accuracy，但如果这几个数据集的答案是自然语言文本的话，又该如何计算Accuracy？如果答案不是自然语言文本，而是分类标签，那作者又是如何把模型的自然语言输出转化为分类标签的？
> （6）关于作者提供的工具，如果工具检索到了有用的信息，那该怎么处理，以交给Agent？比如说联网可能搜索到很多信息，这些信息里甚至可能都带有html标签这种需要额外格式化处理的东西，那应该经过怎样的处理才能交给Agent干净、凝练的数据？而且有一点值得质疑的是，Uniprot的Swiss数据库里已经有比较干净的结果了，再现场上网搜索，虽然可能网上的信息具有时效性，但这未免也太奇怪了，毕竟噪声实在是太大了，除非有非常可靠的固定信源，或者很强的过滤技术。