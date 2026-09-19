# 《MCP 介绍》要点笔记

> 对应存档：[references/anthropic-mcp-introduction.md](../references/anthropic-mcp-introduction.md)（Anthropic，2024-11 公告）｜ 阶段三专题 4 主读
> ⚠️ 存档是发布公告，协议此后演进很快；细节以 [modelcontextprotocol.io](https://modelcontextprotocol.io) 为准，本笔记只固化「它解决什么问题」。

## 核心概念（用我的话复述）

1. **解决的问题**：每个 AI 应用 × 每个数据源都要单独写连接器，N×M 的碎片化集成无法扩展 → 一个开放标准，把碎片化集成收敛为「对协议编程」。
2. **架构**：client-server。MCP **server** 暴露数据与能力；MCP **client**（AI 应用一侧）连接 server。双向、安全。
3. **发布时落地了三件套**：协议规范 + 开源 SDK；Claude Desktop 的本地 MCP server 支持；预建 server 仓库（Google Drive、Slack、GitHub、Git、Postgres、Puppeteer 等）。
4. **对 Agent 的意义**：工具与上下文接入标准化之后，Agent 跨工具、跨数据源移动时能保持上下文；生态可以分工——写 server 的人和写 agent 的人不必是同一批人。
5. **和阶段二手写工具的关系**：阶段二的工具是「内置在循环里的函数」；MCP 把「工具的定义与执行」外置成独立进程/服务——理解了两端，就理解了为什么说 MCP 是 Agent 的 USB-C。

## 动手对照（阶段三专题 4 的改进目标）

- 用官方 Python SDK 写一个最小 MCP server（暴露 1~2 个工具）
- 给最小 Agent 加 MCP client，让它通过协议调用自己写的 server

## 我的思考 / 实践记录

- （待补充：动手后填写——握手、工具发现、调用三步分别发生了什么？）
