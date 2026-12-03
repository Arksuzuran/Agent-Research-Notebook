# ProtRLSearch: A Multi-Round Multimodal Protein Search Agent with Large Language Models Trained via Reinforcement Learning

## 0. 论文基本信息与研究定位

Congying Liu 等的 ProtRLSearch（arXiv 2026）把序列表示和自然语言问题送入会多轮搜索的模型。其核心贡献是给检索词、工具和最终回答不同反馈。对照实验统一基座为 Qwen3-8B。

| 项目 | 内容 |
|---|---|
| 模型或系统 | Qwen3-8B |
| 方法定位 | 多轮检索 / Agentic RL |
| 数据与任务 | ProtMCQs、BioMedMCQs、MedMCQA、MedQA |

## 1. Background & Problem

给定序列、问题和选项，系统通过外部信息判断正确答案。高档任务涉及合并多种生物信息，选择题有明确参考选项。文字搜索只根据题面定位文献时可能忽略序列，单一终答奖励也不区分模型查询错了还是找对资料后解释错了。

## 2. Core Idea & Contribution

Planner–Retriever–Executor 拆分沿用常见搜索框架。特有贡献是让序列参与规划，构建 3,000 道分三级的 ProtMCQs，并用同时包含过程和结果的奖励训练。多角色在这里是功能分工，证据闭环来自同一题里的反复搜索。

## 3. Method

### 训练和推理（§III–IV）

序列与问题 → Planner 产生查询与工具意图 → Retriever 返回资料 → Executor 汇总并判断够不够 → 继续或提交。示意：先判断是否已有明确蛋白证据，若第一次查到的只是宽泛通路，再改成与题意更直接的查询。状态是当前模态信息、查询和累积证据。论文统一每轮检索的材料条数为 3。推理阶段没有训练更新。

用示意符号写奖励为 $0.5r_{Ans}+0.2r_{KW}+0.2r_{Tool}+0.1r_{Fmt}$。回答项与参考一致性有关，关键词项检查查询方向，工具项给选择反馈，格式项保证可解析。四项同时用于学习。一个路径答对仍有可能因查询词或工具行为不符合监督得到较低分。

### 模态与搜索接口（Fig. 2、PDF 3–4）

冻结的 ESM-2 一类编码器给出残基级表示，经可训练线性层映射到 LLM 的输入维度，再和题目 token 拼接。前期用 ProtLLM 的 InterPT 做序列—语义对齐。多轮运行中，Executor 会形成是否充足的结构化判断和 next_query；未满足条件时将下一条查询和序列重新组成多模态输入。规划、结果和中间判断分别序列化，便于为检索阶段计分。关键词反馈集中在最初的搜索规划，答案项用 LLM 评审器过阈值，其他项对照预设的关键词、工具或格式。把全部奖励称为可由确定性规则验证会忽略答案评审环节。

## 4. Experiments

| ProtMCQs（表 I，PDF 5） | 一级准确率 % | 二级 | 三级 | 三级 token / 时间 |
|---|---:|---:|---:|---|
| 无增强基线 | 35.7 | 30.5 | 26.1 | 493 / 12.4s |
| BioMedSearch | 61.4 | 57.3 | 48.1 | 3572 / 69.1s |
| BioReason | 58.9 | 50.6 | 47.4 | 514 / 15.9s |
| Search-R1 | 65.6 | 58.1 | 49.2 | 2935 / 32.4s |
| ProtLLM | 72.1 | 62.8 | 59.1 | 546 / 18.2s |
| ProtRLSearch | 86.9 | 77.4 | 72.5 | 989 / 24.3s |

相对三级 ProtLLM，高 13.4 点但多用 443 token。表 II 去掉 RL 的三级是 61.2%，去掉蛋白是 55.4%，支持两组设计均有作用，但未穷尽奖励各项贡献。BioMedMCQs 的整模型三档是 89.2/75.8/71.7；纯文本问题去掉序列影响相对更小。表 III 的 MedMCQA/MedQA 抽样实验分别为 90.4/87.4。波动与不同难度分开报告。

## 5. Limitations & Critical Analysis

多选准确率容易核验，无法定位环境到底贡献了哪些事实。过程奖励依赖参考的正确工具或关键词，等价搜索可能吃亏。实验中的 token 和检索耗时随模型与环境改变。当前未定位到可逐项核验的官方实现版本。

## 6. Research Insights & Potential Extensions

构造每题至少两条等价取证路线，将关键词奖励换成“获得了哪类证据”，比较等预算下选择题和开放回答的表现，再审查潜在重复与序列泄漏。

## 7. 综合评价与后续阅读重点

适合做过程奖励与模态作用的比较。复现前对齐表 I–II 的检索 K、难度和耗时口径。

### 文献版本与原文

arXiv 2026 预印本。[本地 PDF](<ProtRLSearch： A Multi-Round Multimodal Protein Search Agent with Large Language Models Trained via Reinforcement Learning.pdf>)（7 页） [论文来源](https://arxiv.org/abs/2603.01464)。
