

# 时间线

![image-20261127164839708](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261127164839708.png)

而蛋白质相关的工作，则是在第二年，例如Prot2Text（2024 AAAI），ProtT3（ACL 2024，这个更是直接借助了 Q-Former）





# [BLIP-2: Bootstrapping Language-Image Pre-training with Frozen Image Encoders and Large Language Models](https://arxiv.org/abs/2301.12597?utm_source=chatgpt.com)

> ICML 2023

在2023年，视觉和纯NLP方向都有了较大规模的预训练模型，例如ViT，GPT。

有没有办法**不从头训练大模型，而是通过某个相对轻量的模块，将视觉模型和语言模型连接起来**？

这篇的重点在架构设计，以及两阶段训练策略上。

![image-20261127164809819](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261127164809819.png)



### Method

#### 模型架构

冻结预训练的图像Encoder和LLM，使用中间模块QFormer，将图像Embedding转换为文本Embedding。

具体而言，假定视觉Encoder产生了Embedding z (n_v, d_v)，

设置可学习的Query Token Q0 (32, d_Qformer)，

做 CrossAttn (Q0, z0Wk, z0Wv)，最终产生输出 zQ (32, d_Qformer)

再通过MLP，**把 zQ 映射到LLM的 embedding 维度，就形成了含有图像信息的，可被LLM正常理解的 token**



![image-20261127165657798](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261127165657798.png)

#### 两阶段训练

![image-20261127172119943](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261127172119943.png)

先让Q-Former能提取图片里的信息，再让其输出能够对接LLM



# LLaVa：[Visual Instruction Tuning](https://arxiv.org/abs/2304.08485?utm_source=chatgpt.com)

这篇的**重点在于数据合成**，以教导模型根据视觉信息，进行自然语言问答。

> CLIP2也能做这种问答，但由于冻结了LLM，并没有专门训练模型针对图像的问答能力

### Method

#### 模型架构

![image-20261127172326776](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261127172326776.png)

模型结构是很简单的两层MLP（LLAVa1.5）。

最终直接拼接视觉tokens和文本tokens，送入LLM。这一点倒是类似BLIP2.

#### 训练方式

![image-20261127172424892](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261127172424892.png)

这次是直接在 step1 就让 MLP去匹配LLM的embedding空间，以学会视觉特征了，干完了BLIP2两个阶段的活。

**step1仅使用自然语言损失**，没有涉及复杂的多任务损失。

> 复杂的模态转换架构似乎不一定取得好的结果
>
> **弱 Projector + 强针对性指令数据集，完全能够取得更好的效果**

**step2则是解冻LLM，使用针对性的合成指令数据**，专门强化多模态指令能力。



### 数据合成

现在已经有了许多（图片，文本描述）二元组数据。需要生成更多样化，合理外推的训练指令数据。

但很显然，文本描述本身并不能产生多样的数据，最多就是“这张图片在描述什么”这种级别的问题。

**要让指令多样化，涉及图像外的合理泛化描述**：狗在运动 -> 锻炼狗的好处，即一种从文本描述中向外的跳跃，**就需要使用Teacher LLM，借助 Teacher LLM 的知识合成大量泛化数据**。

但这里需要Teacher LLM 本身的知识过硬，因为“狗锻炼的好处”本身不是图片的信息，是生活常识，这个常识只能由外界提供。

> 对于 蛋白质 LLM 而言，可以让指令多样化、泛化，但泛化后问题的答案该由谁提供呢？难道使用湿实验吗？

![image-20261127173223024](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261127173223024.png)

#### 发展层次

##### 从难易度上来看

Teacher LLM可以提供如下依次增强的合成层次：

![image-20261127181251313](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261127181251313.png)

前三种任务是可靠的，也应当是我们人工构造数据集的边界。

特别是多知识推理，我们**给Teacher LLM 足够的可靠证据，让它整合已有知识，合成 Question / Reasoning / Answer**。

> 已有知识的重组，对蛋白大模型的提升有多大？

这些**证据本身就是对Teacher 行为的约束**，防止其完全根据自身知识，最后出现一堆幻觉，胡说。

> 能否得到这样的结论，在蛋白领域，凡是没有给足证据约束的数据合成，都是存在疑点的？

##### 从研究中心的转变上来看

从23年开始，数据合成就是热点方向

![image-20261127205132269](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261127205132269.png)

很显然，ProtSynGen的重点是Reasoning Synthesis，但不涉及偏好或者Agent轨迹。根据已有知识，组合构造可以得知答案的问题。

> 相比于数学问题，我们最缺乏的就是验证器，且推理过程也缺乏程序化的规则约束，因此监督信号才不那么可信。