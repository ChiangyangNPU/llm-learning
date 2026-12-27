# llm-learning

个人的 LLM / Agent 学习工程：包含一条分阶段的学习路线、按阶段整理的资料（论文 PDF、官方文档的本地存档）、每个阶段的动手实践指引，以及自己的笔记与代码产出。

## 工程结构

```
llm-learning/
├── README.md                        ← 你在这里：工程总览
├── roadmap.md                       ← 完整学习路线（含 Mermaid 图）
├── LICENSE                          ← MIT 许可证（覆盖本工程原创内容）
├── stage-0-llm-basics/README.md     ← 阶段 0：LLM 基础补课（穿插进行）
├── stage-1-first-look/              ← 阶段一：先用透一个 Agent，建立体感
│   ├── README.md                      任务清单与自测标准
│   └── observations.md                Agent 行为观察记录（模板）
├── stage-2-build-agent/             ← 阶段二：手写 200 行最小 Agent
│   ├── README.md                      分步实现指引
│   └── my-agent/                      我的 Agent 代码产出（待写）
├── stage-3-advanced/README.md       ← 阶段三：上下文工程 / 可靠性 / 评测 / MCP
├── papers/                          ← 经典论文 PDF + 导读清单
│   └── README.md                      论文阅读顺序与每篇的导读
├── references/                      ← 官方文档的本地存档（英文原文，含原文配图）
│   ├── anthropic-building-effective-agents.md      Anthropic《构建高效 Agent》
│   ├── anthropic-effective-context-engineering.md  Anthropic《Agent 上下文工程》
│   ├── anthropic-writing-effective-tools.md        Anthropic《为 Agent 编写高效工具》
│   ├── anthropic-mcp-introduction.md               Anthropic《MCP 协议介绍》
│   ├── anthropic-define-success-criteria.md        Anthropic《定义成功标准并构建评测》
│   ├── anthropic-multi-agent-research-system.md    Anthropic《多 Agent 研究系统复盘》
│   └── assets/                                     上述文档的原始配图
├── notes/                           ← 我的笔记：references/ 每篇的中文要点 + 个人思考
│   ├── building-effective-agents.md
│   ├── effective-context-engineering.md
│   ├── writing-effective-tools.md
│   ├── mcp-introduction.md
│   ├── define-success-criteria.md
│   └── multi-agent-research-system.md
├── evals/                           ← 阶段三评测专题的回归测试产出
│   └── README.md                      目录约定与记录格式
└── docs/
    └── git-multi-remote.md          ← Git 双远程同步指南（运维文档，与学习内容无关）
```

## 怎么用这个工程

学习路线的核心思路是 **「先用 → 再造 → 后深入」**，不要一上来啃理论：

0. **阶段 0（穿插进行）**：补 LLM 基础——读 Attention、CoT 两篇论文的直觉部分，动手调一次 LLM API。见 [stage-0-llm-basics/README.md](stage-0-llm-basics/README.md)。
1. **阶段一（1~2 周）**：把 ZCode 这类现成 Agent 用透，读 Anthropic 的《Building Effective Agents》（存档在 `references/`，中文要点在 `notes/`），建立对 workflow / agent 区别的直觉，观察记录写进 `observations.md`。
2. **阶段二（2~4 周）**：按 [stage-2-build-agent/README.md](stage-2-build-agent/README.md) 的指引，在 `my-agent/` 里用 Python 手写一个 200 行的最小 Agent。这是整个路线里最重要的一步。
3. **阶段三（持续）**：带着实践中遇到的问题，学习上下文工程、工具设计、评测、MCP 等进阶专题；每学一个专题就回头改进自己的最小 Agent，并在 [evals/](evals/README.md) 用固定任务集对比改进前后的成功率。

每一阶段的详细任务清单和自测标准，见对应 `stage-*/README.md`；完整路线图见 [roadmap.md](roadmap.md)。

## 资料说明

- **论文 PDF**（`papers/`）：六篇全部本地化——Attention、Chain-of-Thought、Reflexion 来自 NeurIPS 官方 proceedings；ReAct、Toolformer 来自 arXiv；OpenAI 的《A Practical Guide to Building Agents》来自 OpenAI 官方 CDN。
- **官方文档存档**（`references/`）：从 Anthropic 官网抓取并转成 Markdown，正文完整保留，配图已下载到 `references/assets/` 本地引用，可离线阅读。每篇头部标注了原文链接、发布日期、抓取日期与时效性提示——**协议/生态类内容（尤其 MCP）演进很快，细节以官方最新文档为准**。
- **我的笔记**（`notes/`）：对应 `references/` 每篇的中文要点笔记，是费曼复述的底稿；每篇末尾的「我的思考 / 实践记录」随学习进度持续补充。
- 所有资料在 `papers/README.md` 和 `roadmap.md` 中都标注了「属于哪个阶段」，按需取用即可。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=ChiangyangNPU/llm-learning&type=Date&theme=dark" />
  <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=ChiangyangNPU/llm-learning&type=Date" />
  <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=ChiangyangNPU/llm-learning&type=Date" />
</picture>

## 许可证

本工程的原创内容（学习路线、阶段指引、笔记等）以 [MIT License](LICENSE) 发布。`papers/` 中的论文 PDF 与 `references/` 中的官方文档存档著作权归原作者/机构所有，此处仅作个人学习用途的本地存档，不适用上述许可。
