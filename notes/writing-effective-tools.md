# 《Writing Effective Tools for Agents》要点笔记

> 对应存档：[references/anthropic-writing-effective-tools.md](../references/anthropic-writing-effective-tools.md)（Anthropic，2025-09）｜ 阶段三专题 2 主读
> 用法：先自己复述一遍，再对照本笔记查漏；「我的思考 / 实践记录」随学习进度持续补充。

## 核心概念（用我的话复述）

1. **工具是新物种**：传统软件是「确定性系统之间的契约」，工具是「确定性系统与非确定性 agent 之间的契约」——同一个请求，agent 可能调工具、可能凭知识回答、也可能误用。所以要**为 agent 设计工具**，而不是照搬写函数/API 的习惯。
2. **工具的写法 = 评测驱动的迭代闭环**：快速原型 → 生成大量贴近真实使用的评测任务（强任务需要多步、几十次工具调用；弱任务是一句话检索）→ 每个任务配可验证的判定器（从精确匹配到 LLM judge，避免过严）→ 跑批收集指标（成功率之外还有：耗时、调用次数、token 消耗、报错率）→ 读轨迹找粗糙处 → 甚至把轨迹丢回给 Claude Code 让它批量改进工具。
3. **五条设计原则**：
   - **选对工具（和不做的工具）**：别照搬 API 端点；agent 上下文有限，要合并高频链路（`schedule_event` 而非 `list_users`+`list_events`+`create_event`；`search_logs` 而非 `read_logs`）
   - **命名空间**：前缀分组（`asana_search`、`jira_search`）划清边界，减少歧义和误调
   - **返回有意义的上下文**：返回高信号信息，别返回 `uuid`、`mime_type` 这类低信号标识符；自然语言名称比加密 ID 更能减少幻觉；可用 `response_format` 枚举控制详略（concise ≈ 1/3 token）
   - **token 效率**：分页、范围选择、过滤、截断配合合理默认值；截断时给出引导（「用更小的过滤条件重试」）；报错信息要可操作（告诉模型怎么改），不要甩 traceback
   - **Prompt-engineer 工具描述**：像给新同事写 onboarding 文档；参数名无歧义（`user_id` 而非 `user`）；描述的微小打磨能带来大幅提升（SWE-bench Verified 的例子）
4. **关键洞察**：工具描述和 schema 是加载进模型上下文的「prompt 的一部分」，对工具下 prompt 工程的功夫 ≈ 对 prompt 本身下功夫。

## 动手对照（阶段三专题 2 的改进目标）

- 按五原则重写自己 Agent 的三个工具（read_file / run_command / search_code）
- 对照指标：同一组任务的成功率变化（记录在 `evals/results.md`）

## 我的思考 / 实践记录

- （待补充：我自己的 Agent 里，哪个工具违反了「返回高信号」原则？）
