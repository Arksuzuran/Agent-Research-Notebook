## ProtST — Multi-Modality Learning of Protein Sequences and Biomedical Texts

本质是蛋白质多模态表征学习，类似CLIP。

将蛋白质序列（生物学特征）和生物医学文本（显式语义监督）进行表征对齐，通过多模态训练，让编码器理解序列本身和相关语义信息。

其贡献在于提升了传统PLM能力的同时，**获得了文本对齐和 Zero-shot 能力**

### 背景

现有的PLM能够很好地学习序列的统计信息、结构功能等特征，但没有显式描述蛋白质的生物学功能。而目前的蛋白质数据库，恰恰将蛋白质序列对应到了其文本属性，文本属性中就包括了蛋白质功能。

蛋白质功能正是蛋白质表示学习的最终目标。

> 为什么



### Contribution

数据上来说，构建了ProtDescribe数据集，蛋白质序列与文本属性描述配对。基于Swiss-Prot，整合了蛋白质名称、功能、亚细胞定位、蛋白质家族信息。
后续的所有实验都是基于这个数据集。

框架上来说，双模态（蛋白序列+文本）双粒度（全局对比学习+细粒度cross-attn的BERT式预测）的联合预训练框架。

应用上来说，（1）增强了原版esm可做的下游有监督功能预测。（2）支持从序列出发，按给定文本进行分类。（3）支持从自然语言出发，检索库里的所有蛋白质（其实就是分类），可以根据用户输入，从大规模数据库里进行功能性蛋白质检索；通过建模文本，实现从已知属性到未知属性的泛化。在这个过程中，模型在训练中可能没见过用户输入的文本，而库里的蛋白质，可能也未经过充分的标注。

> PFUA本质上似乎也是在做这个事
>
> 类似从onehot进化到了embedding input
>
> 但这个应用不是开放式问答，而且用户输入文本的文风最好和ProtDescribe类似



### Method

使用了三个模块，三种损失。

##### 模块 PLM BLM

首先编码蛋白序列和文本

Protein Sequence S -> Pretrained Protein Language Model[TRAINABLE] (ESM2) -> z_S

Text T -> Pretrained Biomedical Language Model[FROZEN] (PubMedBERT) -> z_T

##### 损失

为了维持PLM本身的能力，需要沿用ESM传统任务，**Unimodal Mask Prediction（MPM）**：
L_MPM = ∑_{被mask住的位置}交叉熵损失(decode(z_S), S)



##### 模块 Fusion Module

其作用主要是服务预训练：

Z_S = 1/2(SelfAttn(z_S) + CrossAttn(z_S, z_T))

Z_T = 1/2(SelfAttn(z_T) + CrossAttn(z_T, z_S))

预测的Token Prediction_S = MLP(Z_S)

预测的Token Prediction_T = MLP(Z_T)

![image-20261123115522307](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261123115522307.png)

##### 损失

**Multimodal Representation Alignment（GC）**

采用双向InfoNCE损失，理想情况下模型就能把具有相近功能语义的蛋白质与文本映射到兼容的向量空间：
$$

\mathcal L_{S\to T}
=-\frac1M\sum_{i=1}^M
\log\frac{\exp(z_i^S\cdot z_i^T/\tau)}
{\sum_{j=1}^M\exp(z_i^S\cdot z_j^T/\tau)}
$$
同样还计算 \(T\to S\) 的损失，两者取平均，\(\tau\) 是可学习的温度参数。

**Multimodal Mask Prediction（MMP）**

L_MPM = ∑_{被mask住的位置}交叉熵损失(decode(Z_T), T) + ∑_{被mask住的位置}交叉熵损失(decode(Z_S), S)



### Experiment

在DeepLoc、PEER、FLIP、TAPE、DeepFRI等下游任务上进行测试。

#### Table2

**Loc. pred. (Acc%)：蛋白质定位分类**

顾名思义，分类任务

**Fitness pred. (Spearman's ρ)：蛋白质性质回归**

根据突变后的蛋白质序列，预测该变体的实验测量分数，输出一个连续的分数。

从结果来看，冻结PLM，只训练下游MLP（**PLMs w/ fix-encoder learning**），似乎没比作者主推的可训练PLM（**PLMs w/ full-model tuning**）弱太多。

![image-20261123121742962](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261123121742962.png)

#### Table3

多分类任务。
采样的是逐标签的二分类任务，下游训练采用 Binary Cross Entropy（BCE）。

ProtST 的额外文本预训练有助于提升蛋白质功能预测的能力

![image-20261123122133886](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261123122133886.png)

#### Table 5/6

比较预训练数据集来源造成的影响。

用 Swiss-Prot 构建的预训练数据效果更好。

- Swiss-Prot：人工审校的蛋白质条目，质量相对较高，规模较小。
- TrEMBL：大量未经人工逐条审校的条目，主要依靠自动计算注释，规模更大

#### Figure 2、3、Table 4、Figure 4

![image-20261123123832433](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261123123832433.png)



### Dataset

基于Swiss-Prot，构建了ProtDescribe数据集：蛋白质名称、功能、亚细胞定位、蛋白质家族。

![image-20261123115155976](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261123115155976.png)

![image-20261123115751944](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261123115751944.png)

