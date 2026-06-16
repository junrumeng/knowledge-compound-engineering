---
id: concept-mcp
title: MCP（Model Context Protocol）
type: concept
created_at: 2026-06-13
updated_at: 2026-06-13
aliases:
  - 模型上下文协议
  - MCP 协议
related:
  - concept-json-rpc
  - concept-function-calling-vs-mcp
sources:
  - 2026-06-13-what-is-mcp
---

# MCP（Model Context Protocol）

## Definition

Model Context Protocol（模型上下文协议），由 Anthropic 于 2024 年 11 月推出，是一种开放标准协议，定义了大模型（LLM）与外部工具、数据源之间的标准化通信方式。采用 Client-Server 架构，使用 JSON-RPC 2.0 格式传输消息，支持 STDIO（本地）和 Streamable HTTP（远程）两种传输方式。

## Why It Matters

MCP 解决了 AI 应用集成外部能力的 M×N 适配问题：在没有 MCP 之前，每个 AI 应用需要为每个数据源编写专用集成代码。MCP 提供了一个统一接口，开发者只需开发一次 MCP Server，所有兼容的 AI 应用（Claude、Cursor 等）都能直接使用。它正在成为 AI 工具生态的 USB-C——连接标准的事实标准。

## Where It Appears

- Claude Desktop、Cursor、Cline、Continue 等 AI IDE/客户端
- 社区 MCP Server 生态：文件系统、数据库、Git、浏览器自动化、Slack 等
- 腾讯云、知乎等技术社区的大量教程和讨论

## Notes

MCP 的类比：USB-C 统一设备连接，MCP 统一 AI 与外部世界的交互。安全性设计是亮点：API 密钥保留在 MCP Server 端，不暴露给 LLM 提供商。
