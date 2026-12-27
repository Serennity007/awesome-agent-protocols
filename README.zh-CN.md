# Awesome Agent Protocols

[English](README.md) | [简体中文](README.zh-CN.md)

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re) ![License: MIT](https://img.shields.io/badge/license-MIT-green.svg) ![Validate](https://github.com/Serennity007/awesome-agent-protocols/actions/workflows/validate.yml/badge.svg)

> AI Agent 的互操作层：连接工具、对等 Agent、编辑器、用户界面与支付。

单个 Agent 是 Demo；要与其他 Agent、工具和应用对话，就需要协议。本清单梳理开放规范、官方 SDK、开发工具与实现框架：MCP 连接工具与上下文，A2A 连接对等 Agent，ACP 连接编辑器与 Agent，AG-UI 处理前端事件，AP2 面向支付。

Star 数为 2026-12-26 快照，协议生态变化很快。优先选带版本号的规范、官方 SDK，以及注明所实现草案或版本的仓库。协议只提供结构，不提供信任；每个对端都要认证和授权。

**快照日期 2026-12-26** · **25 个条目** · **4 个分节** · **25 个 GitHub 仓库**

## 按约束选型

| 你需要什么 | 从这里开始 |
| --- | --- |
| 快速编写 Python MCP 服务器 | [FastMCP](https://github.com/PrefectHQ/fastmcp) |
| 使用官方 TypeScript MCP SDK | [MCP TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk) |
| 检查和测试 MCP 服务器 | [MCP Inspector](https://github.com/modelcontextprotocol/inspector) |
| 让一个 Agent 与另一个 Agent 通信 | [A2A Protocol](https://github.com/a2aproject/A2A) |
| 把编辑器连接到编码 Agent | [Agent Client Protocol](https://github.com/agentclientprotocol/agent-client-protocol) |
| 把 Agent 事件流接入前端 | [AG-UI](https://github.com/ag-ui-protocol/ag-ui) |
| 让 Agent 发起支付 | [AP2](https://github.com/google-agentic-commerce/AP2) |
| 查找社区 MCP 服务器 | [MCP Registry](https://github.com/modelcontextprotocol/registry) |

## AI Builder 系列

本清单是 AI Builder 十三个合集之一，从本地运行、协议、技能、Harness 与生成式界面，到创作生产、推理、记忆、上下文、评测、合成数据、时间序列与自主科研，覆盖构建 AI 系统的主要层：

| 合集 | 关注点 |
| --- | --- |
| [Agent 记忆](https://github.com/Serennity007/awesome-agent-memory) | 记忆层、时序图谱、基准与论文 |
| [Agent 评测](https://github.com/Serennity007/awesome-agent-evals) | Agent 基准、评测框架与可观测性工具 |
| [本地 AI](https://github.com/Serennity007/awesome-local-ai) | 推理运行时、桌面应用、端侧部署与本地微调 |
| [LLM 推理](https://github.com/Serennity007/awesome-llm-reasoning) | 开源推理模型、RLVR 后训练、推理时计算与基准 |
| [AI 科学家](https://github.com/Serennity007/awesome-ai-scientists) | 自主科研系统、深度研究与科研 Agent |
| [合成数据](https://github.com/Serennity007/awesome-synthetic-data) | 数据生成、治理、开放数据集与表格/医疗模拟 |
| [Agent 协议](https://github.com/Serennity007/awesome-agent-protocols) | MCP、A2A、ACP、AG-UI、AP2 规范、SDK 与框架 |
| [时间序列基础模型](https://github.com/Serennity007/awesome-time-series-foundation-models) | 预训练预测模型、概率基线、工具库与基准 |
| [Agent Skills](https://github.com/Serennity007/awesome-agent-skill-packs) | 工程、设计、科研、安全与知识工作的 SKILL.md 技能包 |
| [Agent Harness](https://github.com/Serennity007/awesome-agent-harnesses) | 编码 Agent 运行时、集群、远程控制、护栏与 DeepSeek Harness 生态 |
| [上下文工程](https://github.com/Serennity007/awesome-context-engineering) | token 压缩、持久上下文、代码库图谱、检索与规格驱动工作流 |
| [生成式 UI](https://github.com/Serennity007/awesome-generative-ui) | Agent 前端、生成式 UI 协议、设计工程组件与 AI 设计工作台 |
| [AI 创作生产](https://github.com/Serennity007/awesome-ai-creative-production) | Agent 视频流水线、代码驱动影视工艺、生成式视频/音频模型与创作运行时 |

## 目录

- [核心协议规范](#核心协议规范)
- [官方 SDK 与开发工具](#官方-sdk-与开发工具)
- [开发框架与适配器](#开发框架与适配器)
- [示例与学习资源](#示例与学习资源)
- [收录原则](#收录原则)

## 核心协议规范

权威规范与官方扩展。选实现之前先读这些。

| 项目 | 它解决什么 | Stars |
| --- | --- | ---: |
| [Model Context Protocol](https://github.com/modelcontextprotocol/modelcontextprotocol) | MCP 的规范与文档：连接 AI 应用与外部工具、资源和提示的标准。 | 10.0k |
| [MCP Apps](https://github.com/modelcontextprotocol/ext-apps) | MCP Apps 官方规范与 SDK：由 MCP 服务器提供、嵌入 AI 聊天客户端的交互式 UI 协议。 | 3.3k |
| [A2A Protocol](https://github.com/a2aproject/A2A) | Agent2Agent 开放协议与规范，用于不透明 Agent 应用之间的通信与互操作。 | 27.1k |
| [Agent Client Protocol](https://github.com/agentclientprotocol/agent-client-protocol) | ACP：把任意代码编辑器连接到任意编码 Agent 的协议，类似面向 Agent 会话的 LSP。 | 5.0k |
| [AG-UI](https://github.com/ag-ui-protocol/ag-ui) | Agent-User Interaction Protocol，把 Agent 事件、状态和工具调用流式接入前端应用。 | 24.0k |
| [AP2](https://github.com/google-agentic-commerce/AP2) | Agent Payments Protocol：安全、可互操作的 Agent 发起支付开放规范与示例。 | 3.3k |
| [AgentNetworkProtocol](https://github.com/agent-network-protocol/AgentNetworkProtocol) | ANP：面向开放 Agent 网络的发现、身份与通信开放协议。 | 1.5k |

## 官方 SDK 与开发工具

协议项目维护的语言 SDK、注册中心与测试工具。

| 项目 | 它解决什么 | Stars |
| --- | --- | ---: |
| [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk) | 官方 Python SDK，用同步和异步 API 构建 MCP 服务器与客户端。 | 25.3k |
| [MCP TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk) | 官方 TypeScript SDK，用于 MCP 服务器和客户端，包含 Streamable HTTP 与 stdio 传输。 | 14.0k |
| [MCP Go SDK](https://github.com/modelcontextprotocol/go-sdk) | 官方 Go SDK，用于 MCP 服务器和客户端，与 Google 合作维护。 | 5.5k |
| [MCP Java SDK](https://github.com/modelcontextprotocol/java-sdk) | 官方 Java SDK，用于 MCP 服务器和客户端，与 Spring AI 共同维护。 | 3.8k |
| [MCP Kotlin SDK](https://github.com/modelcontextprotocol/kotlin-sdk) | 官方 Kotlin SDK，用于 MCP 服务器和客户端，与 JetBrains 共同维护。 | 1.5k |
| [MCP Rust SDK](https://github.com/modelcontextprotocol/rust-sdk) | 用于构建 MCP 服务器与客户端的官方 Rust SDK。 | 4.3k |
| [MCP Inspector](https://github.com/modelcontextprotocol/inspector) | 面向 MCP 服务器的确定性测试与调试工具。 | 11.6k |
| [MCP Registry](https://github.com/modelcontextprotocol/registry) | 社区驱动的 MCP 服务器注册服务，带命名空间与元数据校验。 | 7.6k |
| [A2A Python SDK](https://github.com/a2aproject/a2a-python) | 实现 Agent2Agent 协议的官方 Python SDK。 | 2.3k |
| [A2A JavaScript SDK](https://github.com/a2aproject/a2a-js) | 实现 Agent2Agent 协议的官方 JavaScript SDK。 | 668 |

## 开发框架与适配器

以更少样板代码暴露协议能力的高层库。生产使用前核对其支持的规范版本。

| 项目 | 它解决什么 | Stars |
| --- | --- | ---: |
| [FastMCP](https://github.com/PrefectHQ/fastmcp) | Python 风格的 MCP 服务器与客户端框架，提供服务端工具、资源、提示、鉴权与部署辅助。 | 29.1k |
| [FastMCP (TypeScript)](https://github.com/punkpeye/fastmcp) | 用于构建 MCP 服务器的 TypeScript 框架，提供会话、鉴权与传输辅助。 | 3.3k |
| [mcp-use](https://github.com/mcp-use/mcp-use) | 全栈 MCP 框架，用于构建 MCP Apps 与服务器，并把 Agent 接入 MCP 工具。 | 11.1k |
| [LangChain MCP Adapters](https://github.com/langchain-ai/langchain-mcp-adapters) | 把 MCP 工具转换为 LangChain、LangGraph 工具的适配器；已归档，作为迁移参考保留。 | 3.6k |
| [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) | 轻量多 Agent 框架，集成 MCP 工具、handoff、护栏与追踪。 | 31.6k |
| [Google ADK](https://github.com/google/adk-python) | 代码优先的 Python Agent 工具包，支持多 Agent 组合、工具集成、评测与部署。 | 22.8k |

## 示例与学习资源

可运行示例与课程式指南，用于动手学习协议。

| 项目 | 它解决什么 | Stars |
| --- | --- | ---: |
| [A2A Samples](https://github.com/a2aproject/a2a-samples) | 展示 Agent2Agent 协议交互与编排模式的示例 Agent 和应用。 | 1.9k |
| [MCP for Beginners](https://github.com/microsoft/mcp-for-beginners) | 开源 MCP 入门课程，用 .NET、Java、TypeScript、JavaScript、Rust、Python 跨语言示例讲解基础。 | 17.9k |

## 收录原则

- 把传输与语义分开：stdio、Streamable HTTP、SSE、WebSocket 或事件流只是管道，能力协商与 schema 才是契约。
- 先画信任边界。暴露工具、文件或支付的服务器需要限定权限的凭据、最小权限与明确用户同意。
- 上线前固定协议修订版本，并用官方一致性工具或 Inspector 测试。
- 协议可以组合：MCP server 在 A2A Agent 后面、再被 AG-UI 前端连接很常见。写清哪一跳负责身份与授权。
- 生产优先官方 SDK，学习协议本身时写一个小客户端更有帮助。

## 参与贡献

每个 PR 只加一个规范、SDK、工具或框架。注明实现的协议与版本、语言/运行时、是否官方。未发布草案的猜测、停止维护的 SDK，以及没有协议实现的通用 Agent 框架不收录。

提交前请阅读 [CONTRIBUTING.md](CONTRIBUTING.md)，并运行 `python scripts/build.py --check` 与 `python -m unittest discover -s tests -v`。

## License

MIT — see [LICENSE](LICENSE).
