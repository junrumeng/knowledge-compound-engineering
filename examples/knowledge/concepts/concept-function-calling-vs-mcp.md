---
id: concept-function-calling-vs-mcp
title: Function Calling 与 MCP 的关系
type: concept
created_at: 2026-06-13
updated_at: 2026-06-13
aliases:
  - MCP vs Function Calling
related:
  - concept-mcp
sources:
  - 2026-06-13-what-is-mcp
---

# Function Calling 与 MCP 的关系

## Definition

Function Calling 是 AI 模型调用外部函数的执行机制（触发具体函数调用），MCP 是标准协议（定义大模型与外部工具交互的通信规范），AI Agent 是上层应用系统（自主决策、多步执行）。三者是不同抽象层级的概念。

## Why It Matters

这三者常被混淆。理清层级关系有助于正确选型：Function Calling 解决"怎么调"，MCP 解决"调什么、怎么传"，Agent 解决"为什么调、调哪个、调完怎么办"。

## Where It Appears

- Claude 的 Tool Use 基于 Function Calling + MCP 协议
- Cursor 通过 MCP Server 发现工具，通过 Function Calling 执行调用
- OpenAI 的 Function Calling 是独立机制，不与 MCP 绑定

## Notes

记忆口诀：Agent 是"老板"（决定做什么），MCP 是"公司制度"（规定怎么做），Function Calling 是"员工"（实际干活）。
