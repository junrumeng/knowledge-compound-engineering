---
id: concept-json-rpc
title: JSON-RPC
type: concept
created_at: 2026-06-13
updated_at: 2026-06-13
aliases:
  - JSON-RPC 2.0
related:
  - concept-mcp
sources:
  - 2026-06-13-what-is-mcp
---

# JSON-RPC

## Definition

JSON-RPC 是一种轻量级远程过程调用（RPC）协议，使用 JSON 格式编码消息。MCP 协议统一采用 JSON-RPC 2.0 作为消息传输格式，包含请求（request）、响应（response）和通知（notification）三种消息类型。

## Why It Matters

JSON-RPC 是 MCP 协议的基础通信格式。理解 JSON-RPC 是理解 MCP Client-Server 之间如何传递工具调用、资源请求和提示模板的前提。

## Where It Appears

- MCP 协议的核心消息层
- MCP Client 将 LLM 的工具调用转为 JSON-RPC 请求发送给 Server
- MCP Server 通过 JSON-RPC 响应返回执行结果

## Notes

JSON-RPC 简单、语言无关、易于实现，适合 AI 与工具之间的轻量通信。MCP 选择它而非更重的方案（如 gRPC）来降低实现门槛。
