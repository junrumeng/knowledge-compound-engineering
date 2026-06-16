---
id: summary-2026-06-13-what-is-mcp
source_id: 2026-06-13-what-is-mcp
title: MCP 模型上下文协议
created_at: 2026-06-13
type: summary
topics:
  - AI协议与标准
concepts:
  - MCP
  - JSON-RPC
---

# MCP 模型上下文协议

## Core Idea

MCP 是 Anthropic 推出的开放协议，为 AI 模型与外部工具/数据之间建立标准化接口，如同 USB-C 统一设备连接一样统一 AI 与外部世界的交互。

## Key Points

1. MCP 解决的核心问题是 AI 模型的数据孤岛——过去每个数据源需要单独适配每种 AI 应用（M×N 问题），MCP 提供统一协议实现"一次适配，到处使用"。
2. 采用 Client-Server 架构，5 个角色：MCP Host → MCP Client → MCP Server → Local/Remote Resources。
3. MCP Server 对外暴露三种能力：Tools（可执行操作）、Resources（只读数据）、Prompts（任务模板）。
4. 通信统一使用 JSON-RPC，传输层支持 STDIO（本地）和 Streamable HTTP（远程，替代已弃用的 SSE）。
5. AI Agent、MCP、Function Calling 是三层关系：系统层→协议层→执行机制。

## Evidence

- Anthropic 于 2024 年 11 月官方发布 MCP 协议规范
- Claude Desktop、Cursor、Cline 等主流 AI 工具已支持 MCP
- 社区已有 6 大类 MCP Server：数据、开发工具、浏览器、生产力、AI 工具、云平台
- MCP 的安全设计：API Key 保留在 Server 端，不暴露给 LLM 提供商

## Open Questions

- MCP 与 OpenAI 的 Plugin/Function Calling 协议在技术细节上有哪些差异？
- Streamable HTTP 的 session 管理机制具体如何工作？
- MCP 权限模型中的用户审批流程（人类在回路中）如何实现？

## Related

- [[topic-ai-protocols]]
- [[concept-mcp]]
- [[concept-json-rpc]]
- [[concept-function-calling-vs-mcp]]

## Source

- [[2026-06-13-what-is-mcp]]
