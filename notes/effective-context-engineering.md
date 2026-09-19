# 《Effective Context Engineering for AI Agents》要点笔记

> 对应存档：[references/anthropic-effective-context-engineering.md](../references/anthropic-effective-context-engineering.md)（Anthropic，2025-09）｜ 阶段三专题 1 主读
> 用法：先自己复述一遍，再对照本笔记查漏；「我的思考 / 实践记录」随学习进度持续补充。

## 核心概念（用我的话复述）

1. **Context engineering 是 prompt engineering 的进化**：从「写好一段 prompt」变成「在每个推理步，策划进入有限窗口的全部 token」——系统提示、工具定义、MCP、外部数据、消息历史都是上下文。
2. **Context rot / 注意力预算**：上下文越长，模型回忆信息的精度越低（n² 注意力关系被摊薄 + 训练分布偏短序列）。上下文是**边际收益递减的有限资源**，不是越大越好。
3. **指导原则：找到最小的高信号 token 集**（minimal ≠ short，是去冗余，不是删必要信息）。
4. **系统提示要对的「高度」**：太硬（写死 if-else 式逻辑）脆弱难维护；太空（泛泛而谈、假设模型懂隐含上下文）没有信号。分区组织（XML 标签 / Markdown 标题）。
5. **工具集宜精不宜多**：功能重叠、决策点模糊是常见失败模式——人分不清该用哪个工具，模型更分不清。few-shot 示例要精选多样化的典型样例，不要堆边界情况清单。
6. **Just-in-time 检索（agentic search）**：与其预嵌入全部数据，不如给 agent 轻量标识（文件路径、查询语句、URL），运行时按需用工具加载；元数据（目录结构、命名、时间戳）本身就是信号。代价是运行时探索更慢、需要好的工具与启发式。CLAUDE.md 常驻 + glob/grep 按需检索是典型的混合式。
7. **长任务三板斧**：
   - **Compaction**：接近窗口上限时摘要重启。先保召回再提精度；工具结果清除是最安全的起步
   - **Structured note-taking**：把关键状态写进窗口外的文件（todo list / NOTES.md），跨压缩、跨会话持久
   - **Sub-agent 架构**：子 agent 各自带干净窗口做深度探索（可能烧几万 token），只回传 1~2k token 的蒸馏摘要；主 agent 负责综合
8. **怎么选**：多轮来回的任务用 compaction；里程碑清晰的迭代开发用 note-taking；可并行探索的研究/分析用 multi-agent。

## 动手对照（阶段三专题 1 的改进目标）

- 给最小 Agent 加历史压缩：超过 N 轮自动摘要早期历史
- 对照指标：长任务成功率、token 消耗（记录在 `evals/results.md`）

## 我的思考 / 实践记录

- （待补充：ZCode 的 /compact、todo 机制分别对应三板斧里的哪个？）
