# **ProtNote：A Multimodal Method for Protein–Function Annotation**

> | 发表期刊 | Bioinformatics，2025，41(5)                                  |
> | -------- | ------------------------------------------------------------ |
> | 研究团队 | Microsoft Research、Microsoft Cloud & AI                     |
> | 投稿时间 | 2024 年 10 月 18 日                                          |
> | 发表时间 | 2025 年 4 月 15 日                                           |
> | 研究方向 | 多模态蛋白质功能预测、Zero-shot Learning                     |
> | 前置工作 | ProteInfer（2023）                                           |
> | 论文     | [DOI](https://doi.org/10.1093/bioinformatics/btaf170?utm_source=chatgpt.com) |
> | 开源资源 | [GitHub](https://github.com/microsoft/protnote?utm_source=chatgpt.com) · [模型权重与数据集](https://zenodo.org/records/13897920?utm_source=chatgpt.com) |



一个多模态判别模型。

给定一条蛋白质序列，以及任意一段描述蛋白质功能的自然语言（并不一定是模型见过的诸如GO Term、EC Number的描述），判断该蛋白质是否具有这一功能，从而可以实现跨任务的泛化。



## Background

（1）现有传统方法局限于已有语料库，无法按时间做泛化（比如传统分类模型碰到新增的GO Terms，那就得重新训分类头）

（2）GO Term 本身就有文本描述，而之前的研究可能没有利用上这种配对的关系。





## Method

#### Model

模型架构如下。

文本和蛋白质编码器冻结。

没有使用对比学习，而是直接将两个模态的embedding拼接，通过分类头预测得到二分类结果，从而隐式地学习两个模态之间的关系。

![image-20261202223113917](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261202223113917.png)



#### Dataset

基于SwissProt，对于一个蛋白质序列，其拥有的Go Terms是正例，其余都是反例。

使用了一些数据增强手段，比如随机选择GO Term 的短描述或长描述

> 使用LLM 重述一下会不会更好

这是数据的条目数和来源：

![image-20261202223520632](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261202223520632.png)



## Experiment

**Experiment 1：传统 GO 功能预测**

**Experiment 2：Embedding Space Analysis**

**Experiment 3：Zero-shot GO Prediction**

**Experiment 4：Zero-shot EC Prediction**





## Conclusion

### 这篇可以直接抄过来，当我们Agent 可调用的工具，甚至可以让 Agent 能够主动提出假设，直接问这个工具当前蛋白是否符合Agent的描述。

这个会大大增加我们 RL 的空间，因为反馈是针对性的。