# GOAgent：Tool-Orchestrating Language Agents for Protein Function Annotation

> 作者
>
> Manu Ponnapati、Brian Lynch、Joseph Jacobson
>
> 机构
>
> MIT Media Lab、独立研究者
>
> 录用情况
>
> ICML 2026 Workshop on Generative and Agentic AI for Biology，非主会
>
> 核心任务
>
> 蛋白质 GO Term 功能预测
>
> Backbone
>
> Qwen3-8B
>
> Agent 范式
>
> Multi-turn Tool Calling
>
> 后训练方法
>
> GRPO
>
> 主要数据集
>
> CAFA5
>
> 是否使用蛋白质 Encoder
>
> 否
>
> 是否进行 Agentic RL
>
> **是**

任务是GO Term预测，给定一条蛋白质序列，预测其GO Terms。

这篇真正地做了Protein Agentic RL：将LLM放在专门构造的蛋白质工具环境中，生成多轮调用轨迹，通过可验证的奖励，完成RL。

可惜任务还是有些传统，不过我们正好可以看下，agent如何做多标签分类任务。

结果来看，单纯提供工具、不进行进一步推理优化的 multiturn tool calling 蛋白质 agent 框架，似乎性能平平。



## Background

已有的goterm预测不外乎三种路线：

（1）直接在数据库里做同源检索，直接迁移相似蛋白质的goterm。但这么做对无近缘蛋白的效果有限

（2）构建蛋白质embedding，基于embedding预测功能。要么是embedding+分类头，但这么做可解释性差，且依赖训练数据；
（3）要么是想办法把embedding 信息通过内部Encoder 注入LLM，即多模态蛋白质大模型，但这么做还需要训练专门的跨模态模型。



所以作者提出基于multiturn tool calling agent的范式：不再依赖embedding，而是让通用LLM像一个researcher一样，多轮自主调用专业的生信工具（专业模型被封装在这一层），直接在自然语言层面理解工具返回的证据，最终推断蛋白质功能。



## Method

多轮工具调用，所谓RL的动态环境，就是把多种静态工具放到不同轮次，让Agent思考、调用、总结。

Qwen3 本身具备 Reasoning 能力，可能自发地在工具调用之间产生 CoT，但是作者没有强制其做类似PFUA的提出假设->验证假设->总结流程。看起来就是完全让模型自由发挥了。

#### 1.序列本身的性质分析

结果已经预先计算完成，实际实现时就是查库。

作者说用到了**Sandbox Agent**？

> **Function Calling Agent**
>
> 预定义好模型所需的工具，然后在prompt里告知模型，工具的功能、调用方式和返回格式。
>
> 这个对工具的理解+调用能力，在通用后训练里就由 Qwen 实现了。
>
> 此外，对于工具返回的结构化JSON，可以由固定程序转化为自然语言，返回模型。
>
> **Sandbox Agent**
>
> Sandbox Agent 的自由度更高，类似Coding Agent。它不再仅仅调用预定义的蛋白质分析接口，而是获得相关数据文件，自行编写并执行分析代码。

![image-20261127125843557](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261127125843557.png)

#### 2.Go Tools

这样就不用模型本身记住Go Terms了。

这个很基础，仍然是RAG的思想，但感觉比较有用。我们在训练时，可以提取所有常识知识为Tool，这样可以缩小RL优化的负担。

![image-20261127121928008](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261127121928008.png)

#### 3.Terminal Action

终止动作。



### GRPO

##### 数据规模

数据规模似乎不是很大。假如要调用AlphaFold，且一个蛋白1分钟，那1500个蛋白也就是1天左右的预计算时间。

![image-20261127122146217](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261127122146217.png)

##### 奖励函数

我怀疑作者根本没有考虑专门优化推理过程（强制reasoning和理解工具的输入输出格式），因为我看到奖励函数里并没有相关项。

也就是说，推理过程相当自由，且只受到最终结果反馈回来的隐式监督，并没有刚性的约束。

当然，作者也几乎没有研究过推理过程本身的质量（工具是否调用成功？毕竟是靠llm自己写代码；CoT是否合理？证据理解是否正确？）。

或许作者通过SFT+合成数据做了冷启动？但我没看到方法，也没看到数据。

![image-20261127123458572](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261127123458572.png)

**Go Terms指标**

SimGIC 和 BMA-Lin。

主要是不同Go Terms之间存在树状相关性，仅精准匹配的惩罚过重。例如有的Terms可能是“半对”，判断出来这些Terms也应当少量得分。

> 本质上是在细化、连续化、密集化奖励，以避免rollout间奖励雷同



## Experiment

#### 作者提出的指标

Agent > Tools without GRPO ≈ Qwen3-14B

#### CAFA指标

和无工具的14B模型似乎没有太大区别

![image-20261127124239924](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261127124239924.png)

#### Domain-level GO Annotation

将功能关联到蛋白质的结构域

![image-20261127124819980](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261127124819980.png)

> **什么是蛋白质中的结构域或功能区域？**
>
> 可以粗略地理解为蛋白质序列中负责某种特定结构或功能的一部分，但严格来说，**结构域（Domain）不只是一个氨基酸子序列，更是一个相对独立的三维结构单元**。
>
> 由于蛋白质会发生三维折叠，一级序列中距离很远的氨基酸也可能在空间中彼此接近。因此，一个功能区域甚至一个结构域，都不一定对应连续的氨基酸子序列。
>
> ![image-20261127130229577](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261127130229577.png)



#### 相比PFUA漏的消融

能否考虑一次性把工具的所有输出静态地拼接在一起，以oneshot的方式一次喂给模型？以验证在信息量相同的前提下，模型多步推理的作用。



## Dataset：CAFA5

[CAFA 5 Protein Function Prediction | Kaggle](https://www.kaggle.com/competitions/cafa-5-protein-function-prediction/data?utm_source=chatgpt.com)

类似VCC的一个蛋白质功能预测竞赛，CAFA是一个多代的Benchmark。

其任务是**依据（蛋白质序列，物种信息）以及GO图，预测蛋白质对应的GO Terms**。

序列取自 UniProtKB 数据库。

训练集是已有实验注释的蛋白质，测试集蛋白质可能没有完备的实验注释，甚至完全没有实验注释，参赛者需要预测（补全）这些蛋白质的Go Terms。

采取**Temporal Split（时间划分）**，竞赛截止后，以UniProtKB 新增实验性功能注释（当然也可能完全没有更新，更新的注释可能也不全）作为Ground Truth，然后进行评分。

每条样本都是一个**（seq，物种，GO Terms）**三元组。举例：

![image-20261126143622261](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261126143622261.png)

评测指标：

![image-20261126143706858](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261126143706858.png)







> 关于工具，第一类Sequence & Structure Tools，是否几乎都是本地部署好的专门预测模型？
>
> 大模型tokenizer实际接收的输入长什么样？都要遵循System：<预先设定好的系统提示词>
> User：<用户真正的输入> 这种格式吗？其中System：，User：这种文本也会真的进入tokenizer吗？还是说在大模型之前，还有一个输入的处理层？
>
> 什么是蛋白质中的结构域或功能区域？是蛋白质中的一个氨基酸子序列吗？
>
> 关于Agent循环，作者在Agent调用工具之间，有没有尝试强迫模型进行分析推理环节？还是完全放任模型自己发挥，只要本轮最后调了工具就行？
>
> 此外你提到，作者给 Agent 提供 Sandbox 和相关数据文件，让 Agent 自己编写并执行分析代码。那么模型是如何熟悉、读懂工具的格式化输出的？又是如何学会编写合法的工具调用代码的？这些认知是后训练形成的吗？有没有专门进行环境预热（例如先用SFT让模型学会怎么调工具、读工具的输出）？还是说这些都依赖prompt告知+模型自带的基础能力？
>
> 对于上面两个关于Agent循环的疑问，我怀疑作者根本没有考虑专门优化，因为我看到奖励函数里并没有针对推理中间过程的相关项。
>
> 最后，本文只在输出结果上评判了Agent，而没有评判其中间推理结果的好坏（比如编写的代码能否正确地调用工具，其结合工具输出的推理又是否合理），对吗？