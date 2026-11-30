---
title: Deep Agents 实战案例精选
sidebar_position: 7
tags: [Deep Agents, 案例, 深度研究, LangGraph]
---

# Deep Agents 实战案例精选

> 理论笔记见 [Deep Agents](/notes/agent-frameworks/python-frameworks/deepagents)。这里是值得照着读、照着改的开源案例，按上手顺序排。

## 入门首选：官方 examples

[langchain-ai/deepagents/examples](https://github.com/langchain-ai/deepagents/tree/main/examples) 每个示例都有独立 README，能直接和本站已有项目对照：

| 示例 | 做什么 | 对照本站内容 | 建议 |
|------|--------|--------------|------|
| [deep_research](https://github.com/langchain-ai/deepagents/tree/main/examples/deep_research) | Tavily 多步网络研究，并行子 Agent，策略性反思 | 子 Agent 委派、RAG 检索 | 第一个读，结构最清晰 |
| content-builder-agent | 写博客、LinkedIn、推文；带 AGENTS.md 记忆、Skills、子 Agent | 与课程第 3、7、8 章同一模板 | 学 Skills 与记忆 |
| text-to-sql-agent | Chinook 示例库上规划加技能工作流，自然语言转 SQL | [Text-to-SQL](./04-text-to-sql.md)、[Chat BI](./06-chat-bi/01-overview.md) | 对比手写链路与 Harness 的差别 |
| deploy-mcp-docs-agent | 通过 MCP 检索 LangChain 文档的研究 Agent | [MCP](/notes/agent-frameworks/python-frameworks/mcp) | 学 MCP 接入与部署 |
| deploy-coding-agent | 在 LangSmith 沙箱里运行的自主编码 Agent | 沙箱执行 | 学安全执行代码 |
| rubric_middleware | 评分模型给 rubric 反馈，循环改到满足标准 | [评估与调优](/notes/evaluation/tracing) | 学自评迭代（Beta） |
| ralph_mode | 每轮全新上下文的自主循环，状态存文件 | 长任务与上下文管理 | 理解文件系统当记忆 |
| deploy-gtm-agent / async-subagent-server | 同步加异步子 Agent 协作；自托管异步子 Agent 服务 | 多 Agent 协作 | 进阶 |

另外有 better-harness（评估驱动优化 Harness）、nvidia_deep_agent、llm-wiki 等，偏进阶，可后看。

## 社区深度研究项目

都以官方 deep_research 为蓝本做了变体，适合练「改一处、看效果」：

| 项目 | 特点 |
|------|------|
| [youdotcom-oss/deepagents_deepresearch](https://github.com/youdotcom-oss/deepagents_deepresearch) | 把 Tavily 换成 You.com 搜索，编排 Agent 不直接搜索，只有研究子 Agent 持有搜索工具，权限划分清楚 |
| [rohitj861/Deep-Research-Langchain](https://github.com/rohitj861/Deep-Research-Langchain) | Streamlit 界面，自带最小 quickstart 和命令行入口，适合做成演示 |
| [jontanil/Deep-Research-Agent](https://github.com/jontanil/Deep-Research-Agent) | 深度 / 快速两种模式，环境变量配置，SerpAPI 搜索 |
| [langchain-samples/Liam-Deepagent-Demo](https://github.com/langchain-samples/Liam-Deepagent-Demo) | 生产形态：LangGraph Studio 本地调试，经 LangSmith 部署 |

前端可以用官方的 [deep-agents-ui](https://github.com/langchain-ai/deep-agents-ui)，它能直接连上 deep_research 示例，省去自己写界面。

## 课程配套实验

[《Deep Agents 实战》](https://github.com/datawhalechina/deepagents-in-action) 的实验模板与章节对应如下，建议学完对应章节再做：

| 模板 | 对应章节 |
|------|----------|
| content-builder | 3、7、8、11 |
| research | 4、5、6 |
| mcp | 9、12 |
| sandbox | 10 |
| streaming | 14 |
| subagents-dynamic | 15、16 |

第 6、8、9、11 章的模板需要按正文补代码才能跑通，这本身就是练习。

## 推荐的实战路线

1. **跑通 deep_research**：配好模型和搜索 key，用 deep-agents-ui 看规划、文件、子 Agent 的全过程。
2. **做一次替换**：把搜索工具换成别的（参考 You.com 变体），理解「谁持有工具」。
3. **做一个自己的小项目**：例如给本博客做「读某篇笔记并生成复习卡片」的 Agent，用文件系统存卡片、Skills 固化格式。
4. **补上线能力**：加 Human-in-the-Loop 审批、文件权限、Tracing，对照 [评估与调优](/notes/evaluation/tracing)。
5. **复盘对比**：与 [Chat BI](./06-chat-bi/04-agent-loop.md) 的手写 Agent 循环比较，哪些是 Harness 帮你做了，哪些仍要自己把关。

## 使用提示

- 版本变化快，先看各仓库 README 标注的版本与 Python 要求，再装依赖。
- 示例都要模型 key，研究类还要搜索服务 key，注意额度和成本。
- 社区仓库我只看了说明页，没有逐个核对许可与维护状态，引用前请自行确认。
