# llm-learning

个人的 LLM / Agent 学习工程：包含一条分阶段的学习路线、按阶段整理的资料（论文 PDF、官方文档的本地 Markdown 版）、以及每个阶段的动手实践指引。

## 工程结构

```
llm-learning/
├── README.md                        ← 你在这里：工程总览
├── roadmap.md                       ← 完整学习路线（含 Mermaid 图）
├── papers/                          ← 经典论文 PDF + 导读清单
│   └── README.md                      论文阅读顺序与每篇的导读
├── notes/                           ← 官方文档的本地 Markdown 版（含原文配图）
│   ├── anthropic-building-effective-agents.md      Anthropic《构建高效 Agent》
│   ├── anthropic-effective-context-engineering.md  Anthropic《Agent 上下文工程》
│   ├── anthropic-writing-effective-tools.md        Anthropic《为 Agent 编写高效工具》
│   ├── anthropic-mcp-introduction.md               Anthropic《MCP 协议介绍》
│   └── assets/                                     上述文档的原始配图
├── stage-1-first-look/README.md     ← 阶段一：先用透一个 Agent，建立体感
├── stage-2-build-agent/README.md    ← 阶段二：手写 200 行最小 Agent
└── stage-3-advanced/README.md       ← 阶段三：上下文工程 / 可靠性 / 评测 / MCP
```

## 怎么用这个工程

学习路线的核心思路是 **「先用 → 再造 → 后深入」**，不要一上来啃理论：

1. **阶段一（1~2 周）**：把 ZCode 这类现成 Agent 用透，读 Anthropic 的《Building Effective Agents》（本地版在 `notes/`），建立对 workflow / agent 区别的直觉。
2. **阶段二（2~4 周）**：按 `stage-2-build-agent/README.md` 的指引，用 Python 手写一个 200 行的最小 Agent。这是整个路线里最重要的一步。
3. **阶段三（持续）**：带着实践中遇到的问题，学习上下文工程、工具设计、可靠性、评测、MCP 等进阶主题。

每一阶段的详细任务清单和自测标准，见对应 `stage-*/README.md`；完整路线图见 [roadmap.md](roadmap.md)。

## 资料说明

- **论文 PDF**（`papers/`）：Attention、Chain-of-Thought、Reflexion 三篇来自 NeurIPS 官方 proceedings；OpenAI 的《A Practical Guide to Building Agents》来自 OpenAI 官方 CDN。ReAct 和 Toolformer 两篇仅托管在 arXiv / OpenReview，当前网络环境无法直连，导读清单里附了获取方式。
- **官方文档**（`notes/`）：从 Anthropic 官网抓取并转成 Markdown，正文完整保留，配图已下载到 `notes/assets/` 本地引用，可离线阅读。
- 所有资料在 `papers/README.md` 和 `roadmap.md` 中都标注了「属于哪个阶段」，按需取用即可。
