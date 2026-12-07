# ProtST: Multi-Modality Learning of Protein Sequences and Biomedical Texts

**略读 · 看懂序列—文本对齐。**

纯序列预训练擅长学习序列规律，但功能、定位等知识常保存在数据库文字注释里。ProtST 想把这些文字变成蛋白表示的训练信号，使“某条序列”和“描述它功能的一句话”在向量空间里靠近。

它用蛋白编码器读取序列、PubMedBERT 读取文本。训练同时保留蛋白掩码预测，加入蛋白—文本整体对比学习和多模态掩码预测。对比学习可以理解为在同一批样本中提高正确配对的相似度，降低错误配对的相似度。预测时既可给序列接分类器，也可输入功能描述，按相似度检索蛋白。

**核心贡献**
- 构建 ProtDescribe，把 Swiss-Prot 的名称、功能、定位、家族字段整理成 553,052 组序列—描述。
- 证明文字监督能改善多种蛋白表示，并支持零样本分类和文本到蛋白的检索。

实验覆盖 DeepLoc 定位、PEER／FLIP／TAPE 中的适应度任务，以及 EC 和 GO 功能注释。定位看准确率；适应度看 Spearman 相关，即预测排序与实验排序是否一致；多标签功能看 AUPR 和 Fmax。AUPR 汇总不同阈值下查准率与查全率的关系，Fmax 是扫描阈值得到的最高 F1。

先看表 1，认识“新数据集”怎样从 Swiss-Prot 字段加工而来；再看表 2、3，比较同一编码器加文字监督前后，而不是只比较模型名字。表 7 用移除训练目标的实验解释各项监督的作用。

## 原文与版本

**发表** · ICML 2023 · [论文来源](https://proceedings.mlr.press/v202/xu23t.html)

**PDF** · [PMLR 论文集版](ProtST%EF%BC%9A%20Multi-Modality%20Learning%20of%20Protein%20Sequences%20and%20Biomedical%20Texts.pdf) · [下载来源](https://proceedings.mlr.press/v202/xu23t/xu23t.pdf)
