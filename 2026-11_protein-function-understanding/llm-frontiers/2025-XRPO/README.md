# XRPO: Pushing the Limits of GRPO with Targeted Exploration and Exploitation

**略读 · 放到 RL 入门之后再看。**

RL 训练会让模型对一道题生成多条回答，这些尝试叫 rollout。GRPO 根据同一题中各回答的相对奖励调整模型；如果所有回答都错，训练信号很弱。给每题固定数量的尝试，也可能浪费在过易或暂时毫无线索的题上。

XRPO 同时处理三件事：按不确定性调整各题的采样预算；为零奖励难题引入上下文示例；对概率较低却正确的回答加强学习。输入是训练题目和可核验答案，训练产物是更新后的语言模型。推理时仍然是给题目、生成解答。

**核心贡献**
- 把 rollout 分配作为探索问题，动态决定哪些题值得多试。
- 将示例引导与新颖正确回答的学习结合起来，提高奖励信号的利用率。

本地版本用数学与代码任务评测，包括 AIME、HMMT、BRUMO、MATH 和 Codeforces。pass@1 看一次采样的正确表现；pass@k 看 k 次尝试中至少一次正确；cons@32 依据多次回答的一致性形成答案。比较不同方法时同时看训练计算与推理采样预算。

原文看图 1、§2 的 GRPO 背景及主实验表即可。这篇提供训练方法背景；蛋白工具使用中的状态、工具结果与生物证据，需要回到 ProtAgent 和 EnvScaler 理解。

## 原文与版本

**发表** · ICML 2026 · [论文来源](https://proceedings.mlr.press/v306/bamba26b.html)

**PDF** · [arXiv 作者版](XRPO%EF%BC%9A%20Pushing%20the%20Limits%20of%20GRPO%20with%20Targeted%20Exploration%20and%20Exploitation.pdf) · [下载来源](https://arxiv.org/pdf/2510.06672)
