---
id: topic-ai-protocols
title: AI 协议与标准
type: topic
updated_at: 2026-06-13
related:
  - concept-mcp
  - concept-json-rpc
  - concept-function-calling-vs-mcp
sources:
  - 2026-06-13-what-is-mcp
---

# AI 协议与标准

## Thesis

AI 工具和外部系统的交互正在走向标准化。MCP 是当前最具影响力的 AI 通信协议，它类比 USB-C：统一接口 → 即插即用 → 生态繁荣。

## Main Structure

### 1. 核心问题

AI 模型面临数据孤岛。每个新数据源需要为每种 AI 应用编写定制集成（M×N 复杂度）。需要一套开放标准来解耦"模型"和"外部能力"。

### 2. 关键机制

- **协议层**：JSON-RPC 2.0 作为统一消息格式
- **架构层**：Client-Server 分离（Host → Client → Server → Resources）
- **传输层**：STDIO（本地）+ Streamable HTTP（远程）
- **能力暴露**：Tools（操作）+ Resources（数据）+ Prompts（模板）
- **安全层**：API Key 不离开 Server，纵深防御

### 3. 典型案例

- **Claude Desktop**：最完整的 MCP 客户端，支持 Tools + Resources + Prompts
- **Cursor**：支持 Tools 调用，在 IDE 内集成 MCP Server
- **社区生态**：6 大类 Server（文件系统、开发工具、浏览器、生产力、AI 工具、云平台）

### 4. 方法论

- 选择通信方式：本地 → STDIO，远程 → Streamable HTTP
- 开发 MCP Server：Python FastMCP / TypeScript MCP SDK
- 概念辨析：AI Agent（系统）→ MCP（协议）→ Function Calling（机制）

## Tensions

- MCP vs OpenAI Plugin 体系：两者目标相似但生态不同
- STDIO vs Streamable HTTP 的取舍：简单 vs 可扩展
- 社区 MCP Server 质量参差不齐，文档和测试不足

## Related Concepts

- [[concept-mcp]]
- [[concept-json-rpc]]
- [[concept-function-calling-vs-mcp]]

## Sources

- [[2026-06-13-what-is-mcp]]
