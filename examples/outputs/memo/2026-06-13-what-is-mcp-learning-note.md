---
title: MCP 模型上下文协议 — 个人学习笔记
created_at: 2026-06-13
source:
  - 2026-06-13-what-is-mcp
related_topics:
  - AI协议与标准
related_concepts:
  - MCP
  - JSON-RPC
  - Function-Calling-vs-MCP
---

# MCP 模型上下文协议 — 个人学习笔记

## 1. 一句话总结

MCP 是 Anthropic 推出的开放协议，为 AI 模型连接外部工具和数据提供标准化接口——如同 USB-C 统一设备连接。

## 2. 核心观点

### 观点 1：MCP 解决的是 M×N 集成问题

在 MCP 之前，M 个 AI 应用 × N 个数据源需要定制集成。MCP 提供统一协议，实现"一次开发，到处使用"，大幅降低扩展成本。

### 观点 2：协议分层清晰，三层关系不混淆

AI Agent（系统层，决定做什么）→ MCP（协议层，规定怎么交互）→ Function Calling（执行层，实际调用函数）。这三层各司其职，不能互相替代。

### 观点 3：生态是最大价值

MCP 的开放标准属性使社区可以自由开发 Server。目前已覆盖文件系统、数据库、Git、浏览器、Slack、Docker 等 6 大类。一次开发 Server，Claude/Cursor/Cline 等所有兼容客户端均可使用。

## 3. 关键概念

### MCP（Model Context Protocol）

Anthropic 2024 年 11 月推出的开放标准。Client-Server 架构，JSON-RPC 消息格式，STDIO/Streamable HTTP 双传输模式。核心三组件：Tools（操作）、Resources（数据）、Prompts（模板）。

**重要性**：正在成为 AI 工具互操作的事实标准。理解 MCP 是使用和扩展 Claude/Cursor 等 AI 工具的前提。

**应用方式**：通过配置 MCP Server 让 AI IDE 获得文件读写、数据库查询、浏览器控制等能力。

### JSON-RPC

轻量级远程过程调用协议，JSON 编码。MCP 的唯一消息格式。

**重要性**：理解 Client-Server 通信的基础。所有工具调用、资源请求都通过 JSON-RPC 传递。

### Function Calling vs MCP

Function Calling 是执行机制（触发函数），MCP 是通信协议（规定交互方式），Agent 是上层应用（编排决策）。三者不在同一抽象层。

## 4. 结构化理解

```
背景（数据孤岛问题）
  ↓
机制（Client-Server 架构 + JSON-RPC + 三种能力暴露）
  ↓
操作（选通信方式 → 写 Server → 配置 Client → LLM 自动调用）
  ↓
风险（社区 Server 质量、协议更新兼容性、权限控制粒度）
  ↓
应用（IDE 增强、数据分析、自动化工作流、企业内部工具集成）
```

## 5. 可执行清单

- [x] 理解 MCP 的核心概念和架构
- [x] 亲手写一个 FastMCP Server 并接入 Claude Code
- [x] 对比 MCP 与 OpenAI Function Calling 的协议差异
- [x] 浏览 MCP 官方 Server 列表，安装 1-2 个试用的 Server
- [x] 研究 Streamable HTTP 的 session 管理机制

## 6. 可复用提示词

```text
我需要配置一个 MCP Server 来 [具体需求]。请帮我：
1. 选择最合适的通信方式（本地用 STDIO，远程用 Streamable HTTP）
2. 写出最小的 Server 代码（优先使用 FastMCP 或 MCP SDK）
3. 给出 Claude Code / Cursor 的配置 JSON
4. 列出常见坑和注意事项

技术要求：JSON-RPC 2.0 格式，Server 暴露 Tools、Resources 或 Prompts 中的至少一种。
```

## 7. 我的理解与反思问题

### 我已经理解的

- MCP 的架构、Core Components 和工作流程
- 三种通信方式的区别和选型依据
- MCP vs Function Calling vs Agent 的层级关系

### 我还需要继续思考的

- MCP 的权限模型在生产环境中如何落地
- 如何评估社区 MCP Server 的代码质量和安全风险
- MCP 协议未来是否会成为 W3C 或类似组织下的正式标准

### 可以进一步追问 AI 的问题

1. "请对比 MCP 协议和 OpenAI Plugin 体系在技术架构上的关键差异"
2. "MCP Streamable HTTP 的 session 管理具体如何实现？与 WebSocket 相比有何优劣？"
3. "如果我需要为团队构建一个内部的 MCP Server 注册中心，应该如何设计安全模型？"

## 8. 相关知识链接

- [[summary-2026-06-13-what-is-mcp]]
- [[concept-mcp]]
- [[concept-json-rpc]]
- [[concept-function-calling-vs-mcp]]
- [[topic-ai-protocols]]
