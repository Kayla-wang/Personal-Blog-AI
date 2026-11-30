---
title: Deep Agents（Agent Harness）
sidebar_position: 8
tags: [Agent, Deep Agents, LangChain, LangGraph, Harness]
---

# Deep Agents

> 在 LangChain / LangGraph 之上的 Agent Harness：开箱即用的规划、文件系统、子 Agent 与上下文管理

## 概述

LangChain 提供「积木」，LangGraph 提供「运行时」，而 **Deep Agents 是一套预先配好的 Harness**：创建 Agent 时就已经带上任务规划、虚拟文件系统、子 Agent 委派和上下文压缩，适合需要几十步、跨多个文件的长任务（深度研究、写作、编码）。

| 层次 | 代表 | 你要做的事 |
|------|------|-----------|
| Framework | LangChain | 自己组装模型、工具、循环 |
| Runtime | LangGraph | 自己画状态图、控制流转 |
| **Harness** | **Deep Agents** | 给模型、提示词、工具，其余默认就绪 |

## 最小示例

```bash
uv add deepagents
```

```python
from deepagents import create_deep_agent

agent = create_deep_agent(
    model="provider:model-name",   # 换成你自己的模型标识
    system_prompt="You are a research assistant.",
)
result = agent.invoke({"messages": "Research LangGraph and write a summary"})
```

返回值是 LangGraph 的编译图，所以 `invoke` / `stream`、checkpointer、LangSmith tracing 都沿用 LangGraph 的用法。

## 四个核心能力

1. **任务规划**：先把大任务拆成 todo 列表，再逐项推进并更新状态，防止长任务中途跑偏。
2. **虚拟文件系统**：把中间结果、长工具输出写到文件而不是塞进上下文，是它的 Context Engineering 核心。后端可以是内存状态、本地磁盘、沙箱或远程存储。
3. **子 Agent 与上下文隔离**：主 Agent 把子任务委派出去，子 Agent 在独立上下文里干活，只回传结论，主上下文保持干净。
4. **上下文管理**：长对话自动摘要、大体积工具结果落盘。

在此之上还有：Skills（可复用能力包）、长期记忆、Human-in-the-Loop 审批、沙箱执行、文件系统权限、MCP 工具接入。

## 与已学内容的关系

- 子 Agent 委派对应 [多 Agent 设计模式](../../05-agent-patterns/patterns/01-single-agent.md) 中的 Supervisor 思路。
- 它的底层就是 LangGraph，所以 [LangGraph](./02-langgraph.md) 的状态、检查点、流式概念可以直接迁移。
- 外部工具通过 [MCP](./07-mcp.md) 接入。

## 学习路线：沧海九粟《Deep Agents 实战》

作者沧海九粟（LangChain 官方认证大使）把 Deep Agents 写成了开源中文课程，每章带实验模板，是目前最系统的中文资料。

- 仓库：[datawhalechina/deepagents-in-action](https://github.com/datawhalechina/deepagents-in-action)
- 在线阅读：[datawhalechina.github.io/deepagents-in-action](https://datawhalechina.github.io/deepagents-in-action/)
- 许可：课程文字 CC BY-NC-SA 4.0，网站源码 MIT。本笔记只做导读和个人理解，不转载原文；需要细节请读原课程。
- 版本：课程从 0.5 起步，推荐 0.7.x，从旧版升级先看 v0.7 迁移说明。GitHub 上有不少同名镜像仓库，以 datawhalechina 这份为准。

### 章节地图

| 阶段 | 章节 | 重点 | 实验模板 |
|------|------|------|----------|
| 认知 | 1 从 Framework 到 Harness | Deep Agents 的设计动机 | |
| 认知 | 2 快速上手 | 5 分钟跑通第一个 Agent | |
| 核心 | 3 虚拟文件系统 | Context Engineering | content-builder |
| 核心 | 4 任务规划与分解 | todo 驱动的长任务 | research |
| 核心 | 5 子 Agent 与上下文隔离 | 委派与回传 | research |
| 核心 | 6 异步子 Agent | 并行驱动多个子任务 | research |
| 进阶 | 7 Skills | 可复用能力包 | content-builder |
| 进阶 | 8 长期记忆 | 跨对话记忆 | content-builder |
| 进阶 | 9 Human-in-the-Loop | 敏感操作审批 | mcp |
| 进阶 | 10 沙箱执行 | 安全运行代码 | sandbox |
| 进阶 | 11 文件系统权限 | 声明式读写边界 | content-builder |
| 进阶 | 12 MCP | 标准协议扩展工具 | mcp |
| 前沿 | 13–17 | Rubric 自评迭代、Streaming、Interpreters、Dynamic Subagents、模型路由 | 见仓库 |

前沿章节大多是 Beta，对版本号要求严格（如 Interpreters 需 Python 3.11+），照着仓库标注的版本装。

### 建议的学习顺序

先读第 1–2 章跑通，再按「3 → 4 → 5」吃透三大核心；其余按需要挑：要上线看 9、10、11，要接外部系统看 12。

实战案例见 [Deep Agents 实战案例精选](/projects/deepagents-cases)。
