## Prot2Text: Multimodal Protein’s Function Generation with GNNs and Transformers

给定蛋白序列作为条件，模型自由输出符合蛋白功能的自然语言文本。

本质上是multimodal alignment的问题：专用Encoder已经提取了某个模态的丰富特征，通用语言模型该如何利用这些特征条件，生成有意义的自然语言？

> Flamingo（NeurIPS 2022）就采用了视觉 Encoder 与语言模型的组合，通过 Gated Cross-Attention 将视觉信息引入文本生成过程。



![image-20261123175952668](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261123175952668.png)



### Background

传统的蛋白质功能预测，往往是多标签分类任务，例如预测Go Terms。但是关键词标签!=完整的功能表述。考虑下面的例子：

- ATP binding, DNA repair, Nucleus localization
- 蛋白质可能在 DNA 损伤发生后，与特定分子相互作用，抑制 DNA 末端的过度切除。

很显然，后者这种类似Swiss-Prot Function Annotation的自然语言表述，比简单的 GO 标签更加具体（比如其引入了时序关系）。

因此作者希望学习P(Swiss-Prot Function Annotation | Sequence S)

### Contribution

模型方面，新的蛋白质多模态LLM架构，使用RGCN编码蛋白序列对应的AlphaFold结构，使用ESM2编码蛋白序列，融合后以CrossAttn的形式注入GPT2.

数据方面，基于UniProtKB/Swiss-Prot 2022_04，构建了Prot2Text-Data数据集，大小248K条数据。

[habdine/Prot2Text-Data · Datasets at Hugging Face](https://huggingface.co/datasets/habdine/Prot2Text-Data?utm_source=chatgpt.com)

![image-20261123195935025](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261123195935025.png)



### Experiment

#### 实验设计

没有比较其他同任务（**Protein-to-Text**）模型，仅有消融实验。

| 数据划分   | 样本数    |
| ---------- | --------- |
| Train      | 248,315   |
| Validation | 4,172     |
| **Test**   | **4,203** |

#### 指标

完全采用LLM领域的评价指标。

##### BLEU（Bilingual Evaluation Understudy）

![image-20261123200051113](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261123200051113.png)

![image-20261123200102157](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261123200102157.png)

##### ROUGE-L

对于最长公共子序列L：

![image-20261123200133733](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261123200133733.png)





##### BERTScore

使用 Embedding 比较语义相似度





