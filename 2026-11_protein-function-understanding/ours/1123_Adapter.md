## Efficiently Bridging Protein Language Model and Large Language Model  with a Cross-modal Lightweight Adapter

从任务上来看，似乎和ProtST差不多？因为实验都是一样的。

如果真的是这样，那这篇就是一个表征学习的论文，目的在于对其Sequence和Text的表征。

延续ProtST的主任务，使用更轻量化的MLP Adapter接入PLM/LLM的上游，以对比学习的方式，用更低的训练与参数成本，更好地对其seq和text的embedding。

> 为什么这里不考虑LoRA？





### Method

#### Step1：跨模态Adapter预训练

通过一次跨模态对齐，同时服务后面的自然语言生成+蛋白质判别任务。

使用InfoNCE loss来对齐seq与text embedding

此时forward流程如图：
![image-20261124115159320](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261124115159320.png)

##### seq embedding的获取

seq embedding直接使用ESM2 embedding对seq序列的mean pooling

> 因为我们一个蛋白质只要一个表示，这里直接取长度维度的平均，其实就默认不同残基对最终embedding的贡献相同
>
> 为什么一定要均值？这似乎会丢失很多信息

![image-20261124120814734](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261124120814734.png)

##### text embedding的获取

text embedding则使用Llama3中间层（第一层+最后一层）的hidden states，在

![image-20261124142746476](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261124142746476.png)

> 为什么一定要均值？这似乎会丢失很多信息

##### InfoNCE loss

将seq embedding和text embedding在同一空间对齐，

![image-20261124161144241](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261124161144241.png)

然后计算相似度，带入InfoNCE损失，以缩小正对距离，拉大负对距离

> 但相似的蛋白质该如何处理？可能有的蛋白质确实功能相近，但这里由于正负对唯一，可能会拉远本应相近的蛋白。



![image-20261124112522330](C:\Users\ArksuzuranMkⅦPro\AppData\Roaming\Typora\typora-user-images\image-20261124112522330.png)

##### 快速采样策略

文本之间具有变异性，为了确保训练稳定性，每个batch内最好都含有尽可能多样的文本。

这个变异性通过每个样本的text embedding的均值来衡量，均值相同的样本被归为一组。每次batch采样时，该均值作为key，随机抽样若干个key，每个key下只会被抽走一个样本。

> 为什么选均值，均值是否就能代表样本倾向？
> 后文似乎没看到消融实验。

#### Step2.1：PLM下游任务训练

一阶段完成后，仅使用Adapter和PLM，再加上特定的任务头MLP，即可迁移到下游分类/回归任务。

![image-20261124115652607](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261124115652607.png)



#### Step2.2：PLM+LLM的文本生成训练

一阶段完成后，为了实现seq条件下的文本生成，采取两阶段训练策略。

模型上来说，接入一个Projection Layers层，将PLM输出的 seq embedding映射到LLM的token embedding空间。

在LLM层引入LoRA。

最终LLM的输入是Protein embeddings（8 tokens） + Instruction

![image-20261124115910480](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261124115910480.png)



- 仅更新Projection Layers层的参数
- 联合优化Projection Layers层和LoRA模块的参数。

### Experiment

分别验证三个step的效果

#### Step 1 对齐分析

##### 数据集

ProtDescribe数据集，基于Swiss-Prot，来自ProtST。546K条。

##### 指标

文本与蛋白对齐准确率95.03%。

> 这个实验具体细节是怎样的？

#### Step 2.2 LLM蛋白描述文本生成分析

##### 数据集

自构建的SFT数据集，基于Swiss-Prot，模仿Prot2Text的一致性40%限制。256K条。

指令，seq，function ground truth的三元组

![image-20261124170944398](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261124170944398.png)

##### 指标

ROUGE-1/2/L, BLUE, METEOR

##### 主实验

![image-20261124171152229](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261124171152229.png)

> 没有使用比较对象原论文的数据集
>
> 为什么MLP就能够比参数量更大，看似引入了更多信息的Q-Former、Structure-Graph-Based 架构更好？似乎没有解释。

##### 消融实验：有无Adapter？

![image-20261124171220433](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261124171220433.png)

在step2.2的两阶段训练架构下，只改变Projection Layer前的结构：

> w/o Adapter：直连ESM2
>
> w/ ProtST：直连ProtST微调过的ESM2
>
> w/ Adapter：论文主模型



##### 消融实验：Adapter架构

![image-20261124171820146](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261124171820146.png)

> 简洁的MLP设计似乎很有效？为什么？
>
> Prot2Text的性能似乎和主表一样，ProtT3的结果为什么没放进主表？

#### Step 2.1 PLM下游表征学习任务分析

完全类似ProtST

检验PLM在多模态对齐后，能否保持甚至提高原有性能。

![image-20261124173545137](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261124173545137.png)

![image-20261124173409109](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261124173409109.png)