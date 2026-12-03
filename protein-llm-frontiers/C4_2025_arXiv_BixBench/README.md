# BixBench: a Comprehensive Benchmark for LLM-based Agents in Computational Biology

## 0. 论文基本信息与研究定位

Ludovico Mitchener、Jon M Laurent 等组织 BixBench，arXiv 2025 预印本。本地版本建立 61 个实际场景与 205 道生信题，让 agent 在有数据可运行的情况下回答。

| 项目 | 内容 |
|---|---|
| 模型或系统 | GPT-4o、Claude 3.5 Sonnet |
| 方法定位 | 开放回答与可执行分析评测 |
| 数据与任务 | 61 场景、205 题 |

## 1. Background & Problem

有些生物信息问题无法靠背知识回答，例如从一组指定结果中判断哪个样本组差异最大。输入是分析场景、数据及问题，参考是完成可信分析后的短答案。一个正确终答需要先找到适当数据、执行分析，再解释输出。

## 2. Core Idea & Contribution

贡献是从实际分析场景构建可执行评测，并在开放答与多选中分开检查选项是否降低任务难度。代码盘和推理模型是已有组件。

## 3. Method

每个 capsule 含局部文件和若干问题。agent 在给定环境写或运行分析，随后依据计算过程回答。论文比较开放作答与多选，还改变选项中是否允许“信息不足”。由同一分析环境比较场景能避免用知识问答替代计算。工具执行和回答产生属于评测阶段，没有为本题库新增训练。

**代码核对**（公开树 49311180）。generate_zeroshot_evals.py 有纯题目对照入口，测试覆盖多选随机排布、响应解析和分类评分；当前仓库与本地预印本的全部评估配置是否同版仍需核对。 [版本源码](https://github.com/Future-House/BixBench/tree/49311180bdacb324c596f2e07596c126f2004008)

## 4. Experiments

| 项目（本地版本 §4、Fig. 4–5） | 结论 |
|---|---|
| 题量 | 61 个 capsule，205 道有参考的开放问题 |
| GPT-4o 与 Claude 3.5 Sonnet | Claude 在开放式设置更强，最佳结果约 21% |
| 多选含拒答 | 两模型非常接近随机，常选信息不足 |
| 多选移除拒答 | 分数高于随机 |
| 五轨迹多数票 | 两种拒答口径下未看到明显随票数改善的趋势 |

表 1 给出和 ScienceAgentBench 等在作业规模和评分口径上的区别。旧版本约 17% 的数字不应与本地这版混用。多选高分意味着可能可以利用候选范围，开放评分能更好观察生成正确答案的能力。

Fig. 4 的关键负对照是多选条件下仅用题目、不让模型读分析 notebook 的强基线。即使执行轨迹的模型表现上升，也未超过该纯题目先验线。作者推测选项可让模型从先验知识作答；若要证实计算真的有用，应额外检查结果随输入数据扰动是否一致改变。

## 5. Limitations & Critical Analysis

题目和参考答案可含歧义，真实 notebook 也会引入依赖环境和复现问题。评测只看短答案时，不能说明经过了可靠操作。Published benchmark 与 Verified-50 独立子集需分别标注。

## 6. Research Insights & Potential Extensions

给最终答案加中间产物验证，同时保留可验证的正确拒答条件。固定执行预算，分别报告找错数据、执行失败、算对但表述错误的比例。

## 7. 综合评价与后续阅读重点

用于理解 scientific agent 基准的任务单元。核心见 §3–4 和 Fig. 4–5，和 C3 的产物级检查一起看。

### 文献版本与原文

arXiv 2025 预印本。[本地 PDF](<BixBench： a Comprehensive Benchmark for LLM-based Agents in Computational Biology.pdf>)（16 页） [论文来源](https://arxiv.org/abs/2503.00096)。

笔记中的样本数和结果以本地 arXiv PDF 为准，其他修订版的数字会变化。
