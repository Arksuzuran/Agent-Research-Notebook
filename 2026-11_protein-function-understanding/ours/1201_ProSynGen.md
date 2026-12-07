# **ProtSynGen：Knowledge Graph-Guided Open-Ended Data Synthesis for Protein LLMs**

利用已有的生物学事实，大规模合成具有多样性、推理深度和事实可靠性的训练数据。

> SwissProt 真的被用烂了，能否基于它提供的事实，在可靠范围内构造更多数据？

主要是构建了蛋白质知识图谱，然后通过不同层次的图采样，引导 Teacher LLM 生成不同难度的开放式QA 数据，最后用另一个 LLM 进行事实核查与质量筛选。



## Background

现有的蛋白质指令数据仍然是基于固定的事实，即给出一个 SwissProt里的事实标签，针对这个标签，让 Teacher  LLM 生成多样化表述的问题和答案。

其问题一是在于**指令同质化**，二是**推理非多跳，而只是在建立Protein 到 Label 的映射关系**，并不要求模型综合事实进行推理。



## Contribution

利用知识图谱，非 GNN ，就是作为数据库的数据结构

把传统的数据合成从：

**单个蛋白质注释 → QA**

转变为：

**相互关联的生物学事实 → 分层证据采样 → 具有不同推理深度的 QA。**



## Method

![image-20261201225010556](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261201225010556.png) 

### **Stage 1：基础知识图谱构建**

**这一阶段本身没有产生多少新的生物学事实，主要是将已有事实重新组织成更适合数据合成的形式。**

七个核心字段作为节点：

| 字段          | 含义             |
| ------------- | ---------------- |
| Protein       | 蛋白质           |
| Gene Ontology | GO 功能注释      |
| EC Numbers    | 酶学分类         |
| Keywords      | 蛋白质相关关键词 |
| Organism      | 所属物种         |
| Host Organism | 宿主物种         |
| Gene Name     | 基因名称         |

### Stage 2：使用科学文献扩充知识图谱

进一步获取每个蛋白质对应的 UniProt 专家评论，以及 Swiss-Prot 条目中引用的 PubMed 论文摘要。

这里需要注意：作者不是让 LLM 自行搜索整个 PubMed，而是**利用数据库已经建立的文献关联，获取对应蛋白质的文献证据**。

Teacher LLM 接下来执行两个任务。

**New Entity Discovery（新实体发现）**：根据已有知识图谱与文献上下文，提取尚未被知识图谱记录的生物学实体。

**New Relation Discovery（新关系发现）**：发现新实体之间的关系，以及新实体与原有实体之间的关系。

随后进行实体类型检查、连通性检查和实体消歧。消歧使用 SapBERT embedding 的余弦相似度，并对难以确定的实体使用 GLM-4-Flash 进一步匹配。

最终得到扩充后的知识图谱。其中，新关系还会被标记为文献直接支持的关系，或者通过推理得到的关系。**实验已经验证的事实和 LLM 基于事实进行的合理推断，不应该被当作相同强度的监督信号。**

### **Stage 3：Hierarchical Graph Sampling**

#### Level 1：Atomic

从蛋白质中心节点采样**一条一跳关系**，生成关于单一生物学事实的问答。

示例：该蛋白质参与哪一种生物学过程？

#### Level 2：Aggregated

采样包含目标蛋白质的连通子图，**将多个属性或关系组合成一道问题**。

示例：该蛋白质的催化功能与亚细胞定位如何共同支持其生物学作用？

#### Level 3：Complex Reasoning

结合多个实体、关系、文献证据，首先生成具有应用背景的问题，再寻找能够回答问题的推理路径。

##### **Path Finder LLM**

先根据局部知识图谱生成复杂问题，再让 LLM 寻找支撑该问题的推理路径，最终根据推理路径生成答案。

其实就类似我们分步让 codex 干活以维持基本的研究范式（比如提出问题、提出解决方案与做实验、评估结果），通过分步这个操作本身，将推理过程结构化。

**第一个 Prompt：生成复杂问题**

```
Inputs:
- Main protein
- Entities
- Relations
- Literature context

Requirements:
- 问题必须围绕目标蛋白质
- 隐去目标蛋白质的名称
- 问题需要跨实体、关系及文献进行多跳推理
- 模拟真实科研问题
- 不能仅通过复制某个标签回答
- 不得引入缺乏证据的实体或关系

Output:
Complex reasoning questions
```

**第二个 Prompt：寻找推理路径**

```
Inputs:
- Question
- Main protein
- Entities
- Relations
- Literature context

Requirements:
- 构建能够回答问题的推理路径
- 使用知识图谱中实际存在的关系
- 关系编号必须与原始关系列表一致
- 不得凭空添加生物学事实

Output:
- Relationships
- Description
- Implication
```

**第三个 Prompt：生成最终答案**

```
Inputs:
- Question
- Reasoning paths

Requirements:
- 分析问题
- 基于推理路径逐步解释生物学事实
- 说明一个事实如何支持下一个事实
- 最后给出完整答案
- 不得引入证据之外的事实
- 不暴露数据生成过程

Output:
Final answer
```



### **Stage 4：Fact Checking and Quality Audit**

使用 DeepSeek-V3 对每一条生成的 QA 进行审核。

审核模型能够同时看到原始数据库注释、文献上下文、采样子图或推理路径，以及最终生成的 Question 和 Answer。

审核主要检查事实是否得到原始证据支持、答案是否真正回答问题、是否与中间推理路径一致，以及问题是否保持以目标蛋白质为中心且未直接泄露其身份。

只要不满足其中任何一项，就将该 QA 从训练集中移除。

这实际上是一种 **Teacher LLM 生成 + Verifier LLM 筛选** 的数据合成范式。

| 模型        | 作用                      | Temperature |
| ----------- | ------------------------- | ----------- |
| GLM-4-Air   | 文献实体与关系提取        | 0.1         |
| GLM-4-Air   | QA 合成与复杂推理路径生成 | QA 生成 0.7 |
| GLM-4-Flash | 疑难实体消歧              | 未明确报告  |
| DeepSeek-V3 | 事实核查与质量审核        | 0.1         |
| SapBERT     | 实体相似度匹配            | —           |

![image-20261201225648696](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261201225648696.png)



### Model

使用传统的多模态大模型，Projector + Qwen2.5-7B，两阶段对齐。

**使用 ProtSynGen-SFT-106K：包含 106,818 条 QA 和 10,000 种蛋白质的子集。**

| 模块          | Stage 1 模态对齐 | Stage 2 指令微调      |
| ------------- | ---------------- | --------------------- |
| ESM-2 650M    | 冻结             | 冻结                  |
| MLP Projector | 训练             | 训练                  |
| Qwen2.5-7B    | 冻结             | 全参数训练            |
| 数据          | OPI Caption 数据 | 各待比较的 SFT 数据集 |



## Experiments

### **Experiment 1：数据多样性**

**不同数据集的指令唯一率**：不同指令数量 / 总数据数量。

**前五大主题占全部问题的比例**

文本质量

### **Experiment 2：合成的数据是否具有足够高的事实准确率？**

抽取15种蛋白质，由领域专家审核其对应的979条知识图谱边，以及100条生成的 QA

![image-20261201230333789](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261201230333789.png)

**使用通用 LLM 直接进行生物学数据合成的问题：语言上的合理性，不等于生物学上的正确性。**

### **Experiment 3：合成的数据是否能够提升模型性能**

#### **Benchmark 1：LiveProtQA**

以比所有其他参与重训练的 Baseline 都小的数据量，实现了最好的在复杂推理问题表现。

从 Swiss-Prot 的未来版本构造测试数据，以验证模型的时间外推能力。

> 为了避免数据泄漏，做了三层隔离：Swiss-Prot 时间版本隔离、排除365篇与测试集重叠的 PubMed 文献，以及使用 MMseqs2 排除与 ProtSynGen-SFT-106K 训练集序列 identity 达到80%的测试蛋白质。

评价指标不是传统的 ROUGE，而是 **LLM-as-a-Judge**。

> 作者使用 GPT-4o、DeepSeek-R1、Qwen3-235B 三个模型进行1—5分的独立打分，主要评价 Helpfulness 和 Factivity，然后对分数取平均并归一化至0—100。

![image-20261201230849364](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261201230849364.png)

![image-20261201231105295](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261201231105295.png)