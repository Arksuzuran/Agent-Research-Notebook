# ProtoCycle：Reflective Tool-Augmented Planning for Text-Guided Protein Design

> 发表情况
>
> Findings of ACL 2026
>
> 研究团队
>
> 上海交通大学数学科学学院、深势科技、中国科学技术大学、AI for Science Institute
>
> 核心任务
>
> Text-guided Protein Design
>
> Agent 底模
>
> Qwen2.5-7B
>
> 后训练方式
>
> SFT + Online GRPO
>
> RL 框架
>
> OpenAgentRL，基于 veRL
>
> 核心技术
>
> Tool Calling、Multi-turn Rollout、Reflection、Reward Shaping
>
> 官方代码
>
> [GitHub – ProtoCycle](https://github.com/huggggoooooo/ProtoCycle?utm_source=chatgpt.com)

这篇和ORI一样，是 Protein Design，姑且作为借鉴。

最值得借鉴的在于，**静态合成动态轨迹数据，harness构建（工具的提供，思维过程的规定），以及SFT+RL（这一步似乎是影响最小的？）**



## Idea

针对垂直领域进行环境构建与Agent post-train：

构建了真实的蛋白质检索、编辑和评估工具环境，采用GPT4o的多轮工具交互轨迹合成，进行多轮交互与 GRPO优化。

> Protein Design 正好就是我们的 Protein Understanding 反过来，给出自然语言描述的宏观功能需求，输出符合要求的微观蛋白质序列



## Background

#### Plan–Execute Gap

通用LLM**不擅长直接生成具体的蛋白质序列，但擅长理解蛋白质设计需求，指定设计方案**。

事实上，人类专家也不会凭空写出一条完整的氨基酸序列，而是首先寻找合适的已有蛋白质作为基础，进行局部设计，再通过各种工具评价结果，并不断调整设计方案。

我们完全可以把人类专家的这种pipeline抽象为agent环境。

![image-20261125164010420](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261125164010420.png)



## Method

### Agent设计

进行多轮工具调用，每轮都包括：

（1）分析与反思：针对上一轮的结果，分析原因与未满足目标。对于第一轮，是拆解需求，制定整体计划。

（2）计划：如何制定本轮的方案

（3）执行：生成格式化的工具调用指令与相应参数。一轮只允许调用一个工具。

（4）观察：接收工具调用结果，作为下一轮（1）的输入。

![image-20261125164402904](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261125164402904.png)



### Training

**全参数训练**，分为两阶段：

#### Cold-start SFT

5 条专家示范 → GPT-4o → 2,000 条多轮轨迹

学会工具调用、输出格式及初步反思。

需要注意，人工合成的轨迹，也应当遵循harness的硬性规则，例如每一轮的三个阶段都必须有，类似：

> 上一轮反馈；下一轮行为
>
> 工具调用失败；修改参数或切换工具
>
> 成功，但 ProTrek 低于 12；反思并重新规划
>
> 成功，且 ProTrek 高于 12；继续当前计划

人工合成的数据通过 ds 进行质量评价，丢弃较差的轨迹。

> 这里就**将静态的数据合成为动态的多轮Agent 训练数据**了！
>
> 先用teacher model 构造该 harness 下合法的轨迹（即使这个轨迹里的工具调用可能不是真实调用，或者是真实调用，但大概率不是最优解，但模型至少学到了在这个框架下该如何动弹）
>
> 然后再让模型在真实环境下工作，真正学到正确的策略。

#### Online Agentic GRPO RL

在上面所述的真实环境中执行，对同一条需求，做四次轨迹采样。

当然，优化的对象肯定是 Qwen Policy，不会去更新工具（esm2 等）的参数。

##### Reward 设计

![image-20261125170010053](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261125170010053.png)

此外，如果最终没有任何合法的 <answer>，则直接给予-0.5分。

可以看到，奖励**对于每一轮交互中的 Agent 规定动作**，以及最终的生成结果（最高ProTrek分数）都进行了奖惩，并非只以最终设计质量为目标。

> 这个可以学一学。
>
> **Reflection Reward**是怎么做的？是又引入了一个打分 model 吗？

#### 训练规模

![image-20261125170313993](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261125170313993.png)

这个数据量看起来似乎不是很大？

> 多大才算真的大？



### Dataset

#### MoI-Instruction

[zjunlp/Mol-Instructions · Datasets at Hugging Face](https://huggingface.co/datasets/zjunlp/Mol-Instructions?utm_source=chatgpt.com)

蛋白质部分来自**UniProtKB**，共505K蛋白质指令。本文只用到了 Protein Design 部分。

> 对于**Swiss-Prot**，这是主要数据源，对于**TrEMBL**，只筛高评分项
>
> 然后执行**MMseqs 序列聚类与去冗余**，90% 序列一致性阈值，优先保留注释丰富的蛋白质。因为序列类似的蛋白质，其功能可能类似，要是同时存在于测试集和训练集，就可能造成泄露。
>
> 之后提取**提取蛋白质序列与生物学注释**：GO、EC、Function、Domain、Motif 等
>
> 最后**人工模板 + GPT-3.5**：指令构建、结构化数据文本化、表达多样化

就格式来说，是：

```JSON
{
    "instruction": "<任务指令>",
    "input": "<蛋白质序列>",
    "output": "<期望模型生成的答案>"
}
```

![image-20261125170747910](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261125170747910.png)

![image-20261125170931420](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261125170931420.png)

| 任务                                  | 对应的问题                                                   | 数据量  |
| ------------------------------------- | ------------------------------------------------------------ | ------- |
| Protein **function prediction**       | **基于GO注释字段**，这个蛋白质具有什么分子功能、参与什么生物过程、位于细胞何处？ | 116,458 |
| **Functional description generation** | **基于Function字段，综合功能总述**，这个蛋白质具体是做什么的？请给出综合性的自然语言解释。 | 88,259  |
| **Catalytic activity prediction**     | 这个酶能够催化什么化学反应？并非简单地预测 EC 编号           | 54,259  |
| **Domain/Motif prediction**           | 这个蛋白质包含哪些结构域和基序？                             | 46,028  |
| **Protein design**                    | 给定功能或性质要求，生成相应的蛋白质序列。                   | 200,000 |



## Experiment

### Baseline

相同harness下的未训练通用LLM / 其他蛋白质设计范式 / 天然参考蛋白质

![image-20261125173545193](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261125173545193.png)

### Metric

![image-20261125173920142](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261125173920142.png)

其中最核心的是**ProTrek，一个三模态蛋白质基础模型**。用到了其文本编码器和蛋白质序列编码器。

计算 text embedding 和 Protein embedding 的相似度，即得到分数

> 这还是由预训练模型得到的指标，万一 ProTrek 不靠谱怎么办？

后续，作者还评估了**Agent 取得最终结果的过程是否有效**：

（1）浪费轮数 = 轮次总数 - 最优轮次

（2）最终净改进 = 最终轮次分数 - 第一轮分数

评估了一轮交互中，规定动作的贡献：

（1）**Reflection步骤是最有用的**

> 我们后续设计时，也一定要有一个总结规划的步骤

（2）`<think>`、`<plan>` 的格式，未能取得同等幅度的改善

### Result

从结果来看：
（1）**领域 Agent 后训练比单纯增大模型规模更加有效**

（2）**Online RL 带来了实质性的性能提升**

（3）**ProtoCycle 在语言对齐方面有优势，但并没有全面超过 Pinal**。Natural 似乎也不弱