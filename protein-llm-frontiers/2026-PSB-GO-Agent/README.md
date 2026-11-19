# LLM Agent Based Protein Function Prediction

**略读 · 让 agent 作为功能注释的证据整合者。**

专用模型能给 GO 术语打分，但分数往往没有充分利用文献、蛋白元数据及本体约束。本文让 LLM 接手已有预测，按证据逐步修正。GO 分为分子功能、参与的生物过程、所在细胞组分三个分支，一个蛋白可以有多个标签。

初始证据包括基于 ESM 表示的 MLP 预测和 DIAMOND 同源预测，再加入 UniProtKB 元数据、关联 PubMed 摘要与 InterPro 结构域。CAMEL-AI 中的 agent 通过工具查询 GO 信息、约束及结构域证据，更新术语分数并给出理由。输出是修正后的 GO 预测及解释。

**核心贡献**
- 将既有预测器、多源证据与本体知识放进逐步修正流程。
- 用时间划分和去掉部分信息源的消融检验实际预测收益。

数据按 Swiss-Prot 不同版本划分训练、验证与测试，模拟之后新增注释的场景。Fmax 是选择最佳阈值后的最高 F1；Smin 衡量漏掉真实功能和添加错误功能的信息量代价，越低越好。论文还用其他互补指标，阅读时不要把一个指标的优势扩展到所有指标。

原文看表 1、§2.3 的工具与更新流程，再看结果及去掉元数据／摘要的对照。它和 PFUA 的区别在于最终交付物是可评分的 GO 注释分数。

## 原文与版本

- 年份与发表 · 2026 · Pacific Symposium on Biocomputing（PSB）2026，论文集
- 定位 · Agentic · GO 注释 · 工具与证据
- [发表状态来源](https://doi.org/10.1142/9789819824755_0036) · 核验日期 2026-11-19
- 作者页面标注 2025 年，PSB 论文集卷年为 2026；本目录采用会议年份。GO-Agent 为本仓库简称。

[PDF 原件](LLM%20Agent%20Based%20Protein%20Function%20Prediction.pdf)

[原件下载来源](https://psb.stanford.edu/psb-online/proceedings/psb26/zhapa-camacho.pdf)
