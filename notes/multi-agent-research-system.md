# 《How we built our multi-agent research system》要点笔记

> 对应存档：[references/anthropic-multi-agent-research-system.md](../references/anthropic-multi-agent-research-system.md)（Anthropic，2025-06）｜ 阶段三专题 4 主读
> 用法：先自己复述一遍，再对照本笔记查漏；「我的思考 / 实践记录」随学习进度持续补充。

## 核心概念（用我的话复述）

1. **多 Agent 什么时候值得**：breadth-first、可并行、信息超出单上下文窗口、要接大量工具的任务（研究是典型）。内部评测：Opus 主控 + Sonnet subagent 比单 Opus 高 90.2%。编码任务并行度低、要共享上下文、实时委派还做不好——**不适合**。
2. **性能的本质是 token 消耗**：BrowseComp 评测中 token 用量单独解释 80% 的性能方差；单 Agent 消耗 ≈ 聊天的 4×，多 Agent ≈ 15×。多 Agent 架构的价值 = 用分布式上下文把 token 花够——所以任务价值必须够高才划算。
3. **架构 = orchestrator-workers 的生产版**：LeadResearcher 规划 → 并行 Subagent → CitationAgent 收尾。Subagent 本质是「智能过滤器」：在独立上下文里翻大语料，压缩成少量高信号 token 带回（搜索的本质是压缩）。计划写入外部 Memory，防 200k 上下文截断时丢方案。
4. **Prompt 工程 8 条**（给启发式而不是死规则）：
   - 像你的 Agent 一样思考：用一模一样的 prompt + 工具搭模拟环境，逐步观察失败模式
   - 教会编排者委派：每个子任务要有**目标、输出格式、工具建议、任务边界**——否则重复劳动（两个 subagent 查了同一个 2025 供应链）
   - 按查询复杂度分配努力：简单事实 1 agent 3~10 次调用；对比 2~4 个 subagent；复杂研究 10+ 个。写进 prompt 防「过度投资简单查询」
   - 工具设计与选择 critical：先看全部工具、专用优先于通用；坏的工具描述会把 Agent 带进沟里
   - 让 Agent 改进 Agent：给失败案例让模型诊断并改 prompt；「工具测试 agent」重写 MCP 工具描述后，后续 agent 任务完成时间 -40%
   - 先宽后窄：短而宽的查询起步，看有什么再聚焦
   - extended thinking 当可控草稿板：主 agent 规划分工，subagent 用交错思考评估结果质量
   - 并行工具调用：3~5 个 subagent 并行 + 每个 3+ 工具并行，复杂查询时间 -90%
5. **评测**（与阶段三专题 3 互相印证）：
   - 路径不可预设 → 评「结果对不对 + 过程是否合理」，不评「是否按预定步骤走」
   - **20 个 query 的小评测立刻开始**，别等大评测集——早期改动效应量巨大（30%→80%），小样本一眼可见
   - LLM-as-judge：单次调用、单 prompt、0.0~1.0 打分 + pass/fail 最稳定；五维 rubric：事实准确、引用准确、完整性、来源质量、工具效率
   - 人工评测抓自动化漏掉的：早期 agent 偏好 SEO 内容农场而不选学术 PDF——在 prompt 加来源质量启发式解决
6. **生产可靠性**：Agent 有状态、误差会复利（传统软件的小毛病会让 Agent 偏离到完全不同的轨迹）——
   - 断点续跑，不能从头重启；模型智能（告诉它工具挂了让它自行调整）+ 确定性防护栏（重试、checkpoint）结合
   - 全链路 tracing + 决策模式监控（不看对话内容，保隐私）
   - rainbow deployments：新旧版本同时在线、灰度切流——Agent 几乎永远在运行中，不能停机更新
   - 同步执行是瓶颈（不能中途引导 subagent、单个 subagent 卡住全系统等它）；异步化带来协调、状态一致性、错误传播新难题
7. **附录三招**（对单 Agent 也有用）：
   - 会改状态的 Agent 用**终态评测**：评最终状态对不对，不评逐步过程；复杂工作流拆成离散 checkpoint
   - 长程对话：阶段完成即摘要 + 写外部记忆；接近窗口上限就 spawn 干净上下文的新 subagent 交接
   - Subagent 产出**直写文件系统、只回传轻量引用**——防「传话游戏」（多级转述信息失真）+ 省去大段内容复制过历史的 token

## 与《Building Effective Agents》的衔接（阶段三任务）

- 本文是那篇里 **orchestrator-workers** 模式与 **ACI（工具文档）** 原则的生产级完整实证
- 「工具测试 agent」= evaluator-optimizer 模式的应用：一个用、一个改
- 与 OpenAI 指南对照：（共识：evals 先行、防护栏必需；分歧：何时上多 Agent 的判断标准？待填）

## 我的思考 / 实践记录

- （待补充：我的最小 Agent 是单 Agent——它的哪些痛点（上下文溢出？工具报错恢复？）在什么规模下才值得引入多 Agent？「subagent 产出直写文件系统」这一条单 Agent 的长任务是不是也适用？）
