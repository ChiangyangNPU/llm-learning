# 阶段二：手写一个最小 Agent ★ 整条路线中最重要的一步

> 目标周期：2~4 周。规则：**不使用任何 Agent 框架**，只用 LLM SDK（OpenAI / Anthropic / 智谱任选）+ Python 标准库。目标约 200 行代码。产出统一放在 [my-agent/](my-agent/) 目录。

## 为什么要手写

所有框架（LangGraph、Agent SDK、smolagents……）的内核都是同一个循环：**「LLM 看到历史和工具列表 → 决定调用工具或回答 → 执行工具 → 结果进历史 → 重复」**。手写过一遍之后，框架对你就是透明的一层封装；跳过这一步直接学框架，永远只能停在「会调 API」的层面。

## 分步实现指引

### Step 1：裸调用（~20 行）

- [ ] 直接用 SDK 调一次 chat API，实现一个多轮对话程序（`messages` 列表自己维护）
- [ ] 思考：上下文窗口是有限的，历史该怎么截断？

### Step 2：接入第一个工具（~40 行）

- [ ] 定义工具 schema（JSON Schema 格式的 name/description/parameters）
- [ ] 实现 dispatch：模型返回工具调用请求 → 本地执行（先做一个 `read_file(path)`）→ 把结果以 tool 消息追加进历史
- [ ] 思考：工具的 description 写得含糊会怎样？试一下，观察模型误调

### Step 3：加齐工具集 + 主循环（~80 行）

- [ ] 工具集：`read_file` / `run_command`（shell，注意安全）/ `search_code`（grep 封装）
- [ ] 实现完整 while 循环：模型连续多轮调用工具，直到它给出最终答案
- [ ] 设置**停止条件**：最大轮数上限；工具连续失败 N 次则询问用户

### Step 4：可靠性打磨（~60 行）

- [ ] 工具报错时不崩溃：把报错信息作为工具结果返回给模型，让它自我纠正（这是 Agent 可靠性的核心技巧）
- [ ] 给 `run_command` 加确认机制：危险命令先打印并等待用户 y/n
- [ ] 记录完整轨迹（trajectory）到 JSON 文件，供事后分析

### Step 5：验收任务

让它独立完成，不干预中途过程：

- [ ] 「统计当前目录下所有 Python 文件的行数并排序」
- [ ] 「在这个代码库里找出所有 TODO，按文件汇总」
- [ ] 「读一份日志文件，总结里面出现过的错误类型」

## 自测标准

- [ ] 能画出自己 Agent 的数据流（消息列表里都有哪些角色的消息）
- [ ] 能回答：工具返回报错时模型靠什么机制自我纠正？
- [ ] 能回答：为什么工具返回结果用「结构化 + 简洁」的格式成功率更高？
- [ ] 能回答：什么情况下该让循环停下来而不是继续重试？

## 参考实现（读完自己的代码之后再对照）

- ReAct 论文官方代码：github.com/ysymyth/ReAct（纯 prompt + 循环，和你的实现同构）
- Hugging Face `smolagents` 源码：生产化的同款循环
- Anthropic Cookbook 的 patterns 示例（见 `../references/anthropic-building-effective-agents.md`「When and how to use frameworks」一节的 cookbook 链接）
