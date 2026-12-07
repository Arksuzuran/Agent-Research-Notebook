# Speak to a Protein: An Interactive Multimodal Co-Scientist for Protein Analysis

## 0. 论文基本信息与研究定位

Carles Navarro、Mariona Torrens-Fontanals 等来自 Acellera 和 UPF 等。Speak to a Protein 正式发表于 JCIM 2026；笔记以本地 arXiv v2 为准。它接收自然语言问题和所在项目的蛋白材料，输出文本、计算产物及交互式结构视图，定位是科学分析 harness。

| 项目 | 内容 |
|---|---|
| 模型或系统 | GPT-5.4 |
| 方法定位 | Agentic Inference、harness |
| 数据与任务 | BixBench-Verified-50、自建常见分析题 |

## 1. Background & Problem

处理一个已知蛋白时，科学家通常要切换文献、结构浏览和分析脚本。示例“解释图中两个结构的不同，并标出相应区域”同时要求识别已加载对象、求出几何差异和展示。数据可以来自用户文件或相关数据库，答案可能是结构视图和结构化计算结果。

## 2. Core Idea & Contribution

本文贡献是把当前可见的三维状态与执行过程变为大模型的可读观察，并用真实使用模式构建可验证任务。搜索、沙箱和查看器是既有部件；工程价值在于打通状态。

## 3. Method

### Harness 和交互（§3、表 1）

| 工具组 | 在哪里执行 | 返回或改变什么 |
|---|---|---|
| 文件和计算 | 项目沙箱 | 读取表格，产生脚本、图表等持久产物 |
| 结构查看 | 浏览器三维查看器 | 更新可见状态，可回传截图 |
| 文献、代码检索 | 对应索引 | 找到文本片段及出处 |
| 数据库查询 | 域工具 | 给出蛋白或结构记录 |

用户提出问题 → 模型读当前查看器状态 → 运行查询或计算 → 收到输出 → 复核或解释。两处运行环境不同，文件传递把产物连接起来。比如可先通过代码定位发生变化的区域，再把结构中的位置高亮，取得截图确认所示对象。用户可以接着提问进入下一轮。实验多用 GPT-5.4，论文没有对该 LLM 做新训练。

**代码核对**（公开树 07c94751）。src/stap/eval_loader.py 装载任务与 fixtures；3d-reasoning 的 checks.py 与 test_checks.py 检查答案选项，覆盖正确、错误和缺失或歧义三类。此核对对应任务评估，并未运行完整在线平台。 [版本源码](https://github.com/Acellera/speak-to-a-protein/tree/07c947514b40ecc30db014efaf19b9d74d0fb0a7)

## 4. Experiments

| BixBench-Verified-50（Fig. 3，PDF 12） | 准确率 % |
|---|---:|
| OpenAI Agents SDK + GPT-5.2 | 61.3 |
| Claude Code + Opus 4.6 | 65.3 |
| Edison Analysis | 78.0 |
| Speak to a Protein | 78.5 |
| Biomni Lab | 88.7 |

外部基线抄自排行榜，不是同一模型、同一工具的因果实验。§4.2/Fig. 4 的独立 50 道常见任务分五组，每题三次，采用确定性检查。最清楚的 viewer 效果在 3D 推理从无 viewer 的 83.3% 到 96.7%，其余可比较组差异较小。无查看器也可输出静态图，因此更适合测必须读取交互状态的问题。案例另外展示跨工具的成果能保存成报告和结构视图。

## 5. Limitations & Critical Analysis

作者指出 BixBench 的修订子集来自技术博客且偏生信表格；自建题来自用户行为，容易与原系统接口贴合。论文用已发布案例说明流程可复查。高分要和所用基础模型及工具权限同时解读。

## 6. Research Insights & Potential Extensions

在同骨干上替换 viewer、静态图片和纯坐标访问，分别测操作完成、对象识别、证据引用和错误恢复。这样能量化哪类用户任务真的受益于界面状态。

## 7. 综合评价与后续阅读重点

最适合作 Agentic Harness 的工程参考。§3、Fig. 3–4 与附录 S1.5 能快速定位工具和验证口径。

### 文献版本与原文

Journal of Chemical Information and Modeling 2026。[本地 PDF](<Speak to a Protein： An Interactive Multimodal Co-Scientist for Protein Analysis.pdf>)（30 页） [论文来源](https://doi.org/10.1021/acs.jcim.6c01738)。

本地 PDF 为 arXiv:2510.17826v2，笔记中的评测设定对应这个版本。 [预印本](https://arxiv.org/abs/2510.17826v2)
