# ProtoCycle: Reflective Tool-Augmented Planning for Text-Guided Protein Design

## 0. 论文基本信息与研究定位

Yutang Ge、Guojiang Zhao 等的 ProtoCycle 发表于 Findings of ACL 2026。它研究文本需求如何经由多轮规划和外部反馈改善设计决策。这里与蛋白功能理解最相关的是反思、停止与评测对照。

| 项目 | 内容 |
|---|---|
| 模型或系统 | LLM planner |
| 方法定位 | 多轮规划、Agentic SFT 与 RL |
| 数据与任务 | Mol-Instructions、CAMEO |

## 1. Background & Problem

输入是自然语言目标，输出是系统提出的候选。参考有天然候选和计算度量；折叠可信度与实际功能是两类独立问题。模型草拟一个计划通常比确保最终产物满足目标容易，因此作者让模型在执行后看反馈再决策。

## 2. Core Idea & Contribution

贡献是将计划、反馈、显式反思与继续或停止结合，再以固定工作流作对照。SFT 和 GRPO 是已有训练方法，用于改变何时重审证据及采取动作。

## 3. Method

高层数据流可理解为目标 → 计划 → 环境产物及评分 → 复核 → 后续动作或结束。状态包括当前目标和观察，动作包括执行一个高层选择或终止。SFT 从示范轨迹学习使用协议，在线 GRPO 对同一任务的完整轨迹做相对优化，关注终端表现和流程约束。训练和推理沿用相近的状态、观察及终止方式。工具可给出候选与评分，模型负责选下一步。研究主线可迁移的部分是利用已知证据验证结果，并据此决定追加检查。

## 4. Experiments

| 表 3，PDF 7，CAMEO 设置选列 | pLDDT | ProTrek | 关键词召回 |
|---|---:|---:|---:|
| Pinal | .75 | 11.78 | .39 |
| ProDVa（CAMEO） | .82 | 11.05 | .36 |
| ProtoCycle-SFT | .78 | 9.08 | .48 |
| ProtoCycle-RL | .80 | 11.17 | .59 |

原表另有 Natural 和其他训练来源。RL 对 SFT 的关键词召回提高 .11，计算结构指标仅提高 .02，ProTrek 分低于 Pinal。§4.4 使用同一工具环境比较固定流程、无显式反思版本和训练后的策略。这能验证反思及训练的附加值，但比较时仍需注意不同路线实际执行预算。Mol-Instructions 和 CAMEO 输入样式不同，应分别解释。

### Mol-Instructions，独立于上述 CAMEO（表 2，PDF 7）

| 选取对照 | pTM ↑ | pLDDT ↑ | PAE ↓ | ProTrek ↑ | Retrieval ↑ |
|---|---:|---:|---:|---:|---:|
| ProDVa | .765 | .800 | 8.761 | 12.037 | .730 |
| Pinal | .792 | .825 | 7.768 | 14.162 | .807 |
| ProtoCycle-SFT | .734 | .807 | 10.200 | 12.502 | .840 |
| ProtoCycle-RL | .775 | .822 | 8.543 | 14.681 | .936 |

原表还有通用 agent 基线、序列困惑度、重复及 EvoLLaMA。在 Mol-Instructions 的三切分平均里，RL 提升了文本匹配和检索指标，Pinal 的结构相关三列更好。pLDDT 侧重局部结构置信度，pTM 反映整体一致性，PAE 衡量预测位置之间的相对误差。这四行足以解释训练收益如何随指标改变方向。

## 5. Limitations & Critical Analysis

代理指标可以衡量折叠置信或文本一致性，实际实验性质需独立验证。回报和评测如果使用高度相关的代理评分，容易把评分器偏好当成实质泛化。官方实现未独立审计。

## 6. Research Insights & Potential Extensions

迁移到功能注释：固定证据源，比较一次性结论、允许复核但没有训练、以及从纠错示范训练的判断器。用证据冲突或隐藏部分支持资料的案例，独立打分是否正确改判。

## 7. 综合评价与后续阅读重点

适合作为反思与执行预算控制的旁路阅读。优先看 §3.4、§4.4 和主结果的不同指标。

### 文献版本与原文

Findings of ACL 2026。[本地 PDF](<ProtoCycle： Reflective Tool-Augmented Planning for Text-Guided Protein Design.pdf>)（25 页） [论文来源](https://aclanthology.org/2026.findings-acl.763/)。
