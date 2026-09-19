# 《Define success criteria and build evaluations》要点笔记

> 对应存档：[references/anthropic-define-success-criteria.md](../references/anthropic-define-success-criteria.md)（Anthropic 官方文档）｜ 阶段三专题 3 主读
> 用法：先自己复述一遍，再对照本笔记查漏；「我的思考 / 实践记录」随学习进度持续补充。

## 核心概念（用我的话复述）

1. **先定义成功，再写评测，再改 prompt**：三者是一个循环（测试用例 → 初版 prompt → 迭代测试打磨 → 终验 → 上线）。没有成功标准的改进都是凭感觉。
2. **好标准的四属性**：
   - **Specific**：别写「表现好」，写「情感分类准确」
   - **Measurable**：量化或明确定性的量表——连伦理安全都能量化（「1 万次试验中被内容过滤器标记毒性的输出 < 0.1%」）
   - **Achievable**：对标行业基准与已有实验，别定超出前沿模型能力的目标
   - **Relevant**：对齐应用目的（医疗应用的引用准确性 critical，闲聊机器人未必）
3. **常见成功标准维度**（多数场景需要多维组合评价）：task fidelity、consistency、relevance & coherence、tone & style、privacy preservation、context utilization、latency、price。
4. **评测设计三原则**：
   - 贴着真实任务分布设计，别忘了边缘用例（无关/超长输入、恶意输入、连人都会分歧的模糊用例）
   - 能自动化就自动化（选择题 / 字符串匹配 / 代码判分 / LLM 判分）
   - **数量优先于单题质量**：大量低信号的自动判分 > 少量高质量的人肉判分
5. **判分方法选型**（选最快、最可靠、最可扩展的）：
   - **Code-based**：最快最可靠最可扩展（exact match、关键短语包含），但复杂判断没有细粒度
   - **Human**：最灵活质量最高，但慢且贵——尽量避开
   - **LLM-based**：快、灵活、可扩展、能做复杂判断——先小规模验证判分可靠性，再放量
6. **LLM 判分三技巧**：rubric 详细到可机械判定（「第一句必须提到 Acme Inc.，否则直接判错」）；输出要实证具体（只给 correct/incorrect 或 1-5 分，别让判官写散文）；先推理再给分（判官自己也要 CoT，推理用完丢弃）。
7. **六配对示例库**（写自己的 evals 前先翻）：exact match（情感分析）、余弦相似度/SBERT（FAQ 一致性）、ROUGE-L（摘要）、LLM Likert 1-5（客服语气）、LLM 二分类（医疗 PHI 隐私）、LLM 序数量表（多轮对话上下文利用）——存档正文含全部可运行代码。

## 与本工程其他部分的联系

- [evals/](../evals/README.md) 的 `tasks/*.md`「通过判定标准」就是本文的 success criteria——「成功要有客观判定标准，避免事后主观打分」= Measurable + Specific 的直接要求
- 《多 Agent 研究系统复盘》（[notes/multi-agent-research-system.md](multi-agent-research-system.md)）里的 LLM-as-judge 五维 rubric（事实/引用/完整性/来源质量/工具效率）是本文 LLM 判分技巧的生产级实例

## 我的思考 / 实践记录

- （待补充：给自己的最小 Agent 定三条成功标准——哪个用 code-based 判分，哪个必须 LLM 判分？判定标准写进 tasks/*.md 时够 Specific 吗？）
