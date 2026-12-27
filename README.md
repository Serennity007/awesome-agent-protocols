# Awesome Agent Protocols

[English](README.md) | [简体中文](README.zh-CN.md)

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re) ![License: MIT](https://img.shields.io/badge/license-MIT-green.svg) ![Validate](https://github.com/Serennity007/awesome-agent-protocols/actions/workflows/validate.yml/badge.svg)

> The interoperability layer for AI agents: tools, peer agents, editors, user interfaces and payments.

A single agent is a demo; agents that talk to other agents, tools and applications need protocols. This list maps the open specifications, official SDKs, developer tools and frameworks that implement them — MCP for tools and context, A2A for peer agents, ACP for editor–agent links, AG-UI for front-end events and AP2 for payments.

Star counts are a 2026-12-26 snapshot. Protocol ecosystems move quickly: prefer versioned specifications, official SDKs and implementations that state which draft or release they target. A protocol provides structure, not trust; authenticate and authorize every peer.

**Snapshot 2026-12-26** · **25 entries** · **4 sections** · **25 GitHub repositories**

## Pick by constraint

| What you need | Start with |
| --- | --- |
| Build a Python MCP server quickly | [FastMCP](https://github.com/PrefectHQ/fastmcp) |
| Use the official TypeScript MCP SDK | [MCP TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk) |
| Inspect and test an MCP server | [MCP Inspector](https://github.com/modelcontextprotocol/inspector) |
| Connect one agent to another agent | [A2A Protocol](https://github.com/a2aproject/A2A) |
| Connect an editor to a coding agent | [Agent Client Protocol](https://github.com/agentclientprotocol/agent-client-protocol) |
| Stream agent events into a front end | [AG-UI](https://github.com/ag-ui-protocol/ag-ui) |
| Let agents initiate payments | [AP2](https://github.com/google-agentic-commerce/AP2) |
| Find a community MCP server | [MCP Registry](https://github.com/modelcontextprotocol/registry) |

## The AI Builder series

This list is one of thirteen AI Builder collections, covering the layers of building AI systems from local runtimes, skills, harnesses and generative interfaces to creative production, memory, evaluation, time series and autonomous research:

| Collection | Focus |
| --- | --- |
| [Agent Memory](https://github.com/Serennity007/awesome-agent-memory) | Memory layers, temporal graphs, benchmarks and papers |
| [Agent Evals](https://github.com/Serennity007/awesome-agent-evals) | Agent benchmarks, evaluation frameworks and observability |
| [Local AI](https://github.com/Serennity007/awesome-local-ai) | Inference runtimes, desktop apps, on-device deployment and local tuning |
| [LLM Reasoning](https://github.com/Serennity007/awesome-llm-reasoning) | Open reasoning models, RLVR, inference-time compute and benchmarks |
| [AI Scientists](https://github.com/Serennity007/awesome-ai-scientists) | Autonomous research systems, deep research and scientific agents |
| [Synthetic Data](https://github.com/Serennity007/awesome-synthetic-data) | Generation, curation, open datasets and tabular/health simulation |
| [Agent Protocols](https://github.com/Serennity007/awesome-agent-protocols) | MCP, A2A, ACP, AG-UI, AP2 specifications, SDKs and frameworks |
| [Time Series Foundation Models](https://github.com/Serennity007/awesome-time-series-foundation-models) | Pretrained forecasters, probabilistic baselines, libraries and benchmarks |
| [Agent Skills](https://github.com/Serennity007/awesome-agent-skill-packs) | SKILL.md packs for engineering, design, research, security and knowledge work |
| [Agent Harnesses](https://github.com/Serennity007/awesome-agent-harnesses) | Coding-agent runtimes, fleets, remote control, guardrails and DeepSeek Harness ecosystem |
| [Context Engineering](https://github.com/Serennity007/awesome-context-engineering) | Token compression, persistent context, codebase graphs, retrieval and spec-driven workflows |
| [Generative UI](https://github.com/Serennity007/awesome-generative-ui) | Agent frontends, generative UI protocols, design-engineering components and AI design workspaces |
| [AI Creative Production](https://github.com/Serennity007/awesome-ai-creative-production) | Agentic video pipelines, code-driven film craft, generative video/audio models and creative runtimes |

## Contents

- [Core specifications](#core-specifications)
- [Official SDKs and developer tools](#official-sdks-and-developer-tools)
- [Frameworks and adapters](#frameworks-and-adapters)
- [Samples and learning resources](#samples-and-learning-resources)
- [Curation notes](#curation-notes)

## Core specifications

Canonical specifications and official extensions. Read these before choosing an implementation.

| Project | What it gives you | Stars |
| --- | --- | ---: |
| [Model Context Protocol](https://github.com/modelcontextprotocol/modelcontextprotocol) | Specification and documentation for MCP, the standard for connecting AI applications to external tools, resources and prompts. | 10.0k |
| [MCP Apps](https://github.com/modelcontextprotocol/ext-apps) | Official spec and SDK for MCP Apps, a protocol for interactive UIs embedded in AI chat clients and served by MCP servers. | 3.3k |
| [A2A Protocol](https://github.com/a2aproject/A2A) | Agent2Agent open protocol and specification for communication and interoperability between opaque agentic applications. | 27.1k |
| [Agent Client Protocol](https://github.com/agentclientprotocol/agent-client-protocol) | ACP: a protocol for connecting any code editor to any coding agent, analogous to LSP but for agent sessions. | 5.0k |
| [AG-UI](https://github.com/ag-ui-protocol/ag-ui) | Agent-User Interaction Protocol for streaming agent events, state and tool calls into frontend applications. | 24.0k |
| [AP2](https://github.com/google-agentic-commerce/AP2) | Agent Payments Protocol: open specification and samples for secure, interoperable agent-initiated payments. | 3.3k |
| [AgentNetworkProtocol](https://github.com/agent-network-protocol/AgentNetworkProtocol) | ANP: an open protocol for agent discovery, identity and communication on an open agent network. | 1.5k |

## Official SDKs and developer tools

Language SDKs, registries and test tooling maintained by the protocol projects.

| Project | What it gives you | Stars |
| --- | --- | ---: |
| [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk) | Official Python SDK for building MCP servers and clients with sync and async APIs. | 25.3k |
| [MCP TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk) | Official TypeScript SDK for MCP servers and clients, including Streamable HTTP and stdio transports. | 14.0k |
| [MCP Go SDK](https://github.com/modelcontextprotocol/go-sdk) | Official Go SDK for MCP servers and clients, maintained in collaboration with Google. | 5.5k |
| [MCP Java SDK](https://github.com/modelcontextprotocol/java-sdk) | Official Java SDK for MCP servers and clients, maintained with Spring AI. | 3.8k |
| [MCP Kotlin SDK](https://github.com/modelcontextprotocol/kotlin-sdk) | Official Kotlin SDK for MCP servers and clients, maintained with JetBrains. | 1.5k |
| [MCP Rust SDK](https://github.com/modelcontextprotocol/rust-sdk) | Official Rust SDK for building MCP servers and clients. | 4.3k |
| [MCP Inspector](https://github.com/modelcontextprotocol/inspector) | Deterministic testing and debugging tools for MCP servers. | 11.6k |
| [MCP Registry](https://github.com/modelcontextprotocol/registry) | Community-driven registry service for discovering MCP servers with namespace and metadata checks. | 7.6k |
| [A2A Python SDK](https://github.com/a2aproject/a2a-python) | Official Python SDK implementing the Agent2Agent protocol. | 2.3k |
| [A2A JavaScript SDK](https://github.com/a2aproject/a2a-js) | Official JavaScript SDK implementing the Agent2Agent protocol. | 668 |

## Frameworks and adapters

Higher-level libraries that expose protocol features with less boilerplate. Check their supported revision before production use.

| Project | What it gives you | Stars |
| --- | --- | ---: |
| [FastMCP](https://github.com/PrefectHQ/fastmcp) | Pythonic framework for building MCP servers and clients, with tools, resources, prompts, auth and deployment helpers. | 29.1k |
| [FastMCP (TypeScript)](https://github.com/punkpeye/fastmcp) | TypeScript framework for building MCP servers with session, auth and transport helpers. | 3.3k |
| [mcp-use](https://github.com/mcp-use/mcp-use) | Full-stack MCP framework for building MCP Apps and servers and connecting agents to MCP tools. | 11.1k |
| [LangChain MCP Adapters](https://github.com/langchain-ai/langchain-mcp-adapters) | Adapters that turn MCP tools into LangChain and LangGraph tools; archived, retained as a migration reference. | 3.6k |
| [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) | Lightweight multi-agent framework with MCP tool integration, handoffs, guardrails and tracing. | 31.6k |
| [Google ADK](https://github.com/google/adk-python) | Code-first Python toolkit for building, evaluating and deploying agents with multi-agent composition and tool integrations. | 22.8k |

## Samples and learning resources

Runnable examples and curriculum-style guides for learning the protocols hands-on.

| Project | What it gives you | Stars |
| --- | --- | ---: |
| [A2A Samples](https://github.com/a2aproject/a2a-samples) | Sample agents and applications demonstrating Agent2Agent protocol interactions and orchestration patterns. | 1.9k |
| [MCP for Beginners](https://github.com/microsoft/mcp-for-beginners) | Open curriculum introducing MCP fundamentals through cross-language examples in .NET, Java, TypeScript, JavaScript, Rust and Python. | 17.9k |

## Curation notes

- Separate transport from semantics: stdio, Streamable HTTP, SSE, WebSocket or events are plumbing; capability negotiation and schemas are the contract.
- Map the trust boundary. A server exposing tools, files or payments needs scoped credentials, least privilege and explicit user consent.
- Pin the protocol revision and test against the official conformance or inspector tools before shipping.
- Protocols compose: MCP server behind an A2A agent behind an AG-UI front end is normal. Document which hop owns identity and authorization.
- Prefer official SDKs for production and small custom clients for learning what the wire format actually does.

## Contributing

One spec, SDK, tool or framework per PR. State the protocol and revision it implements, the language/runtime, and whether it is official. Speculation about unreleased drafts, dead SDKs and generic agent frameworks with no protocol implementation are out of scope.

Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a PR, then run `python scripts/build.py --check` and `python -m unittest discover -s tests -v`.

## License

MIT — see [LICENSE](LICENSE).
