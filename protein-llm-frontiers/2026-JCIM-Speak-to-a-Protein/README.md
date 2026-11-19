# Speak to a Protein: An Interactive Multimodal Co-Scientist for Protein Analysis

**略读 · 理解 harness 怎样把科学工具组织成可交互系统。**

分析一个蛋白常要反复查文献、找结构、查看结合口袋并运行代码。本文把这些操作组织成对话式分析流程。用户输入自然语言问题及当前项目中的序列、结构或标识符，系统输出解释、图像、可操作的三维场景和分析文件。

agent 的执行框架称为 harness，负责把模型提出的工具调用真正运行，再把结果送回下一轮模型。本文连接文献与代码搜索、科学计算沙箱和三维查看器；模型可以修改视图、截取图像，并根据看到的结果继续分析。文献语料通过 UniProt 参考文献关联到开放全文，随后检索相关段落。

**核心贡献**
- 打通文本、代码执行和三维交互，使回答可以指向具体结构。
- 提供工作流案例与基准评测，并比较查看器、模型和工具配置的影响。

本地 arXiv 版本用 BixBench-Verified-50 考察计算生物学分析正确率，另有 50 道 Common Protein Analysis Tasks，覆盖结构、可视化、三维推理、检索和化学信息分析，采用确定性检查。D3R、CDK2 案例展示系统怎样跨工具完成分析。前者关注通用分析迁移，后者更贴近蛋白工作流。

原文看图 1、表 1 和 §4，特别看去掉查看器的对照。读完应能说明一个完整 harness 比“给 LLM 列几个工具名字”多承担哪些执行与状态管理工作。

## 原文与版本

- 年份与发表 · 2026 · Journal of Chemical Information and Modeling（JCIM），66(19)，12391–12401
- 定位 · Agentic · 交互分析 · Harness · 结构证据
- [发表状态来源](https://doi.org/10.1021/acs.jcim.6c01738) · 核验日期 2026-11-19
- 首次预印本为 2025 年，本目录采用期刊发表年 2026；本地 PDF 为作者公开的 arXiv 版本。

[PDF 原件](Speak%20to%20a%20Protein%EF%BC%9A%20An%20Interactive%20Multimodal%20Co-Scientist%20for%20Protein%20Analysis.pdf)

[原件下载来源](https://arxiv.org/pdf/2510.17826)
