# A trimodal protein language model enables advanced protein searches

## 0. 论文基本信息与研究定位

Jin Su、Yan He、Shiyang You 等（西湖大学、香港科技大学广州等）的 ProTrek 见 Nature Biotechnology 2026 卷期，2025 在线。三种编码器把序列、结构与功能文字转到共享空间，用向量相似度检索，而不是生成回答。

| 项目 | 内容 |
|---|---|
| 模型或系统 | 序列、结构、文字三路编码器 |
| 方法定位 | 跨模态对比检索 |
| 数据与任务 | Swiss-Prot、TrEMBL50 |

## 1. Background & Problem

用户知道某功能描述却没有参考序列时，序列到序列比对无法直接接收这类查询。任务是从查询模态的向量找到目标模态库的相近记录，参考可为已知配对、功能类别或独立证据。示意：以一句细胞定位描述，检索候选蛋白结构并读可信来源。

## 2. Core Idea & Contribution

论文的具体贡献是跨三种输入的统一对比训练、数据过滤和大规模服务。同一方法覆盖三乘三种检索，从同模态到跨模态都走向量排名。对比学习和近邻索引是已有技术。

## 3. Method

### 数据与计算（Fig. 1、Methods）

序列 → 序列编码器；结构 → 离散 3Di 表示与结构编码器；描述 → 文本编码器。配对通过蛋白记录将三者联系。同一蛋白的正例拉近，批次负例拉远；序列—功能、序列—结构、结构—功能各做双向对比，共六项目标，另有两个掩码预测损失维持残基与结构 token 的表示能力。干净对来自 Swiss-Prot，另从约 3 亿个 TrEMBL50 候选过滤出 2,500 万 noisy pairs。推理预存库向量和元数据，查询在线编码并按相似度排序。

**代码核对**（公开树 48715468）。demo/modules/init_model.py 有独立的模型和索引加载入口；model 目录列出三路编码器与训练实现。此处核验索引与模型接口，未下载权重或索引。 [版本源码](https://github.com/westlake-repl/ProTrek/tree/48715468b8daa08236d05ff3310cd61db1896e94)

## 4. Experiments

Fig. 2 和补充表将 ProTrek 与 Foldseek、MMseqs2 等比对工具比较，也检查表示迁移到分类任务的效果。性能的定义随任务变化：命中率是前 K 候选中出现合格匹配的比例，耗时依赖库向量能否预计算。作者报告部署超过 50 亿条预计算表示，另有独立案例验证部分候选。排名、服务库规模和个例验证是三类证据；各实验的完整矩阵见附表，平均结果不等于每种组合都领先。

### Fig. 2a 的定量比较

| 4,000 个 Swiss-Prot 测试蛋白，MAP | 序列找文字 | 文字找序列 |
|---|---:|---:|
| ProteinDT（ProteinCLAP） | .004 | .003 |
| ProtST | .007 | .001 |
| ProTrek | .233 | .190 |

来源为 PDF 3 与补充表 4。测试序列相对于训练小于 50% identity，另加入 100,000 个 UniProt 随机样本作为未知负例。MAP 将正确结果的排序位置转成平均精度，再平均各查询；排名越靠前，分越高。ProTrek 还同时变更了训练资料规模与模态监督，因此与 ProtST 的差异不能只归给某个编码模块。作者提供两档规模，序列/结构/文本参数量分别为 650M/150M/130M、35M/35M/130M。

## 5. Limitations & Critical Analysis

全局相似可能忽视局部决定性位点。语言表述与训练一起决定文字检索的有效性，库覆盖不足时无法期待可靠召回。如果用 ProTrek 得分评价另一个系统，应说明该系统是否也用过同分数训练。训练数据和正式评测未重新生成。

## 6. Research Insights & Potential Extensions

为主线构建检索基线时，可按序列与结构距离分层报告前 K 物种、功能证据命中和成本，另外加入语义相似但机制不同的干扰项。

## 7. 综合评价与后续阅读重点

这是可供 CoKE 或 agent 复用的证据检索底座。先看 Fig. 1、Fig. 2 及补充检索矩阵，关注哪些字段可回溯到真实来源。

### 文献版本与原文

Nature Biotechnology 2026 卷期，2025 在线。[本地 PDF](<A trimodal protein language model enables advanced protein searches.pdf>)（25 页） [论文来源](https://www.nature.com/articles/s41587-025-02836-0)。

方法和实验以 Nature Biotechnology 正式论文为准。 [较早公开稿](https://openreview.net/pdf?id=3D1LniAA9n)
