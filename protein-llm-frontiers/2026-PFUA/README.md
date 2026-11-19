# Interleaved Tool-Call Reasoning for Protein Function Understanding

**精读 · 从多模态回答转向主动收集证据。**

蛋白功能判断需要外部知识和计算结果，单纯延长思考文本未必增加生物证据。PFUA 接收序列及问题，交替提出分析、执行工具、读取结果，最后生成有证据支持的回答。

**核心贡献**
- 将蛋白工具的真实执行与中间推理连接，组织功能理解流程。
- 对照纯文本推理、预先提供多源证据和交互工具调用，研究证据获取方式的作用。

1. **先读工具池和方法总览。** 顺着一个输入走过基本理化性质计算、MMseqs2 同源检索、Pfam 结构域扫描、TMbed 跨膜拓扑预测。分别想清楚每种工具提供什么线索，例如同源记录与结构域命中支持的判断不同。
2. **找一条完整轨迹。** 关注模型为什么调用工具、返回了什么、之后是否改变假设或停止。真实执行结果在运行中由工具返回，工具名称出现在回答里只是文字。
3. **读实验分组。** 特别比较同骨干下在线 LLM、多源 RAG、工具 agent。RAG 预先拼入证据，agent 可根据中间观察选择下一步；检查表格中骨干与输入信息是否一致。
4. **读表 1 和跨基准实验。** Mol-Instructions 四类任务评估功能、催化、结构域和描述，主表使用 ROUGE-1／ROUGE-L recall；另有 UniProtQA、PDB-QA、CAFA。Recall 侧重覆盖参考内容，读答案案例时看看是否有多余或错误断言。
5. **看表 2 的虚构工具轨迹案例与分析。** 它很直观地解释了为何执行环境和记录工具返回结果重要。再用一个成功案例判断工具究竟补充了何种知识。

与 GO-Agent 对照时，先看最终输出：PFUA 主要生成问答文本，GO-Agent 更新 GO 分数。任务相近，评价方式却不同。

## 原文与版本

**发表** · ACL 2026 主会长文 · [论文来源](https://aclanthology.org/2026.acl-long.592/)

**PDF** · [ACL 论文集版](Interleaved%20Tool-Call%20Reasoning%20for%20Protein%20Function%20Understanding.pdf) · [下载来源](https://aclanthology.org/2026.acl-long.592.pdf)
