# LLM / Agent 学习路线

> 核心思路：**先用 → 再造 → 后深入**。LLM 是大脑，Agent 是给大脑装上手、眼睛和记忆的完整系统；学 Agent 的重点不在模型本身，而在「工具 + 循环 + 记忆 + 编排」这些系统工程上，所以路线以动手为主线，理论按需插入。

## 总览

```mermaid
flowchart TD
    A[阶段 0：LLM 基础补课<br/>Attention / CoT / 上下文窗口] --> B[阶段 1：先用透一个 Agent<br/>1~2 周]
    B --> C["★ 阶段 2：手写 200 行最小 Agent<br/>2~4 周 · 整条路线最关键"]
    C --> D[阶段 3：进阶专题<br/>持续深入]
    D --> D1[上下文工程]
    D --> D2[工具设计与可靠性]
    D --> D3[评测 Evals]
    D --> D4[MCP 协议与框架]
```

Agent 的本质——一个「模型自己决定下一步」的循环，所有框架都是它的封装：

```mermaid
flowchart LR
    S[任务输入] --> LLM[LLM：查看历史 + 工具列表]
    LLM -->|决定| T{"调用工具?"}
    T -->|是| E[执行工具<br/>读文件 / 跑命令 / 搜索] --> H[结果追加进历史] --> LLM
    T -->|否，任务完成| R[输出最终答案]
    T -->|卡住了| F[错误处理 / 重试 / 停止条件]
```

---

## 阶段 0：LLM 基础补课（穿插进行）

**目标**：不用成为算法研究员，但要理解 Transformer 在做什么、上下文窗口意味着什么，否则后面很多工程决策（上下文管理、幻觉、工具调用格式）会知其然不知其所以然。

**要做的事**（详细任务清单与自测见 [stage-0-llm-basics/README.md](stage-0-llm-basics/README.md)）

**自测**：能向别人解释「上下文窗口」「token」「幻觉」「temperature」这四个词。

## 阶段 1：先用透一个 Agent，建立体感（1~2 周）

**目标**：在写代码之前，先通过一个生产级 Agent（ZCode / Claude Code / Cursor 都行）建立对 Agent 行为的直觉。

**要做的事**
1. 给 Agent 一个多步任务（如「把某目录的文件整理归类并写 README」），观察它如何拆解、调工具、自我纠错、何时停下来
2. 通读 [Anthropic《Building Effective Agents》](references/anthropic-building-effective-agents.md)（本地存档，含全部原文配图；中文要点笔记在 `notes/`），重点理解：
   - **Workflow**（人写死流程）与 **Agent**（模型自己决定流程）的架构区别
   - 五种基础模式：prompt chaining、routing、parallelization、orchestrator-workers、evaluator-optimizer
3. 对比阅读 OpenAI 的《A Practical Guide to Building Agents》（`papers/OpenAI_A-Practical-Guide-to-Building-Agents.pdf`），看看两家公司对同一问题的表述差异

**自测**：能画出「一个用户请求进来后，Agent 内部发生了什么」的流程图。

## 阶段 2：手写一个最小 Agent（2~4 周）★ 最重要

**目标**：不依赖任何框架，用 Python + LLM SDK 写一个 200 行左右的最小 Agent。写完再看框架，会发现它们只是帮你管理循环、状态和工具注册。

**核心循环只有这几行：**

```python
while 问题没解决:
    response = llm(history + 工具列表)
    if response 想调用工具:
        result = 执行工具(response.tool_call)
        history.append(result)
    else:
        return response.answer
```

**要做的事**：按 [stage-2-build-agent/README.md](stage-2-build-agent/README.md) 的分步指引实现（动手前可对照 ReAct 论文——你写的循环正是它的实现，导读见 [papers/README.md](papers/README.md)），工具集建议：读文件、执行 shell 命令、搜索，最终让它能完成「在代码库里找所有 TODO 并汇总」。

**自测**：能回答——工具返回报错时 Agent 怎么自我纠正？什么条件下循环该停？为什么工具返回的格式设计会影响成功率？

## 阶段 3：进阶专题（持续深入）

Agent 领域 90% 的工程难点不在「调工具循环」，而在以下四件事，建议按顺序学，每学一个都回到自己的最小 Agent 上改进它：

```mermaid
mindmap
  root((Agent 进阶))
    上下文工程
      历史压缩与摘要
      分层记忆
      上下文窗口的毒性
    工具设计与可靠性
      工具返回格式
      重试与停止条件
      权限与安全
    评测 Evals
      任务级指标
      轨迹评估
      回归测试
    生态与框架
      MCP 协议
      LangGraph / Agent SDK
      多 Agent 编排
```

每个专题配套的官方一手资料：

| 专题 | 本地资料 | 论文/外部 |
|---|---|---|
| 上下文工程 | [Anthropic《Effective Context Engineering》](references/anthropic-effective-context-engineering.md) | — |
| 工具设计 | [Anthropic《Writing Effective Tools》](references/anthropic-writing-effective-tools.md) | — |
| Agent 范式 | — | ReAct（阶段 2/3，导读见 `papers/README.md`）、Reflexion（PDF 已下载） |
| 评测 | [Anthropic《Define success criteria and build evaluations》](references/anthropic-define-success-criteria.md) | Reflexion（PDF 已下载） |
| 多 Agent 编排 | [Anthropic《How we built our multi-agent research system》](references/anthropic-multi-agent-research-system.md) | OpenAI 指南编排章节 |
| MCP | [Anthropic《MCP 介绍》](references/anthropic-mcp-introduction.md) | modelcontextprotocol.io |

**自测**：能给自己的最小 Agent 加上「历史压缩」和「错误重试」，并用一组固定测试任务对比改进前后的成功率。

---

## 配套资源索引

- **论文**：见 [papers/README.md](papers/README.md)，含阅读顺序、每篇导读与下载状态
- **官方文档存档**：见 `references/`（6 篇 Anthropic 官方文章/文档，配图完整，头部有原文链接与时效性标注）；对应的中文要点笔记见 `notes/`
- **课程**：DeepLearning.AI《AI Agents in LangGraph》、Hugging Face Agents Course（免费）
- **源码**：`smolagents`（Hugging Face，几千行，最适合读源码）；进阶读 OpenHands
