# **Rethinking Text-based Protein Understanding: Retrieval or LLM?**

> **发表情况：EMNLP 2025 主会（正式长文）**
>
> **研究团队：** 北京大学深圳研究生院、深圳国际数字经济研究院（IDEA）
>
> **研究方向：** Protein LLM、Retrieval-Augmented Generation、Benchmark、Biological Evaluation
>
> **代码及数据：** [IDEA-XL/RAPM](https://github.com/IDEA-XL/RAPM?utm_source=chatgpt.com)



## Background

（1）现有的包括多模态蛋白质大模型在内的架构，究竟是学会了理解蛋白质，还是**仅仅记住了相似蛋白质所对应的功能描述**？假如是后者，那为什么不直接使用传统检索工具呢？

> 什么叫“学会了理解蛋白质”，能记住相似文本模式和蛋白质模式，难道不算理解吗？作者这个表述很奇怪



#### **传统检索方法与 Protein LLM 的性能比较**

作者在MoI上用传统检索工具，打败了许多经过训练的蛋白质大模型

> **EvoLLaMA** 确实是24年12月的新模型
>
> FAPM 是类似 ProtT3 的类 BLIP-2 多模态模型，24年 Bioinformatics

![image-20261203150049527](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261203150049527.png)

#### 现有数据集的泄漏率

通过检索训练集中最相似的蛋白质，就能直接得到完全相同的标签，则将其计入泄漏样本

![image-20261203145616327](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261203145616327.png)

#### 现有模型的泛化能力

泛化能力较差，检索方法似乎优于LLM 方法

本质上似乎学到了一种弱于直接查相似度的检索行为

> 这个表可以学过来，测我们模型的性能

![image-20261203145754695](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261203145754695.png)

#### 仅传统检索方法是否足够

不够。

**Retrieval 负责获取事实，LLM 负责选择、整合事实并回答问题** 的模式才是对的。

> 这个似乎离 Agent 更近了一点，只不过 Agent 还要求多轮响应



## Method

### **RAPM**： Retrieval-Augmented Protein Modeling。

**Training-free、单轮、静态 RAG** 范式

#### **Protein Knowledge Database**

| 数据来源         | 提供的信息                        |
| ---------------- | --------------------------------- |
| InterPro         | 蛋白质家族、结构域、功能位点等    |
| EC-GO            | 酶催化功能、GO 功能注释           |
| Mol-Instructions | 自然语言蛋白质功能描述的 metadata |
| PEER             | 蛋白质任务相关数据，附录中提及    |

其中 InterPro 部分仅选取经过 Swiss-Prot 筛选的序列，共 573,230 条。

作者将这些来源的知识统一整理成 `(Protein, Annotation)` 二元组，并为每条数据建立索引。

#### **Dual-key Indexing：双索引检索**

#### **Feature Aggregation**

将具有相似功能的蛋白质聚合为一个 feature，这些 Meta-Features 作为某一类功能的聚合表征，也加入向量检索数据库。

#### **Inference Pipeline**

![image-20261203150909408](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261203150909408.png)

将检索相似度划分为 High、Medium、Low 三个等级，以自然语言的形式告知 **General-purpose LLM** 检索结果的可靠程度。让通用大模型给出最终的自然语言回复。

通用大模型不理解、看不到蛋白质embedding，只知道证据内容及可信度。

```
Instruction:
Predict the subcellular localization of this protein.

Protein Sequence:
APQEPNQFQLLKYH

Retrieved Annotations:
High Confidence: chloroplast thylakoid
High Confidence: carbohydrate binding
High Confidence: extracellular region | toxin activity
...
Medium Confidence: extracellular region |
                   neuropeptide signaling pathway

Few-shot Examples:
...

Output Format:
{"description": "..."}
```



### **Benchmark：Prot-Inst-OOD**

做了一个通过指定的最近邻检索方式（简单的同源注释迁移），难以直接复制出正确标签的数据集。

**来自 Mol-Instructions，其上游生物学事实主要来自 UniProtKB/Swiss-Prot**

> 这个数据集我们可不可以用？

| Task                   | 原始 Train  | 原始 Test | OOD Train   | OOD Test   |
| ---------------------- | ----------- | --------- | ----------- | ---------- |
| Protein Function       | 110,689     | 3,494     | 108,696     | 5,487      |
| Functional Description | 83,939      | 2,633     | 82,275      | 4,297      |
| Domain/Motif           | 43,700      | 1,400     | 42,368      | 2,732      |
| Catalytic Activity     | 51,573      | 1,601     | 51,187      | 1,987      |
| **合计**               | **289,901** | **9,128** | **284,526** | **14,503** |

具体过程分为三个阶段。

**Stage 1：Sequence Clustering**

使用 MMSeqs2 对原有训练集和测试集中的所有序列进行聚类，将相似序列尽可能划分到同一个 Cluster 中。

**Stage 2：Low-Sim Split**

按照 Cluster，而不是按照单条数据进行 80%/20% 的训练集与测试集划分，以降低训练集和测试集之间的序列相似性。

**Stage 3：Label Leakage Elimination**

对于每一条测试数据，在训练集中检索最相似的蛋白质。如果两者标签相同，就将该测试样本移回训练集。

重复这一过程两次，得到最终的 OOD 数据集。



### **Evaluation Metric：Entity-BLEU**

#### **为什么 ROUGE 和 BLEU 不合理**

蛋白质自然语言描述中包含大量没有生物学意义的模板化语言，而真正重要的生物学事实，可能仅集中在几个单词上。

#### **Entity-BLEU 的计算方式**

在评价时，先从 Prediction 和 Ground Truth 中抽取生物学实体，再对这些实体序列计算 BLEU。
$$
 \operatorname{EntityBLEU} =BP\cdot\exp\left( \sum_{n=1}^{N}w_n\log p_n \right) 
$$
公式本身与 BLEU 相同，只是计算的对象发生了变化：从完整的自然语言变成生物学实体。

作者进一步将 Entity-BLEU 与两种指标进行比较。

一种是 Entity-level F1：
$$
F_1=\frac{2|E_{\text{pred}}\cap E_{\text{GT}}|} {|E_{\text{pred}}|+|E_{\text{GT}}|}
$$
另一种是 **LLM-as-a-Judge**，让大模型自行抽取 Prediction 和 Ground Truth 中的生物学实体，并计算实体集合的 F1 分数。

> 这个做法和我的实验很像

![image-20261203151633583](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261203151633583.png)

> ProtT3、FAPM、EvoLLaMA 等多模态模型去哪了？