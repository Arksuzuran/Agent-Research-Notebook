# **Benchmarking Agentic Large Language Models for Complex Protein-Set Functional Annotation**

> | 作者               | Xiaoyu Zhang，California State University San Marcos         |
> | ------------------ | ------------------------------------------------------------ |
> | 发表情况           | 附件为 2026 年 4 月 21 日发布的 bioRxiv 预印本               |
> | 研究方向           | Agentic Protein AI、Agentic Evaluation                       |
> | 核心任务           | 蛋白质集合的功能注释及生物学相关性判断                       |
> | 模型               | Claude Opus 4.7、GPT-5.4                                     |
> | 多模态对齐         | 无                                                           |
> | SFT / Agentic RL   | 无                                                           |
> | 自研 Agent Harness | 无，使用现有通用 Agent                                       |
> | 代码与数据         | [GitHub Repository](https://github.com/xiaoyu12/agentic_function_annotations?utm_source=chatgpt.com) |
> | 原文               | [bioRxiv](https://doi.org/10.64898/2026.04.18.719404?utm_source=chatgpt.com) |

这篇工作很有意思，直接使用现成的 claude code 或者 codex，根据本地工具计算好的四种生物学证据，判断蛋白质同源组（73组，共1.7K seq）的生物学功能，以及是否有证据表明其参与钙化过程。

但本质上这只是一次小型的探索，没有做Benchmark，都是基于作者的人工评判，并非严谨的paper



## Method

![image-20261201135400945](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261201135400945.png)

### Agent

| Agent           | Backbone        | Scientific Skills | 本地文件及 Shell 环境 |
| --------------- | --------------- | ----------------- | --------------------- |
| Claude App      | Claude Opus 4.7 | 无                | 无本地代码执行环境    |
| Claude Code CLI | Claude Opus 4.7 | 有                | 有                    |
| Codex App       | GPT-5.4         | 有                | 有                    |

> Prompt 非常朴实无华，完全依赖自带的harness。
>
> The folder `Orthogroups.calcifying_loose_fastas` contains the FASTA files of selected orthogroups. Please annotate the biological functions of each orthogroup and check their relevances to calcification, based on `blast_out`, PFAM domains in `hmm_out`, `deeptmhmm_results` and `signalp_results` in the folder. Generate additional data if necessary.



### Tools

主要使用了四种生物信息学工具，前三种和 PFUA 的类似。

| 工具                | 输入       | 输出                           | 作用                               |
| ------------------- | ---------- | ------------------------------ | ---------------------------------- |
| BLASTP + Swiss-Prot | 蛋白质序列 | 同源蛋白、功能注释、E-value 等 | 获取已知同源蛋白的功能信息         |
| HMMER + Pfam        | 蛋白质序列 | 蛋白质结构域、家族及匹配显著性 | 判断蛋白质可能具备的功能           |
| DeepTMHMM           | 蛋白质序列 | 跨膜区域及膜拓扑预测           | 判断蛋白质是否具有跨膜结构         |
| SignalP             | 蛋白质序列 | 信号肽预测                     | 判断蛋白质进入特定分泌途径的可能性 |



## Experiment

没有严格的评分器或者 LLM-as-Judge，主要是人工结合原始证据进行审核，其实没有真正的Ground Truth。

#### **Experiment 2：Agent 的重复运行是否稳定**

**统一模型的预测标签**。由于不同 Agent 输出的自然语言标签不完全相同，作者将钙化相关性统一映射至四个有序等级：高 中 不确定 低

![image-20261201141841329](https://arksuzuran.oss-cn-beijing.aliyuncs.com/img/md_img/image-20261201141841329.png)

容易看出，可复现性（稳定性，或者说）并不理想。

作者觉得不应当直接使用单次 Agent 运行的输出作为最终科研结论。

不过cc + skills 在high 和 moderate的判断上还算稳定，至少说明 **harness 层面的能力扩展是有用的**，我们还有的做。

这个**重复运行稳定性的评测**，可以纳入我们的评价体系。

#### **Experiment 4：Agent 的错误究竟来自哪里？**

作者发现，Agent 最常见的问题并不是直接编造不存在的数据，而是 **Overinterpretation of Evidence（过度解读真实证据）**

即把某项证据，当成了某个较强结论的充分条件，从而推导过于自信。

这个**证据获取、证据理解、推理合理性**的评测，可以纳入我们的评价体系。

