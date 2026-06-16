---
id: 2026-06-13-what-is-mcp
title: 什么是 MCP（Model Context Protocol）
source_type: markdown
source_url: 
  - https://cloud.tencent.com/developer/article/2665432
  - https://zhuanlan.zhihu.com/p/27327515233
author: 用户学习笔记（整理自腾讯云+知乎）
published_at: unknown
captured_at: 2026-06-13
content_type: note
status: complete
tags:
  - MCP
  - Anthropic
  - LLM
  - AI-Agent
  - 协议
  - Function-Calling
attachments: []
---

# 什么是 MCP（Model Context Protocol）

## Raw Content

MCP（Model Context Protocol，模型上下文协议）是由 Anthropic（Claude 母公司）于 2024 年 11 月推出的一种开放标准协议，旨在统一大型语言模型（LLM）与外部数据源、工具之间的通信方式。可形象理解为"AI 应用程序的 USB-C 接口"。

### 背景痛点
- 复制粘贴文本给模型：效率低、长度受限
- 上传知识库文件：静态、无法实时交互
- 每个数据源单独写集成代码：M×N 问题
- 用 LangChain/LlamaIndex 等框架：抽象层太重、商业化过重、绑定特定生态

### 核心架构（5 个角色）
- MCP Host：发起 AI 对话的应用程序（Claude Desktop、Cursor、Cline）
- MCP Client：协议翻译、连接管理、安全拦截，JSON-RPC 翻译
- MCP Server：暴露能力、执行操作、返回结果
- Local Resources：本机文件、数据库、配置
- Remote APIs：第三方 API、SaaS 平台

### 三个核心组件
1. Tools（工具）—— "能做什么"：可执行的操作，会改变状态。结构 = 名称 + 描述 + 输入参数 Schema + 输出结构 + 权限
2. Resources（资源）—— "能读到什么"：可访问的数据，只读不写。URI 格式 resource://<数据来源>/<路径>
3. Prompts（提示模板）—— "怎么组织任务"：标准化任务模板。结构 = ID + 描述 + 输入格式 + 输出格式 + 模板内容

三者关系：Tools = 动词（执行操作）、Resources = 名词（读取数据）、Prompts = 副词（规定方式）

### 调用过程（7 步）
① Client → Server 建立连接 → ② 握手协商 → ③ Client 询问 Tools/Resources 清单 → ④ LLM 决策调用哪个工具 → ⑤ Client 转为 JSON-RPC 请求 → ⑥ Server 执行操作 → ⑦ 结果返回，上下文更新

### 通信方式
- STDIO：本地开发，进程间通信、零延迟、强隔离（推荐）
- Streamable HTTP：远程服务，HTTP POST + 流式响应（推荐）
- SSE：已弃用

### 概念辨析
AI Agent（系统层/老板）→ MCP（协议层/公司制度）→ Function Calling（执行机制/员工）

### 安全性（纵深防御）
- 接口层：标准化访问接口
- 认证层：验证请求
- 传输层：加密算法
- 密钥管理：API Key 保留在 MCP Server 端，不暴露给 LLM 提供商

### 最小实践（FastMCP）
```python
from fastmcp import FastMCP
from datetime import datetime

mcp = FastMCP("mcp-demo")

@mcp.tool()
def get_current_time() -> str:
    return datetime.now().strftime("%Y-%m-%d %H:%M:%S")

@mcp.resource("resource://server-info")
def get_server_info() -> dict:
    return {"name": "mcp-demo", "version": "1.0.0"}

@mcp.prompt
def welcome_prompt(name: str = "User") -> str:
    return f"Hello {name}, welcome to MCP!"

if __name__ == "__main__":
    mcp.run()
```

### 客户端兼容性
- Claude Desktop：Tools ✅ Resources ✅ Prompts ✅
- Cursor：Tools ✅ Resources ❌ Prompts ❌
- Cline：Tools ✅ Resources ✅ Prompts ✅
- Continue：Tools ✅ Resources ✅ Prompts ✅
- Cody：Tools ❌ Resources ✅ Prompts ❌

### 社区 Server 分类
- 数据/文件系统：Filesystem, PostgreSQL, SQLite, Google Drive
- 开发工具：Git, GitHub, GitLab, Sentry
- Web/浏览器：Brave Search, Fetch, Puppeteer, Playwright
- 生产力/通信：Slack, Google Maps, Memory, Todoist
- AI/专业工具：图像生成, 向量搜索(Qdrant), 知识库检索
- 云平台：Cloudflare, Docker, Kubernetes, Snowflake

### 用户理解
1. MCP 是一套通信标准（JSON-RPC），不是新技术
2. 它解耦了"模型"和"外部能力"
3. 它的价值在于生态——一次开发 Server，所有兼容 MCP 的 AI 应用都能用

关联知识：REST API、GraphQL、USB-C 类比、Docker Plugin 类比

## Capture Notes

- 内容完整性：完整。涵盖概念、架构、组件、流程、通信、安全、实践、生态
- 来源说明：整理自腾讯云开发者社区（2026-05-07）和知乎专栏两篇文章
- 缺失部分：无
