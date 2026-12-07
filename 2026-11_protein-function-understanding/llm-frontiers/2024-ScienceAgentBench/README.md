# ScienceAgentBench: Toward Rigorous Assessment of Language Agents for Data-Driven Scientific Discovery

**精读 · 学习怎样把科学工作变成可执行的评测任务。**

这篇来自通用科学 agent 阅读线。背景是越来越多系统声称可以自主科研，但论文中的真实数据处理是否完成，需要逐项检验。输入是任务说明、数据文件和环境，输出是一份独立 Python 程序及其执行产物。

**核心贡献**
- 从 44 篇已发表研究提取 102 项任务，覆盖四个学科，经领域专家审核。
- 统一交付形式，并同时评估执行、任务成功、过程完成度与成本。

1. **图 2，PDF 第 3 页。** 看一个任务由哪些部分组成，先读目标，再看输入数据和参考程序。理解作者把科研工作中的哪个环节抽出来了。
2. **数据构建流程与表 1。** 看原论文代码如何改成任务、参考答案如何验证、成功标准如何写成可执行检查。研究内容真实性和检查可运行性需要分别准备。
3. **Program Evaluation，PDF 第 5 页。** VER 检查是否正常运行并保存要求的文件；SR 检查结果是否满足任务标准。程序运行完但预测质量不达标，就会出现执行成功、任务失败。Rubric 将任务拆成若干可检查步骤，用于观察部分完成情况。
4. **主实验中的不同 agent 框架。** 同一模型直接生成、使用 CodeAct 或自我调试时，实际允许的行动不同。看专家提示、重试和费用如何影响结果。
5. **回到蛋白任务做对应。** 输入可能是 FASTA 和证据文件，交付可能是 GO 表、结构测量或报告。先确定能客观核查的产物，再讨论是否需要文字评分。

这篇最值得学的是任务与验证器怎样成对设计。失败分析通常比排行榜最高分更能帮助理解一个科学 agent 的能力边界。

## 原文与版本

**发表** · ICLR 2025 · [论文来源](https://openreview.net/pdf?id=6z4YKr0GK6)

**PDF** · [arXiv v3（ICLR 2025 会议版）](ScienceAgentBench%EF%BC%9A%20Toward%20Rigorous%20Assessment%20of%20Language%20Agents%20for%20Data-Driven%20Scientific%20Discovery.pdf) · [下载来源](https://arxiv.org/pdf/2410.05080v3)
