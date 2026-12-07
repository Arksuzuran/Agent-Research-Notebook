# GenEnv: Difficulty-Aligned Co-Evolution Between LLM Agents and Environment Simulators

## 0. 论文基本信息与研究定位

Jiacheng Guo、Ling Yang 等（Princeton、Columbia 等）的 GenEnv 是通用 Agent Environment/Data Synthesis 工作。本地为 arXiv v2，正式会议信息见文末。它让模拟器根据当前策略能力产生训练任务，与 agent 并行适应。

| 项目 | 内容 |
|---|---|
| 模型或系统 | Qwen2.5-7B 等 |
| 方法定位 | 环境合成、GRPO、RWR |
| 数据与任务 | 五类工具或规划评测 |

## 1. Background & Problem

固定数据集里的同一题会随模型进步变得容易。太容易的任务没有区分轨迹的奖励信号，太难的任务又缺成功示例。这里要生成可检验的工具任务和相应环境；以已有工具 API 任务为例，输入自然语言，产物是可以检查的动作或回答。

## 2. Core Idea & Contribution

创新是状态反馈贯穿动态出题：模拟器不是固定出题器，每次从当前策略行为估计难度后继续更新。GRPO、Reward-Weighted Regression（RWR）和合成任务本身都是先前方法。

## 3. Method

### 两条策略的数据流

模拟器生成任务及可检查目标 → 当前 agent 执行动作 → 验证器给任务成绩 → 聚合轨迹估计难度 → 更新模拟器；同时用这些轨迹更新 agent。状态取决于任务类型，可包含工具历史或当前环境文本。可程序执行的结构化动作直接评估，开放结果用相似性信号。代理试图成功，模拟器试图把成功率维持在当前适中目标，二者目标不同。

代理用 GRPO，环境侧用 RWR，将更符合目标难度的样本作为高权重的生成目标。课程奖励在成功率接近目标 $\alpha$ 时更高。附录表 2 的 $\alpha=0.5$、最低难度筛选 .1、RWR temperature 1.0；两者分别设置学习率 $10^{-6}$ 和 $5\times10^{-7}$。在真实任务推理中，使用已训练的 agent 和评测环境；课程模拟器用于训练时出题。

**代码核对** [30ac8727](https://github.com/Gen-Verse/GenEnv/tree/30ac87276e0a13d3a84a8541365aff55bad667ad) 的 genenv_trainer.py 含评估代理、生成题目和扩充样本入口，train.py 分开标准训练与 GenEnv。未运行训练。

### 难度奖励公式（§2.2，公式 1–3）

一批 $n$ 张变体中若 $k$ 个通过检查，经验成功率 $\hat p=k/n$。环境奖励 $R_{env}(\hat p)=\exp[-\beta(\hat p-\alpha)^2]$，$\beta>0$ 决定容许带宽。举例，目标为 .5 时，5/10 的组得到最高权重，0/10 与 10/10 都在峰值之外。环境 RWR 样本的权重随 $\exp(\lambda R_{env})$ 增加，近目标难度的样本更可能被学进新版模拟器。对 agent 一侧，结构化动作按精确检查，非结构化按 $[0,1]$ 相似度给反馈。每轮将有效轨迹和加权出题样本进入不同池。这里批组难度估计会受同题变体相关性影响，出题相似不等同于有效样本多样性。

## 4. Experiments

| 表 1（PDF 9） | ALFWorld | BFCL | API-Bank | Bamboogle | TravelPlanner | 平均 |
|---|---:|---:|---:|---:|---:|---:|
| Qwen2.5-7B | 14.2 | 7.0 | 61.6 | 68.0 | 14.3 | 33.0 |
| ReSearch | 18.7 | 5.0 | 65.3 | 68.0 | 16.4 | 34.7 |
| SearchR1 | 16.1 | 5.0 | 63.3 | 67.2 | 16.1 | 33.5 |
| ToRL | 8.0 | 0.0 | 54.1 | 34.4 | 14.8 | 22.3 |
| Qwen3-32B | 52.3 | 33.8 | 63.8 | 71.2 | 22.5 | 48.7 |
| GenEnv 7B | 54.5 | 41.8 | 79.1 | 76.0 | 16.6 | 53.6 |

原表另有大体量模型。ALFWorld 相对 7B 基础高 40.3 点，TravelPlanner 比 Qwen3-32B 低 5.9 点。平均是五项等权；ALFWorld 使用拆为步骤的官方验证，BFCL 长上下文回合独立评分，不能将均值理解为统一的长程任务成功率。动态随机、静态增强和离线 Gemini 都是重要对照。Fig. 1 的离线增强验证为 43.8%，GenEnv 45.8%，前者使用约 3.3 倍数据；数据条数不等价于总计算量。

## 5. Limitations & Critical Analysis

学习依赖模拟器任务质量和可执行 verifier。生成难度不能替代科学证据质量，同样的验证得分也可能来自过度简化环境。跨任务平均遮蔽了强弱差异。测数据效率时应另外算出题、筛选和 rollout 成本。

## 6. Research Insights & Potential Extensions

在蛋白功能资料阅读场景中，可先对同一批注释证据生成固定与难度自适应两种问答任务，只改变资料缺失程度，保留相同来源、检验器和训练预算，比较真实留出题上的证据支持率。

## 7. 综合评价与后续阅读重点

最值得复用的是冻结代理后如何估计任务难度，以及随机动态与有反馈动态的对照。主要材料为 §2–4、表 1、Appendix A。

### 文献版本与原文

NeurIPS 2026；arXiv 2025 初稿。[本地 PDF](<GenEnv： Difficulty-Aligned Co-Evolution Between LLM Agents and Environment Simulators.pdf>)（23 页） [论文来源](https://neurips.cc/virtual/2026/poster/152039)。

本地 PDF 为 arXiv v2。发表状态依据 NeurIPS 2026 官方议程。 [arXiv](https://arxiv.org/abs/2512.19682)
