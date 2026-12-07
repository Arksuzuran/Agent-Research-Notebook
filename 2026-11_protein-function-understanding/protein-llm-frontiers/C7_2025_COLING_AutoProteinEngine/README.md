# AutoProteinEngine: A Large Language Model Driven Agent Framework for Multimodal AutoML in Protein Engineering

## 0. 论文基本信息与研究定位

Yungeng Liu、Zan Chen、Yu Guang Wang、Yiqing Shen 的 AutoProteinEngine 发表于 COLING 2025 Industry Track。用户提供带标签的蛋白数据与自然语言目标，系统组织基于序列或结构的分类、回归工作流。

| 项目 | 内容 |
|---|---|
| 模型或系统 | LLM 与蛋白预测器 |
| 方法定位 | Agentic Inference 与 AutoML |
| 数据与任务 | Brazzein 分类、STM1221 回归 |

## 1. Background & Problem

任务产物是一个可用预测模型及评测结果。示意为从蛋白及实验甜味标签学习分类；回归则预测连续值。已有 AutoML 擅长搜索参数，但仍要有人明确标签、数据格式和模型选择。

## 2. Core Idea & Contribution

贡献是把语言理解、模型选择和超参数搜索组成一个面向领域用户的界面。蛋白编码器和自动调参属于已有技术。LLM 在此承担工作流组织，模型训练由所选预测器完成。

## 3. Method

用户的目标和文件 → LLM 辨认序列、结构、标签及任务类型 → 调用既有建模组件 → 训练并比较候选配置 → 返回报告。Fig. 2 展示从数据上传到结果解释。用户改变分析要求可以影响后续任务指派。分类标签与连续标签对应不同目标；本文的调参收益来自搜索候选配置。论文没有训练工具策略的报告。

**代码核对**（公开树 7ab783a1）。main.py 有文件结构识别、任务判断、超参数和 AutoML 入口，AutoML/classification.py 有阈值查找及训练入口。由此可分开定位 LLM 的任务解析和预测器的训练逻辑。 [版本源码](https://github.com/tsynbio/AutoPE/tree/7ab783a17412882009fea3922ec0912d4b0075a8)

## 4. Experiments

| 表 1–2（PDF 6） | 甜味 F1 | 甜味准确率 | 酶回归 RMSE | 酶回归 R² |
|---|---:|---:|---:|---:|
| 零样本 | .4764 | .6917 | .4862 | .5663 |
| 手工微调 | .5709 | .9137 | .3579 | .5965 |
| AutoPE 无调参 | .6396 | .7988 | .4029 | .6153 |
| AutoPE 有调参 | .7306 | .8908 | .3488 | .6805 |

分类基于 435 条 Brazzein 记录，回归 234 条测量。与无自动调参相比，F1 增 .091，R² 增 .0652。手工的分类准确率仍高于完整系统。指标分别侧重精召、正确率、回归误差和解释方差。多个指标方向不同，论文中的“最好”需要对应具体列。

## 5. Limitations & Critical Analysis

仅两项任务且样本很小，难说明对不同蛋白家族或任务都有效。自动搜索有额外成本，手工模型如果给同样搜索预算可能改成绩。变体相似性可能使切分更容易，需在重现时审计。

## 6. Research Insights & Potential Extensions

增加一组等时间和等候选次数的固定 AutoML，对比 agent 是否减少了解析任务和选择方法的工作。报告错误识别标签、校验切分和解释结果的频率。

## 7. 综合评价与后续阅读重点

适合看自然语言如何成为 AutoML 接口。§2、Fig. 2、表 1–2 比只看最高结果更有信息。

### 文献版本与原文

COLING 2025 Industry Track。[本地 PDF](<AutoProteinEngine： A Large Language Model Driven Agent Framework for Multimodal AutoML in Protein Engineering.pdf>)（9 页） [论文来源](https://aclanthology.org/2025.coling-industry.36/)。
