# 阶段一：先用透一个 Agent，建立体感

> 目标周期：1~2 周。核心资料：[Anthropic《Building Effective Agents》本地存档](../references/anthropic-building-effective-agents.md)、OpenAI《A Practical Guide to Building Agents》（`../papers/`）。

## 任务清单

### 1. 把 ZCode（或 Claude Code / Cursor）当研究对象用

完成至少 3 个多步骤任务，每次**刻意观察**它的行为：

- [ ] 一个代码库分析任务：「找出这个项目的所有 TODO 并按优先级汇总」
- [ ] 一个需要自我纠错的任务：给它一个会失败的命令，观察它如何读报错、换方法重试
- [ ] 一个文件操作任务：整理目录结构并生成文档

每次观察记录三个问题：它把大任务拆成了哪些小步？什么时候自己决定下一步、什么时候来问我？它失败过吗，怎么恢复的？

### 2. 通读 Anthropic《Building Effective Agents》

对照本地 Markdown 版（含原文全部配图）读，重点消化：

- **Workflow 与 Agent 的架构区别**：workflow 是 LLM 和工具按**预定义代码路径**编排；agent 是 LLM **动态指挥自己的过程和工具使用**
- **五种组合模式**（原文配图非常清晰）：
  1. Prompt Chaining：任务分解成固定子步骤串联
  2. Routing：先分类再分发给不同处理分支
  3. Parallelization：多任务并行 + 结果聚合
  4. Orchestrator-Workers：中央 LLM 动态拆分、分派、综合
  5. Evaluator-Optimizer：一个生成、一个评估、循环改进
- **「何时不用 Agent」**：能用单次 LLM 调用 + 检索解决的就别上 Agent——复杂度只有在明确收益时才加

### 3. 对照阅读 OpenAI 指南

读 `../papers/OpenAI_A-Practical-Guide-to-Building-Agents.pdf`，与 Anthropic 版对比，记录双方在这些问题上的一致与分歧：何时该用 Agent、单 Agent 还是多 Agent、如何设计防护栏。

## 自测标准

- [ ] 能用自己的话讲清 workflow 和 agent 的区别，并各举一个适用场景
- [ ] 能画出五种基础模式的示意流程（可用 Mermaid 画在笔记里）
- [ ] 能说出至少 3 条「不要用 Agent」的判断依据
- [ ] 观察记录 ≥ 3 份，记录到 [observations.md](observations.md)（模板已建好，每完成一次观察复制一节往下追加）
