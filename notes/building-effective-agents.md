# 《Building Effective Agents》要点笔记

> 对应存档：[references/anthropic-building-effective-agents.md](../references/anthropic-building-effective-agents.md)（Anthropic，2024-12）｜ 阶段一主读
> 用法：先自己复述一遍，再对照本笔记查漏；「我的思考 / 实践记录」随学习进度持续补充。

## 核心概念（用我的话复述）

1. **Agentic systems 两分法**：workflow = LLM 和工具按**人写死的代码路径**编排，可预测、成本低；agent = LLM **自己动态决定**过程和工具使用，灵活但延迟/成本更高、误差会累积。复杂度只有在明确收益时才加。
2. **积木是 augmented LLM**：加了检索、工具、记忆的单次 LLM 调用。所有 pattern 都由它拼出来。
3. **五种 workflow 模式**：
   - Prompt chaining：固定子步骤串联，中间可加程序化检查点（gate），拿延迟换准确率
   - Routing：先分类再分发，关注点分离，各分支用专门的 prompt / 模型
   - Parallelization：切分（sectioning，如一个实例答题一个实例审内容）或投票（voting，同一任务多次跑）
   - Orchestrator-workers：中央 LLM 动态拆分子任务（区别于 parallelization 的预定义），再汇总
   - Evaluator-optimizer：一个生成、一个评估，循环改进——适合有明确评估标准且反馈可量化改进的场景
4. **Agent 的定义**：LLM 基于环境反馈（工具结果、代码执行）在循环中使用工具，直到任务完成或触发停止条件（如最大轮数）。工具结果就是它的「ground truth」，也是自我纠错的来源——所以工具集和文档的设计至关重要。
5. **何时用 agent**：步骤数无法预测、无法写死路径的开放式问题；且必须对模型的决策有一定信任度，配合沙箱测试和防护栏。
6. **对框架的态度**：框架简化了起步，但抽象层会藏起 prompt 和响应细节，难调试、还诱人加复杂度；建议直接用 LLM API 起步，用框架也要懂底层代码。
7. **三条核心原则**：simple（设计从简）、transparency（显式展示规划步骤）、ACI（像投入 HCI 一样投入 agent-computer interface 的工具文档与测试）。
8. **附录经验**：客服、编码是价值最明确的两个场景（共同点：对话+行动、成功可判定、有反馈回路）；工具格式要让模型「好写」（避免 diff 行数计数、JSON 转义这类开销）；poka-yoke 防呆（SWE-bench 绝对路径的例子：改工具参数设计比改 prompt 更有效）。

## 与 OpenAI《A Practical Guide to Building Agents》的对比（阶段一任务 3）

- 共识：（读完 OpenAI 指南后填写：能简单就不复杂？workflow 优先？工具设计决定成败？）
- 分歧：（何时该上多 Agent？防护栏的着力点？对框架的态度？）

## 我的思考 / 实践记录

- （待补充：观察 ZCode 后判断——它更像 workflow 还是 agent？它用了五种模式里的哪几种？）
