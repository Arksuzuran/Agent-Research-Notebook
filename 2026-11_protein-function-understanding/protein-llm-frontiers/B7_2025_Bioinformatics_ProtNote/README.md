# ProtNote: a multimodal method for protein–function annotation

## 0. 论文基本信息与研究定位

Samir Char、Nathaniel Corley 等来自 Microsoft，ProtNote 正式发表于 Bioinformatics 2025。模型给定序列和功能文字，输出二者是否匹配的概率，因此可以给训练中未见过的新 GO 或 EC 描述打分。

| 项目 | 内容 |
|---|---|
| 模型或系统 | ProteInfer、E5 |
| 方法定位 | 零样本功能配对 |
| 数据与任务 | GO 随机与时间切分、EC |

## 1. Background & Problem

常规多标签预测器的输出维度绑定训练词表；新 GO 类别没有对应分类头。这里 task 为 $(s,d)\to p(y=1\mid s,d)$，$d$ 是功能定义，参考来自已整理的序列—功能关联。示意：新 GO 术语描述某类催化，模型仍能编码该名称和定义，再给每条序列打分。

## 2. Core Idea & Contribution

主要创新是把功能标签作为可替换的文字输入，并同时测试常见标签、新 GO 叶节点和 EC。序列编码、E5 文本编码与 focal loss 都是已有组件。

## 3. Method

### 训练与推理（§2、公式 1）

冻结 ProteInfer 和多语种 E5，分别编码氨基酸序列及其短名/长定义。训练联合 MLP 为序列—术语对打分；训练随机选一种描述、对标签编码加噪，对序列做保守替换，配合加权采样降低频繁标签的支配。

损失 $- (1-p_t)^2\log p_t$，正例 $p_t$ 等于模型认为配对成立的概率，负例等于不成立的概率。预测正确且很自信时权重很小；难判的对保留更多梯度。使用 Adam，计划 46 epochs，论文报告有效 batch 256、学习率 0.0003。推理对 GO 的短、长描述分别打分再取平均；EC 只用一个汇总描述。

**代码核对** [b29e17fa](https://github.com/microsoft/protnote/tree/b29e17fa308d8c0fc1d9692f705b37dff3a8cf5e) 的 ProtNoteTrainer.py 和 utils/evaluation.py 暴露训练、评价和阈值选择入口。

## 4. Experiments

表 1 的训练/验证/测试有 418,015/52,841/51,751 条记录，其中独立序列数另外统计。新标签实验比较把新定义映射至最近旧定义的 E5 或 BioGPT 基线。宏 mAP 先按标签平均精度再等权取平均，微 mAP 汇总全部样本—标签决策，常见标签的影响更大。

| §3、Fig. 2、Fig. 4（均值） | Macro mAP | Micro mAP |
|---|---:|---:|
| 监督 ProteInfer | .6417 | .9032 |
| 监督 ProtNote | .6018 | .9042 |
| 新 GO 叶节点 ProtNote | .2139 | — |
| 新 GO 叶节点 E5 / BioGPT | .1556 / .1236 | — |
| 零样本 EC ProtNote | .3062 | .3456 |
| 零样本 EC E5 | .2058 | .1107 |
| 零样本 EC BioGPT | .0961 | .0714 |

监督的宏分下降 .0399，微分接近。附图 S5 取走标签向量噪声或描述采样时监督表现可升，但零样本宏分分别下降超过 5% 和 4%，表明两个目标的最佳正则化不同。

## 5. Limitations & Critical Analysis

未注释不代表真正的负例。新术语与既有 GO 的文字接近度会改变迁移难易，候选集合的规模影响推理成本。模型输出概率，不能指出哪一段序列支撑标签。

## 6. Research Insights & Potential Extensions

可做跨快照词表评测，按文字近邻和蛋白序列近邻分别控制，并比较给领域专家的可解释证据或检索对照。对 agent 来说，匹配分适合当候选筛选信号，再以证据核对，不能直接充当真值。

## 7. 综合评价与后续阅读重点

新标签对照见 Fig. 4、补充表 S2 和附图 S5。最值得复现的是冻结双编码器加开放标签匹配。

### 文献版本与原文

Bioinformatics 2025。[本地 PDF](<ProtNote： a multimodal method for protein–function annotation.pdf>)（9 页） [论文来源](https://academic.oup.com/bioinformatics/article/41/5/btaf170/8113843)。
