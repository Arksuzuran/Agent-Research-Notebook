# Evolla：Decoding the Molecular Language of Proteins with Evolla

## Background

研究动机是：

（1）现有方法过于依赖BLAST、MMseqs2等同源性工具，但两个功能相关的蛋白质，不一定具有较高的序列或结构相似性。

（2）传统深度学习预测模型过于专门化，无法应对开放式问答。

（3）已有多模态 Protein LLM 的训练数据和模型规模不足



## Method

### 模型架构

采用类似 Flamingo 的多模态蛋白质语言模型架构。

输入蛋白质序列与研究问题，模型首先用冻结的蛋白 Encoder提取初步特征，然后通过可学习的 latent tokens ，从中进一步提取表征，随后用cross-attn 在多层之间注入 LLama，并使用固定流程的 Iterative RAG 迭代优化结果。

![image-20261130173526094](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261130173526094.png)

- **Protein Encoder（Frozen）：** 使用 SaProt 编码蛋白质序列与结构信息。
- **Sequence Compressor（Trainable）：** 通过可学习的 latent tokens 和 Cross Attention，将蛋白质表征压缩为固定长度的 embedding。
- **Sequence Aligner（Trainable）：** 通过 Gated Cross Attention，在 Llama3 的多个中间层注入蛋白质信息。
- **LLM（Frozen）：** 生成自然语言答案。

模型具有 10B 和 80B 两种规模，采用 SFT + DPO 的训练范式。

RAG 使用的知识库是 Swiss-Prot 2023_03，检索工具仍然是 ProTrek。

使用了 SFT+ DPO训练。DPO的偏好打分来自GPT-4-mini，大约38K对数据。

### 可选RAG

支持Iterative RAG，外部知识库是 Swiss-Prot 2023_03，检索工具是 ProTrek。

直接将检索结果以自然语言形式拼接进 prompt，同时保留蛋白质模态输入。

![image-20261203140233095](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261203140233095.png)



### 数据合成

数据集来自 UniProt。**利用 Swiss-Prot 中的高质量事实，对TrEMBL的巨量蛋白质重新做了自动注释**，极大扩展了数据规模（来源Swiss/TrEMBL：16M/530M条）。

（1）从 Swiss-Prot 中提取约 14.8M 条 Information Units（IUs），涵盖56种蛋白质属性。IU 可以是关键词、短语，也可以是完整的功能描述。

（2）对 TrEMBL 进行50%序列一致性聚类，得到约41.2M个蛋白质序列（TrEMBL50）。

（3）使用 ProTrek 计算蛋白质序列与 IU 之间的匹配程度，为每个 TrEMBL50 蛋白质检索20条 IU，作为其新的计算注释。

（4）采用 Section-oriented（基于属性）和 Persona-oriented（基于用户角色）两种方式合成多样化问题，再使用 GLM 根据 IUs 和问题生成完整答案。

（5）再次使用 ProTrek 过滤 TrEMBL50 中低质量的合成答案。

最终得到约 **546M 条（Protein, Question, Answer）三元组**，其中 Swiss-Prot 来源约16M条，TrEMBL50 来源约530M条，总计超过150B tokens。

> 数据规模虽然得到了极大扩展，但核心事实来源仍然是 Swiss-Prot，TrEMBL50 的新注释本质上属于伪标签，而非新增实验事实。

DPO 数据来自 SFT 后模型自身的采样。每个问题生成4个答案，通过 GPT-4o-mini 评价其与 Ground Truth 的一致性，选取最高分与最低分的回答构成偏好对，最终得到约 38K 对数据。

## Experiment

### 自然语言评分

Baseline 包括 GPT-4o、DeepSeek-V3 等通用 LLM，以及 InstructBioMol 等领域模型，自然语言输出的评分使用：

| 指标               | 作用                           |
| ------------------ | ------------------------------ |
| GPT Score          | 答案与生物学事实的一致性       |
| QA Relevance Score | 答案是否真正回答了用户的问题   |
| Originality        | 答案与原始数据库文本的字面差异 |

> 自身的消融实验评分只使用GPT Score

其中，作者额外评估了GPT Score的可靠性，多次评分+与专家比对，这一点我们可以借鉴。
![image-20261130174107750](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261130174107750.png)

### EC Number

与CLEAN对比，指标是 四位 EC Number 的准确率。

**将自然语言作为通用输出，再转换为 EC、GO 或其他可验证的、结构化的生物学标签**。

> 利用自然语言作为通用输出，再将其转换为 EC、GO 等可验证的结构化生物学标签，或许可以作为 Reward 的设计？

将输出的自然语言的embedding 与 EC Number转换为自然语言后的embedding 相对比，根据相似度排序做出 Prediction。

### 湿实验



## 前置工作

### Flamingo

DeepMind  NeurIPS 2022

**冻结已经训练好的视觉模型和语言模型，通过可训练的中间模块，让 LLM 在生成文本的过程中理解视觉信息**

![image-20261130200023540](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261130200023540.png)

### SaProt

Evolla 团队，ICLR 2024

作为 Evolla 的蛋白序列编码器，**提供蛋白质序列与结构表征**

![image-20261130200333450](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261130200333450.png)

使用 Foldseek 的 3Di 结构字母表，将每个氨基酸残基对应的结构环境离散化为结构 token，再**将氨基酸 token 与结构 token 组合，形成新的词表**，沿用类似 ESM2 的 Masked Language Modeling 进行预训练

使用约4000万个蛋白质的序列和结构进行预训练，在多项下游任务中超越传统 PLM。

### ProTrek

依然是 Evolla 团队，Nature Biotechnology 2025

对齐蛋白质与自然语言，**实现跨模态检索，以实现迭代RAG**

![image-20261130200911197](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261130200911197.png)

类似 CLIP 和 ProtST，通过**对比学习**，**将蛋白质序列、结构、自然语言功能描述三个模态对齐到统一的 embedding 空间，可以进行任意两个模态之间的检索**

