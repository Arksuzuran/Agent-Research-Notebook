# **BioAgent Bench: An AI Agent Evaluation Suite for Bioinformatics**

> | 基本信息             | 内容                                     |
> | -------------------- | ---------------------------------------- |
> | 发表信息             | ICML 2026（附件首页标注为会议论文集）    |
> | 研究领域             | Bioinformatics Agent、Agentic Evaluation |
> | 核心贡献             | 生物信息学端到端 Agent 评估框架          |
> | Benchmark 规模       | 10 个完整生物信息学任务                  |
> | 是否提出新模型       | 否                                       |
> | 是否进行模态对齐     | 否                                       |
> | 是否进行 SFT / RL    | 否                                       |
> | 是否具有动态交互环境 | 是                                       |
> | 是否评价中间执行过程 | 是，但主要通过中间产物间接评价           |





## Background

（1）传统 Benchmark仅限于对静态结果的评价，而对模型的规划、工具使用等则没有评判。

（2）模型中间的推理过程是有必要的，可能结果全对过程全错

> 这一点是必要的，我们在 ProtSetAnnoBenckmark 已经见过了，agent 可能过分信任某些证据，从而做出错误的推理。



## Contribution

针对 通用 coding agent（codex，claude），给出了：

（1）10个 Benchmark

（2）通过中间过程文件，评估整个 pipeline

（3）通过数据损坏、干扰文件、冗余 Prompt 和重复运行，评价 Agent 在非理想环境下的可靠性

> 竟然敢直接评价 codex 大人
>
> 这个任务看起来似乎非常开放，到底该如何评价？
>
> 评价通用Coding Agent 的意义在哪里？目前好用的就那几家啊



## Method

整体框架如下，Figure1画得太烂了。

我们评测的对象是 coding agent，输入为任务、待处理数据、参考数据库

> 允许自由地联网、安装软件、写代码等

输出的是任务结果，以及agent 为了完成任务而搭建的小工程项目。这二者都是后续 Evaluation Agent 的输入对象。

![image-20261202181018875](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261202181018875.png)



## Benchmark

![image-20261202182857850](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261202182857850.png)

### **Evaluation**

##### **Pipeline Completion Rate**

整个科研流程完成了多少，完成的步骤数和所需的总步骤数，都是由 GPT-5.1 作为 LLM Judge 进行判断的

**总步骤数让 LLM Judge 根据实际 Pipeline 估计**

**LLM Judge**的输入包括：原始任务三件套，Agent的小项目，Agent的输出，答案及评价规则

输出应当是一个结构化JSON：

![image-20261202203946515](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261202203946515.png)

> LLM Judge本身就不那么稳定，而且作者似乎完全没有人工评估环节



### Robustness

故意破坏工作环境中的某些要素，看看 Agent的结果是否稳定。

![image-20261202204402290](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261202204402290.png)



## Experiment

### **Experiment 1：不同模型的 Agentic Performance**

![image-20261202204429884](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261202204429884.png)

开放权重模型更容易陷入重复的错误修复循环，或者在任务尚未完成时提前终止。



### **Experiment 2：Planning Ability**

开放权重模型的性能不足，究竟是因为缺乏生物信息学领域知识，还是因为多轮 Agent 执行能力不足。

![image-20261202204619551](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261202204619551.png)

规划能力与真实任务完成能力存在正相关，但并不是决定性的关系



### **Experiment 3：Harness 对模型性能的影响**

![image-20261202204713582](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261202204713582.png)

Harness 对模型的影响甚至可能超过模型自身的差异。

### **Experiment 4：多次运行的结果稳定性**

同一个 Agent，面对完全相同的输入数据和研究任务，多次运行后可能给出差异巨大的科研结论。

即使 Agent 选择的工具完全一致，其具体的算法参数选择也可能不一致。

###  **Experiment 5：扰动环境下的鲁棒性**

几种典型的错误行为：

**第一，Agent 并没有真正理解数据的生物学含义。** 例如，在比较基因组任务中，Agent 仅通过文件后缀匹配来选择数据，因而错误地引入了不相关物种的基因组。

**第二，Agent 具有过强的任务完成倾向。** 有些 Agent 明明识别出了数据损坏，却仍然试图绕过错误并继续执行 Pipeline，而不是明确指出当前数据不支持可靠分析。因此，7/10 的异常识别率并不意味着 7/10 的任务都得到了正确处理。

**第三，Agent 容易受到冗余上下文的干扰。** 某些任务在加入大量无关背景后，Agent 不再有效调用工具，而是不断重复和改写任务要求，最终提前终止。