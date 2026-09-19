# 我的最小 Agent（阶段二产出）

代码统一写在这里。规则（见 [../README.md](../README.md)）：**不使用任何 Agent 框架**，只用 LLM SDK + Python 标准库，目标约 200 行。

建议的文件组织：

```
my-agent/
├── main.py         # 入口：接收任务，启动循环
├── agent.py        # 主循环：while 未完成 → 调 LLM → 是工具调用则执行并追加历史
├── tools.py        # read_file / run_command / search_code 的 schema 与实现
└── trajectories/   # Step 4 记录的轨迹 JSON（事后分析用）
```

进度对照（对应 [../README.md](../README.md) 的分步指引）：

- [ ] Step 1 裸调用（~20 行）
- [ ] Step 2 接入第一个工具（~40 行）
- [ ] Step 3 工具集 + 主循环（~80 行）
- [ ] Step 4 可靠性打磨（~60 行）
- [ ] Step 5 验收任务全部通过

> 写完并通过自测之前，不要看 ../README.md 末尾的参考实现。
