# 阶段三：进阶专题（持续深入）

> 每个专题的学法都一样：读本地官方资料 → 回到阶段二的最小 Agent 上实现改进 → 用一组固定测试任务对比改进前后的表现。前提：阶段二的验收任务已全部通过。

## 专题 1：上下文工程（Context Engineering）

**核心资料**：[Anthropic《Effective Context Engineering for AI Agents》](../references/anthropic-effective-context-engineering.md)（本地版，含配图；中文要点见 `../notes/`）

要点预告：
- 上下文是一种**有限资源**：窗口越大不等于越好，无关信息会稀释注意力（"context rot"）
- 长任务的**历史压缩**：旧轮次摘要化、只保留关键决策与结果
- **结构化笔记 / todo list**：Agent 把关键状态写进外部文件，而不是全靠对话历史

**动手**：给自己的最小 Agent 加「历史压缩」——超过 N 轮后自动摘要早期历史，对比压缩前后在长任务上的表现和 token 消耗。

## 专题 2：工具设计与可靠性

**核心资料**：[Anthropic《Writing Effective Tools for Agents》](../references/anthropic-writing-effective-tools.md)（本地版，含配图；中文要点见 `../notes/`）

要点预告：
- 工具的 description 和参数命名是给**模型**看的 API 文档，写法直接决定调用成功率
- 返回结果的格式：要「对模型友好」（结构化、报错信息可操作），而不是对人友好
- 重试、超时、幂等性；权限分级与安全防护栏

**动手**：把自己 Agent 的三个工具按文中标准重写一遍，统计同一组任务的成功率变化。

## 专题 3：评测（Evals）—— 业界公认最难也最值钱

**核心资料**：评测方法论 [Anthropic《Define success criteria and build evaluations》](https://platform.claude.com/docs/en/test-and-evaluate/develop-evals)（官方文档）+ 论文 [Reflexion](../papers/README.md)（PDF 已下载）+ 阶段二积累的轨迹记录

要点预告：
- 任务级指标（成功率）之外，还要看**轨迹质量**：步数、无效调用次数、token 成本
- 建一组 10~20 个固定任务的回归测试集，每次改动跑一遍
- Reflexion 的启示：评估信息可以回流给 Agent 自我改进（Actor-Evaluator-Reflector 架构）

**动手**：在根目录 [evals/](../evals/README.md)（目录与记录约定已建好）下建 10~20 个固定测试任务，写一个批量跑任务的脚本并输出成功率报表。

## 专题 4：MCP 协议与生态

**核心资料**：[Anthropic《MCP 介绍》](../references/anthropic-mcp-introduction.md)（本地版）+ modelcontextprotocol.io 官方文档

要点预告：
- MCP 解决的问题：工具/数据源与 Agent 之间的 **N×M 接入问题** → 标准化协议
- Resources / Tools / Prompts 三类原语；client-server 架构
- 多 Agent 编排（生态与框架方向）：实战复盘见 Anthropic [《How we built our multi-agent research system》](https://www.anthropic.com/engineering/built-multi-agent-research-system)，对照 OpenAI 指南的单/多 Agent 编排章节
- 学完可以给自己的最小 Agent 加一个 MCP client，接入现成的 MCP server（如文件系统、fetch）

**动手**：用官方 Python SDK 写一个最小 MCP server（暴露 1~2 个工具），再让自己的 Agent 通过 MCP client 调用它——这一步做完，你就同时理解了协议的两端。

## 毕业标准

- [ ] 四个专题各完成一次「改进最小 Agent」的闭环，并留有前后对比数据
- [ ] 能写一篇短文：《我手写的 Agent 在 X 任务上从失败到稳定的原因分析》
- [ ] 选一个方向深入：读 smolagents 源码 / 给开源 Agent 项目提 PR / 复现一篇 agent 论文
