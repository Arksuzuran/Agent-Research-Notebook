# BioReason-Pro: Advancing Protein Function Prediction with Multimodal Biological Reasoning

> **发表时间：** 2026 年 3 月首次公开，你上传的是 2026 年 7 月 19 日更新的第二版，共 116 页。
>
> **研究团队：** **Arc Institute**、Vector Institute、多伦多大学、University Health Network 等，主要负责人包括 Hani Goodarzi 和 Bo Wang。
>
> **发表情况：** 目前能够确认的是 bioRxiv 预印本，尚未查证到正式的顶会或期刊录用记录。
>
> **相关资源：** [论文原文](https://doi.org/10.64898/2026.03.19.712954?utm_source=chatgpt.com) · [官方 GitHub 仓库](https://github.com/bowang-lab/BioReason-Pro?utm_source=chatgpt.com) · [Arc Institute 官方介绍](https://arcinstitute.org/news/bioreason-pro?utm_source=chatgpt.com)

基于自家的 BioReason（*Incentivizing Multimodal Biological Reasoning within a DNA-LLM Model*，DNA Foundation Model 与 LLM 的对齐，NIPS 2025）

![image-20261127210106929](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261127210106929.png)

包括两个模型，GO-GPT和BioReason-Pro。

给定如图1所示的一条蛋白质序列输入（包括序列+三维结构，GO图，其它辅助信息），以自然语言形式输出推理过程、Function总结，以及最终的GO Terms预测。

> BioReason-Pro 是一项继承自 NeurIPS 2025 BioReason 的多模态蛋白质推理工作。作者首先提出 GO-GPT，将传统 GO 多标签分类任务转化为自回归生成任务。随后将 ESM3 的残基级 embeddings、GO 图 embeddings 及外部生物学文本信息共同输入 Qwen3-4B，利用 GPT-5 合成的约 13 万条推理轨迹进行两阶段 SFT，再以 GO 加权 F1 为 Reward，结合 GSPO、Dr. GRPO 和 DAPO 进行强化学习。实验表明，该模型能够提高自然语言功能解释质量，提出具有一定生物学意义的功能假设，但 RL 带来的 GO 准确率提升有限，而且在减少幻觉的同时可能损失机制解释深度。该工作属于 Multimodal Reasoning RL，而非严格意义上的 Agentic RL。
>



## Method 总览

![image-20261127230754734](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261127230754734.png)

主体是多模态 LLM **BioReason-Pro**。

综合了上游给出的多模态蛋白质信息（蛋白质 embedding，GO图信息，其它辅助信息），以自然语言的形式进行推理，并输出功能总述和GO Terms的多模态大模型。

基于Qwen3-4B。

构造了 130K 条推理轨迹数据，基于GO F1 的明确信号，使用已有的RL策略，完成了Reasoning RL训练。

> 4B 竟然就可以做到了吗，从推理的结果来看，输出的长度并不短



## GO GPT

一个小型的 GO Term 预测自回归模型，基于nanoGPT，将seq和 GO Terms变为 token。

虽然不支持自然语言，但已经可以独立完成 GO Terms 分类任务。

#### 模型架构

GO Terms 的 token 顺序有讲究，go 图中越靠近根部的父节点，其 id 越靠前。

![image-20261127231420977](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261127231420977.png)

#### Casual Mask

![image-20261127231530723](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261127231530723.png)

#### 训练与推理

训练时采取Teacher Forcing + 标准的 Next Token Prediction。

预测时输入 seq 和 MF_START、BP_START、CC_START，进行三组推理， 分别生成三个 Aspect 的 GO Terms。

至于CAFA要求的概率阈值，作者在一组推理（例如MF）内部，多次采样，以此估计概率。

> 每个被采样到的 token，其输出时不也有概率吗？为什么不用这个概率？



## BioReason-Pro

基于多模态的蛋白信息，以自然语言进行 Reasoning。

![image-20261127234008110](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261127234008110.png)

### 多模态输入信息的获取与注入

获取并顺序拼接如下文本，一次性作为 Qwen 的全部单次输入，这个过程没有类似 agent 的多轮观察。

![image-20261127234829628](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261127234829628.png)

其中 protein_pad 和 go_graph_pad 就是 ESM3 和 GO Encoder 产生的连续向量。

#### 本轮蛋白质的 embedding

将输入的序列，以及相应结构（AF2获取）送入ESM3-1B，提取其中间某层的embeddings，作为蛋白质的表征。

注意，这里和我们的 Adapter不同，它没有强制做 mean pooling以把表征从 (L_seq, d) 强制压缩到(d)，而是**在表征里保留了长度维度，后面作为 token embedding，便于 Qwen 关注每一个残基**

类似LLaVA1.5，使用一个2层 MLP ，将Prot embedding 映射到 Qwen 的表征空间。这个新的 embedding 维度是 (L_seq, d_Qwen)。

#### 整个 GO 图的 embedding

**采用Graph Attention，将整个 Gene Ontology 的知识压缩编码成 Learnable Queries ，最终送给 LLM，以确保其推理在正确的语义空间里**。

对于约 43,000 个节点的 DAG，首先使用Qwen3直接编码其名称与定义（毕竟名称和定义都是自然语言），得到（43000, d_Qwen）的图，然后用Graph Attention 压缩到（200, d_Qwen）。

> 在之前的GoAgent中，harness 也通过提供 GO 图查询 工具来避免模型遗忘或编造GO Terms

> 这个可学习的 Queries 其实有点像 Q-Former 的图片编码方式，即把很大一堆东西压缩为 tokens，然后拼入输入序列，并通过后续训练使浓缩好的信息，逐渐对齐到 Qwen 能理解的语义空间。

#### 自然语言形式的蛋白质知识

包括物种名称、InterPro 结构域注释、可选的 PPI 信息，以及 GO-GPT 的预测结果。

这部分知识 Qwen 自己即可处理。



### Data Synthesis

沿用**CAFA5的蛋白质集合及其数据划分**，

然后为每个蛋白质补充，**来自多个数据库的多种生物学信息**。让 GPT总结如下：

![image-20261129185155346](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261129185155346.png)

**答案条件化数据合成**

对于一条蛋白质，给 GPT5 全部真实信息（包括真实 GO + UniProt 功能描述 + Domain + PPI + Localization），以及两个example样例，**让GPT5根据已知答案，按样例格式，构造（反推）合理的生物学推理过程，从而获得轨迹数据**。

> 这算不算在蒸馏GPT？





### Training Step1：两阶段SFT

模式为Next Token Prediction

类似LLaVa：

第一阶段，先让 embedding 对齐到 Qwen的表征空间，让 Qwen 能够理解蛋白质和 GO 图 embedding。

第二阶段，启动Qwen的LoRA，让 Qwen 学会根据这些生物学信息，进行推理。

![image-20261128001012261](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261128001012261.png)



### Training Step2：XRPO

**Reward** 为基于 Information Accretion（IA）的加权 F1。IA 用来体现一个 GO Term 相对于其本体父项提供的额外信息量，使较有信息价值的注释在评分中得到更高权重。

**它只能验证最终 GO Terms，无法验证中间 CoT 的每一个生物学推理步骤是否正确。**

> 作者在附录 B.4.3 里指出，在同一数据分布上继续延长 RL 训练，即使训练 Reward 仍然上升，测试集性能也没有进一步提升。
>
> 作者认为，现有数据分布和奖励函数能够提供的学习信号很快就趋于饱和。
>
> 我们的蛋白功能预测任务，可靠监督信号确实偏少，甚至不足以支撑RL训练，我能这样认为吗？

> 2 节点，每节点 8 张 H100，墙钟时间 32 h





## Experiment

### GO-GPT

原文 Figure2

#### CAFA 指标

GO Terms 得分领先于公开的最好 Baseline，从而证明 GOGPT 自回归结构的有效性

#### 生物可解释性指标

还从生物可解释性的角度，检测了 GOGPT embedding 的质量，以及 Attention 对真实残基点位的注意力权重。

> 经典可解释性，总的来说这部分感觉不是很靠谱。
>
> 物种聚类是全数据，Attn 检查是少量<100条zeroshot的例子，cosine 相似度的绝对值很低，不超过0.3

![image-20261129185406890](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261129185406890.png)



### BioReason-Pro

#### CAFA 指标

原文 Figure3.

仍然和其前置组件 GOGPT有来有回，

从这个角度看，**引入显式 Reasoning的多模态 4BLLM ，似乎不能进一步提高 GO 预测准确率？**

![image-20261129190929772](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261129190929772.png)

#### LLM-as-Judge

原文 Figure3.

作者不再将 ROUGE、BLEU、BERTScore 作为主要评测指标。**对于蛋白质功能描述而言，文本相似度不能充分反映生物学正确性，因此采用 GPT-5.1 作为 LLM-as-Judge**。

> 这个思路我认可，ROUGE评分的确不是很可靠

GPT-5.1进行评分，共五项：MF, BP, CC, Specificity（具体程度）、Reliability（可靠性）

> 不是很合理。
>
> 合成推理轨迹的是GPT-5，继续采用O自家的 GPT-5.1容易有倾向性，尤其是站在现在的视角来看
>
> 此外，作为Baseline的 Prot2Text-V2 仅有seq输入

不是很靠谱

#### 人类专家评分

原文 Figure4

![image-20261129224453231](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261129224453231.png)

RL 模型在 LLM-as-Judge 和 GO 准确率上更好，但人类专家的平均评分反而更低。

具体表现为：

- SFT 模型能够给出更丰富的生物学机制解释。
- RL 模型更为保守，产生的幻觉更少。
- RL 优化 GO Reward 的同时，在一定程度上牺牲了机制分析的深度。

这个实验有意义，似乎至少对于BioReasonPro来说，它的 RL 方法，似乎并不能带来特别显著的提升。

> 如果使用agent 方法，能做到显著提升吗？

一个重要的观察是，**BioReasonPro 似乎没有对推理过程的质量进行奖励**

**当 Reward 无法完整衡量我们真正想要的能力时，强化学习可能使模型变得更擅长评分器所衡量的任务，却在其他重要能力上发生退化。**



#### 湿实验验证

选定了三个 case

从计算预测进一步走向真实湿实验验证，这个我们目前做不了，但我觉得对于会议来说，应该也不必要。



#### 作者提供的迭代消融过程

在附录B3B4

![image-20261129225012040](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261129225012040.png)

这三个结论比较有用：

（1）其一是作者选定的130K 左右条蛋白质数据，似乎已经足够。额外扩充并没有带来显著收益。

（2）其二是强迫模型在CoT里使用GO DAG这种生物学先验的思维方式，没有好的效果。

**让模型自行按固定的一般范式思考真的很重要**。其实我们可以对比一下 PFUA 和 GOAgent，这两者是另一个方向的例子。两者都允许 Agent自由思考，但前者的实验效果看起来比后者好得多，可能就是因为前者在 Agent框架下强迫 llm 进行思考和总结，后者则没有？

当然，PFUA没有做RL，实际做上RL之后，又会如何，是否可以超过通用大参数模型，其实不清楚。

（3）其三是作者这个实验真的很缺RL 奖励信号。

他的分数只有GO 的正确率，没有推理质量的监督。

> 模型可以产生多种完全不同的生物学解释，但只要最终 GO 集合一样，Reward 就完全相同，那模型的自由探索又有何意义？
>
> 文章作者甚至说贪心的效果会更好，这又说明了什么？

此外，**RL的 reward 曲线非常平庸，虽然没有崩溃，但就没有过显著提升，几乎一致在震荡**。从结果也是可以预见的，因为GO Terms分数几乎没有高多少。

因此，他们设计的多种XRPO 奖励，我感觉就不成立，因为评分项本身就没有什么可学的，你引入再先进的 RL 技术又能怎样？

> 还有什么值得我们考虑的 RL 奖励来源？
>
> 怎么做 RL？怎么看RL 曲线？
>
> 推理过程该怎么监督？
>
> 回到 GO 本身，假如模型真的成功预测了一个人类尚未发现的真实 GO，但受限于数据集而被判错，这又该怎么办？

![image-20261129225642151](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261129225642151.png)

> ![image-20261129232833982](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261129232833982.png)



## Conclusion

这篇工作已经把传统多模态 Prot LLM 缝了个大半，而且在此基础上引入了 Reasoning 过程，并使用了 SFT + 比较新的RL方法。

实验很多，不过结果指标本身不算很好。

它本身的方法有点老旧，仅有单轮推理，没有可动态交互的环境，本质上仍然是静态外部信息的注入，即一口气把所有“我觉得模型会用到”的信息（当然，并不全是静态文本，还有ESM3, GO-GPT等的动态结果）在推理开始前一次性准备完毕，然后单轮全塞进去。

无论如何，这篇至少可以为我们排除一些错误方向。

（1）**Biological Reasoning **感觉真的有用，且值得通过 RL Reward 予以监督，以ROUGE以外的指标进行评估。而且**如果能够提高我们模型 Biological Reasoning 的能力，提供出一个评估 Reasoning的框架，并证明好的Reasoning的确能够提高模型表现，那就会很厉害**。至少在我目前看到的论文里，没有人真的对模型的思考过程做了真正靠谱、令人信服的监督与评分（ROUGE这种指标不算）。

> - Biological Reasoning Benchmark：如何评估生物学推理。
> - Biological Process Reward Model：如何为生物学推理步骤提供奖励。
> - Evidence-Grounded Biological Reasoning：如何约束推理必须建立在可靠证据之上。

（2）Reward的来源还需要思考，至少这篇工作所用的，仅依据GO 评分的信息量是不够的。在引入可靠的监督信号前，使用更先进的 RL 技术、提高数据量（>130K）、提高训练量，可能通通没用。

（3）不妨得出这样一个可能过强，但大概率属实的假设：单轮 Reasoning 的性能提升几乎到头了，因为这篇已经缝了尽可能多维度的输入，但就是得不到 CAFA 分数提升。我们的确值得试一试 Agent，看看把静态证据换成动态环境会如何：LLM能否根据中间推理主动获取新证据、检验生物学假设、处理矛盾信息并修正结论。



## BioReason-Pro2

仓库

[nvidia/BioReason-Pro-2-9B-SFT · Hugging Face](https://huggingface.co/nvidia/BioReason-Pro-2-9B-SFT?utm_source=chatgpt.com)

推理轨迹，我们后面可能有用

[Goodfire/BioReason-Pro-2-Hypothesis-Atlas · Datasets at Hugging Face](https://huggingface.co/datasets/Goodfire/BioReason-Pro-2-Hypothesis-Atlas?utm_source=chatgpt.com)

![image-20261130132524024](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261130132524024.png)

![image-20261130141849128](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261130141849128.png)

### 真正利用seq embedding

模型过度依赖输入 Prompt 中的文本信息，例如 InterPro 的结构域注释和 GO-GPT 的初步功能预测。

即使将 ESM3 Embedding 删除，模型仍然能够恢复相当大一部分 GO 预测结果。

**在 SFT 阶段移除 InterPro 输入，让识别蛋白质结构域和序列特征本身成为模型的学习任务。**

### 从普通 CoT 转向 Residue-level Grounded Reasoning

> 举一个教学性的例子，第一代的 Reasoning 可能是：
>
> > 该蛋白质具有跨膜结构域，因此可能参与膜相关信号传导。
>
> 第二代更希望模型产生这样的 Reasoning：
>
> > 第 55–76 位氨基酸形成潜在跨膜螺旋，第 75 位存在一个半胱氨酸，位于膜边界附近，因此该位点可能发生脂质修饰，进而影响蛋白质的膜定位。

### Block RMS Norm

归一化的单位从每个残基，变为整条蛋白质序列embedding，从而保留了每个残基的模长，使模型对氨基酸序列的应用更准确。

![image-20261130140758122](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261130140758122.png)

### RL Reward

从GO F1 变成了1代的评估指标：Kimi K3 LLM Judge

按照五个维度评价生成结果，并乘上一个长度因子。

其总体形式为：
$$
R_{\mathrm{v2}}(x,y) =R_{\mathrm{judge}}(x,y) \cdot f_{\mathrm{length}}(y)
$$

> 那GO 分数怎么办？

此外，训练RL Steps以及 数据集数量大幅减少。

### Biological Reasoning Evaluation Framework

![image-20261130141229093](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261130141229093.png)

**从推理文本中抽取事实，再对事实进行细粒度验证。**

不过，他们主要验证的是推理中的事实前提，而**不是事实之间的逻辑推导关系**

### 可解释性的反事实验证

通过改变蛋白质输入，观察模型是否相应地改变自己的生物学假设。这提供了模型预测确实依赖特定蛋白质证据的支持。

### 主要结果

官方测试集与1代不同，没法直接比

包含 6,112 个蛋白质，LLM Judge 使用其中固定的 1,000 个蛋白质进行评价

![image-20261130141434552](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261130141434552.png)

采用 LLM-as-Judge Reward 之后，即使不直接优化 GO F1，GO 预测分数仍然获得了提升

