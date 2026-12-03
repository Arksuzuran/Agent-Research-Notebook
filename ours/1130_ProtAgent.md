# ProtAgent: Post-Training Compact Protein Tool Agents with Interaction-Level Credit Assignment



ReAct 式 Protein Agent，模型无需对齐到蛋白质模态，生物信息通过外部工具获取，并以自然语言 context 的形式进入LLM。

基于PFUA，在此基础上将在线大模型更换为了本地的Qwen3-8B小模型，使用SFT + On-policy RL 进行训练。

这篇虽然真的做了 Agentic RL，但完成度较低，我们还不如抄ProtoCycle

![image-20261130210139623](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261130210139623.png)

## Background

（1）PFUA依赖在线大模型，在线大模型并没有进行专门的针对蛋白质环境的训练

（2）这条是针对BioReasonPro1的：如果仅使用最终答案的 ROUGE 等指标作为 RL Reward，那么一整条 Agent 轨迹中的正确工具调用、错误工具调用、重复调用，都可能获得相同的奖励权重，RL效果不会好。



## Method

### Tools

![image-20261130212621820](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261130212621820.png)

> 这是PFUA的，一共只有四种工具：
>
> | 工具                 | 作用                                     |
> | -------------------- | ---------------------------------------- |
> | Basic Properties     | 计算蛋白质序列长度、疏水片段、低复杂度等 |
> | MMseqs2 + Swiss-Prot | 检索同源蛋白，并取得已有功能注释         |
> | Pfam HMM Scan        | 识别保守结构域与蛋白质家族               |
> | TMbed                | 预测跨膜区域与拓扑                       |
>
> 工具并不一定意味着好。

### Training

#### SFT 

冷启动，让 Qwen3-8B 熟悉整个 Harness，而不是让它单纯记忆蛋白质知识。

损失就是 Next Token Prediction

#### On-policy RL

每 batch 共8条数据，每条数据4 rollout，每个rollout 最多交互4轮。

##### **Step-Level**

直接使用强化学习中经典的 Reward-to-Go，也就是从当前时间步开始计算未来累计奖励：
$$
 G_t=\sum_{j=t}^{T}\gamma^{j-t}r_j 
$$
本文主实验取 gamma=1。

因此，后面的 Reward 会影响之前的 Action，但前面的 Reward 不会再影响后面的 Action。

没有使用 XRPO, 没有使用Teacher Model

最终损失：

![](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261130213610910.png)

##### **Action Reward**

每次工具调用后，环境根据调用行为直接赋予奖励。

![image-20261130213141209](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261130213141209.png)

> 这个工具奖励类似 ProtoCycle，只不过这篇是蛋白质设计的。下面是ProtoCycle的符合奖励：
>
> ![image-20261130215522165](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261130215522165.png)
>
> 然而，缺少了对思维过程的监督（Reflection Reward），这篇完全没有监督中间的推理过程



##### **Terminal Answer Reward**

![image-20261130213239284](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261130213239284.png)



## Experiments

### Dataset

### SFT

![image-20261130212809905](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261130212809905.png)

#### Closed-loop OOD-1000

数据本质仍然是三元组：
$$
(\text{Protein Sequence},\text{Question}, \text{Reference Answer})
$$
![image-20261130215746418](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261130215746418.png)

#### PFUA 发布的 Mol-Instructions 100 条测试子集



### Metric

##### **Annotation Coverage Success**

以0.5为界的二值化token覆盖率

> 甚至还不如ROUGE呢

![image-20261130214101307](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261130214101307.png)

##### ROUGE-1 / ROUGE-L Recall



### **Experiment 1：小模型能否超过大型在线模型**

**Baseline：** 所有模型在相同的工具接口、Prompt、交互预算和评分器下进行测试，但本地模型与 API 模型的采样配置不同

ProtAgent-8B ≈ GPT-5.5

![image-20261130214234575](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261130214234575.png)

### **Experiment 2：SFT、RL 和工具分别有多大作用**

SFT 能够有效教会模型如何使用工具，进一步进行 RL 可以显著提高其任务表现。移除工具后，模型能力大幅下降，说明模型确实依赖外部工具获取信息。

但**没做仅有工具，没有 Agent 的实验**。

![image-20261130214327545](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261130214327545.png)

### **Experiment 3：Step-Level Credit Assignment 是否有效**

有效，我们后续可以借鉴一下

![image-20261130214453972](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261130214453972.png)

### **Experiment 5：Agent 的工具调用行为是否得到改善**

ProtAgent 比 DeepSeek 更懂得直接调用工具。但说明不了别的.

Grounded-citation Rate 可以理解为**答案中的引用能够在当前 Agent 轨迹实际获得的工具证据中找到依据的程度**。

![image-20261130214905223](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261130214905223.png)

### **Experiment 6：与 PFUA 及传统蛋白质大模型的比较**

在PFUA 的 100 条测试集上

没打过PFUA Qwen3Max

![image-20261130215025116](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261130215025116.png)



## Conclusion

（1）Metric 方面，核心评价指标仍然是文本相似度，使用的是 Token Recall 的二值化指标。虽然额外评价了工具调用行为与 Grounded-citation Rate，但没有我想看的，针对 Biological Reasoning 正确性设计评价指标。

（2）Agent 设计方面，类PFUA的 ReAct 式多轮工具交互。没有显式监督 Reasoning 过程，即没有强制要求模型遵循某种思维范式（例如提出假设，调用工具，重新构思假设）。Reasoning 过程仅通过在构建 SFT 数据时，要求Teacher Model遵循某种范式，以教给模型。

（3）Reward 方面，没有具体 Reward设计项的消融，只有 RL 策略的消融。并且也没有监督 Reasoning 的内容正确性。

（4）数据方面，相比 PFUA 似乎没什么贡献，主要源于已有静态蛋白质注释任务，虽然构建了动态工具交互环境，但没有专门设计需要多步科学推理的任务及其轨迹数据

