# Prot2Text: Multimodal Protein’s Function Generation with GNNs and Transformers

**略读 · 从预测标签走向生成功能描述。**

GO、EC 等固定标签便于评分，但科学家也需要读得懂的功能说明。本文把任务设为“给一条蛋白序列及其结构，生成一段描述”，因此输出长度和表达方式都不固定。

ESM 编码序列，关系图卷积网络编码结构：氨基酸作为图节点，不同邻接关系作为边；融合后的表示交给 GPT-2 逐词生成描述。训练数据来自 Swiss-Prot 2022_04，结构来自 AlphaFoldDB。这里的数据库文字是训练答案，推理输入主要是序列和结构。

**核心贡献**
- 建立序列、结构与文本生成的融合框架。
- 整理配对数据，并用编码器消融检验结构与序列各自带来的收益。

评测用 BLEU、ROUGE 和 BERTScore。前两者比较生成文本与参考描述的词句重合，BERTScore 用文本表示比较语义相近程度。这些指标能反映描述匹配，具体功能是否说错还需要看内容。表 1 固定 GPT-2、比较不同编码器，最适合理解模态贡献；图 2 按测试蛋白与训练蛋白的序列相似度分析结果，帮助判断模型在较远序列上的表现。

原文只看图 1、表 1 和图 2。它与 ProtT3 的共同问题是怎样把蛋白信息交给文本生成器，连接方式和训练目标有所不同。

## 原文与版本

- 年份与发表 · 2024 · AAAI 2024，主会 Technical Track
- 定位 · 传统 · 多模态功能描述
- [发表状态来源](https://ojs.aaai.org/index.php/AAAI/article/view/28948) · 核验日期 2026-11-19

[PDF 原件](Prot2Text%EF%BC%9A%20Multimodal%20Protein%E2%80%99s%20Function%20Generation%20with%20GNNs%20and%20Transformers.pdf)

[原件下载来源](https://ojs.aaai.org/index.php/AAAI/article/download/28948/29802)
