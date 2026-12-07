# EnvScaler: Scaling Tool-Interactive Environments for LLM Agent via Programmatic Synthesis

**精读 · 看静态材料怎样加工成可交互训练任务。**

训练工具 agent 需要大量可反复运行的环境。真实服务难以控制，纯语言模拟容易前后矛盾，手工写环境则成本高。本文让 LLM 生成可执行程序，再为程序生成场景、任务和奖励检查。

**核心贡献**
- SkelBuilder 生成并检查带状态和工具接口的环境骨架。
- ScenGenerator 为环境构造初始状态、任务及规则验证函数，形成可用于 SFT 和 RL 的训练资源。

1. **图 1、图 2。** 把环境拆开理解：状态保存当前记录，工具读取或改变记录，规则限制可做的事。调用一次工具后，下一轮看到的内容由程序状态决定。
2. **SkelBuilder。** 看任务主题如何从已有资源获得、工具代码怎样生成、测试怎样检查一致性。此时问清楚合成产物是一段代码、一个任务说明还是两者都有。
3. **ScenGenerator 与奖励。** 初始数据、目标任务和验证函数必须匹配。奖励检查最终环境中的目标是否实现，可以为部分完成打分；这让不同合法行动路径都能得到反馈。
4. **数据统计与训练流程。** 191 个环境、约 7,000 个场景。先观察一个环境怎样产生多个任务，再看轨迹如何用于 SFT、模型怎样在环境中做 RL。
5. **表 4，PDF 第 7 页。** 外部测试是 BFCL-MT、ACEBench-Agent、Tau-Bench。它们考察多轮工具与用户交互，不同测试的提升幅度不同。比较 SFT 和后续 RL，注意成功率、步数和外部迁移表现。

读完后可以用一个蛋白问题来理解这些部件的对应关系：原始数据库记录提供材料，工具返回证据，任务定义目标，验证器判定完成。哪些状态需要改变、哪些信息要逐步获得，是将 QA 变成交互任务时要进一步研究的内容。

## 原文与版本

**发表** · Findings of ACL 2026 · [论文来源](https://aclanthology.org/2026.findings-acl.407/)

**PDF** · [ACL 论文集版](EnvScaler%EF%BC%9A%20Scaling%20Tool-Interactive%20Environments%20for%20LLM%20Agent%20via%20Programmatic%20Synthesis.pdf) · [下载来源](https://aclanthology.org/2026.findings-acl.407.pdf)
