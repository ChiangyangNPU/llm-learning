# 论文清单与导读

按推荐阅读顺序排列。**标注「阶段」表示它服务于 `roadmap.md` 中的哪个学习阶段。**

```mermaid
flowchart TD
    A[Attention Is All You Need<br/>LLM 的地基] --> B[Chain-of-Thought<br/>推理能力的地基]
    B --> C[ReAct<br/>Agent 范式的起点]
    C --> D[Toolformer<br/>让模型自学用工具]
    C --> E[Reflexion<br/>自我反思改进]
    D --> F[OpenAI Agent 实战指南<br/>工业视角]
    E --> F
```

## 阅读顺序与状态

| # | 论文 | 年份/会议 | 对应阶段 | 本地 PDF |
|---|---|---|---|---|
| 1 | Attention Is All You Need | 2017 / NeurIPS | 阶段 0 | ✅ 已下载 |
| 2 | Chain-of-Thought Prompting Elicits Reasoning | 2022 / NeurIPS | 阶段 0 | ✅ 已下载 |
| 3 | OpenAI: A Practical Guide to Building Agents | 2025 / OpenAI 官方 | 阶段 1 | ✅ 已下载 |
| 4 | ReAct: Synergizing Reasoning and Acting | 2022 / ICLR 2023 | 阶段 2/3 | ⚠️ 需自取（见文末） |
| 5 | Toolformer: Language Models Can Teach Themselves to Use Tools | 2023 / Meta AI | 阶段 3 | ⚠️ 需自取（见文末） |
| 6 | Reflexion: Language Agents with Verbal Reinforcement Learning | 2023 / NeurIPS | 阶段 3 | ✅ 已下载 |

---

## 每篇导读

### 1. Attention Is All You Need（Vaswani et al., 2017）

Transformer 架构的开山之作，今天所有 LLM 的地基。**重点读**：第 3.2 节 Scaled Dot-Product Attention 的直觉（每个 token 「看」序列中所有其他 token，按相关性加权更新自己）；Multi-Head Attention 就是让模型从多个不同角度同时「看」。**可以跳过**：训练细节、BLEU 分数。读不懂数学没关系，抓住「注意力 = 动态加权的信息汇聚」这个直觉即可。

### 2. Chain-of-Thought Prompting（Wei et al., 2022）

只需在 few-shot 示例里加入「一步步推理」的中间过程，大模型在数学/逻辑题上的准确率就能大幅跃升。这篇是后面一切「推理式 Agent」的根基——ReAct 的「思考轨迹」直接继承自这里。**重点读**：图 1 的三种 prompting 对比和第 3 节的消融实验（模型太小时 CoT 反而无效——这是理解「涌现能力」的好入口）。

### 3. OpenAI: A Practical Guide to Building Agents（2025）

OpenAI 官方的工程指南，从产品视角讲：什么时候该上 Agent、单 Agent 与多 Agent 的编排模式、工具设计、防护栏（guardrails）。与 Anthropic 那篇（`../references/anthropic-building-effective-agents.md`）对照着读，看两家对「workflow vs agent」「何时该用框架」的共识与分歧，比单独读任何一篇收获都大。

### 4. ReAct: Synergizing Reasoning and Acting in Language Models（Yao et al., 2022）⚠️

**Agent 领域被引用最多的论文**，现代 Agent 的直接范式来源。核心思想：让模型交替生成「思考轨迹（reasoning trace）」和「行动（action）」，行动的结果返回给模型再决定下一步。今天所有 coding agent（包括 ZCode）的「调用工具 → 观察结果 → 再决策」循环就是 ReAct。**重点读**：图 1（对比 Act-only / Reason-only / ReAct 三种模式的实际行为）和第 2 节的 prompt 格式。配套官方代码：github.com/ysymyth/ReAct（正是阶段二手写练习的参考实现）。

### 5. Toolformer（Schick et al., Meta AI, 2023）⚠️

回答「模型怎么学会用工具」：通过对语料自监督地插入 API 调用示例（先采样、再筛选能降低损失函数的调用），模型无需人工标注就学会了何时调用计算器/搜索/翻译。**重点读**：第 2 节方法流程（sampling → filtering → fine-tuning 三步）。它在工程上已被 function calling 取代，但「工具使用的本质是插入文本」这个视角仍然深刻。

### 6. Reflexion（Shinn et al., 2023）

给 Agent 装上「复盘」能力：任务失败后，模型用自然语言总结失败原因，存入情景记忆，下次尝试时带上这段反思。无需微调，纯 prompt 层面实现「verbal reinforcement learning」。**重点读**：图 2 的 Actor-Evaluator-Self-Reflection 三组件架构——它也是今天「多 Agent 编排」里 evaluator 角色的原型。

---

## ⚠️ 两篇未下载论文的获取方式

ReAct（arXiv:2210.03629）与 Toolformer（arXiv:2302.04761）仅托管在 arXiv 与 OpenReview，当前网络无法直连。获取方式任选其一：

```bash
# 有代理环境时：
curl -L https://arxiv.org/pdf/2210.03629 -o ReAct_2210.03629.pdf
curl -L https://arxiv.org/pdf/2302.04761 -o Toolformer_2302.04761.pdf
```

或浏览器访问 `arxiv.org/abs/2210.03629`、`arxiv.org/abs/2302.04761` 下载后放入本目录。已下载 PDF 的官方来源：NeurIPS proceedings（papers.nips.cc）与 OpenAI CDN。
