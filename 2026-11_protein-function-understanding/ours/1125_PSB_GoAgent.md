# LLM Agent Based Protein Function Prediction

> 研究团队
>
> KAUST，Bio-Ontology Research Group
>
> 发表情况
>
> Pacific Symposium on Biocomputing（PSB 2026）
>
> 核心任务
>
> 蛋白质 GO 功能预测
>
> 研究类别
>
> Agentic Protein AI
>
> Agent 框架
>
> CAMEL-AI
>
> Agent 基座
>
> Gemini-2.0-Flash、GPT-4.1 nano
>
> 蛋白质模型
>
> ESM-2 + MLP
>
> 后训练
>
> 有监督训练 MLP，无 LLM SFT 或 RL
>
> Agent 架构
>
> Single Agent + Tool Calling

**传统的GO多标签预测任务**，给定一个序列，对所有候选GO标签，输出预测分数。

agent**接收 传统的基于embedding的GO标签模型的预测结果，对已有预测进行二次审核及修正**。

值得注意的是，**所有序列都来自经过人工审核的 UniProtKB/Swiss-Prot**。每个测试蛋白质都已经具有数据库身份，作者是在试图纠正数据库里的GO 标签分数，例如进行补全。这看起来太蠢了。

### Background

传统的蛋白质功能预测办法是Foundation Model + Classifier，存在如下不足：

- **Static Prediction：** 模型训练完成后，信息整合机制基本固定，难以直接利用新发表的生物学研究成果。
- **多源证据整合不够灵活：** 不同蛋白质的功能可能需要依赖不同类型的证据，固定的融合模型不一定能够灵活判断各类证据的可靠性。
- **缺乏可解释性：** 模型能给出预测分数，却难以说明为什么某个蛋白质具有某项功能。
- **缺乏显式的生物学推理：** 例如某项功能只可能存在于特定物种中，但普通分类器未必能够显式应用这种约束。

而使用Agent能够调用外部工具，且可以显示输出思维过程，适合作为二次审核者，执行事后处理



### Method

#### 前置GO预测模型

二者的等权加和：

（1）ESM-2 + MLP

（2）基于 DIAMOND 进行同源性预测。利用 DIAMOND 在训练集中寻找相似的蛋白质集合，然后根据序列比对的 bitscore，对这些蛋白质的真实功能进行加权投票。

> 看起来不是很靠谱啊

#### Agent循环

##### 工具 **InterProScan**

可以利用已有的蛋白质家族、结构域模型及序列模式，对新序列进行分析，输出候选 GO Terms

> 我们或许也可以整合许多现成模型，做成工具？但如果出现冲突了该怎么办？

##### 工具 **GO Information Tool**

接受一个 GO ID，然后返回该 GO term 的相关信息

##### 工具 **Taxon Constraints Tool**

返回当前物种（因为当前序列在数据库里是已知的）对应的两组 GO terms：

- `in_taxon`：与该分类群相关的功能限制。
- `never_in_taxon`：禁止出现在该分类群中的功能。

最终分数更新也完全是LLM自己拍脑袋决定，直接生成任意浮点数。



工具最好能够直接根据输入序列，给出能够缩小不确定性的信息。之后，Agent还应当能够根据新的结果，动态规划下一步行动，提出新的假设。



### Experiment

实验结果很不理想，几乎和前置GO预测模型差不多。

似乎没有真正的 Agentic Ablation。

此外，没有评测agent行为，例如工具使用次数，LLM输出的自然语言的生物正确性，是不是在胡说八道。

这文章不靠谱。