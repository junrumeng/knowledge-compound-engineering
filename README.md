# Compound Engineering — 会复利的知识系统

> 别只让 AI 生成一次性结果。让 AI 帮你搭一个能持续积累、能修正、能输出、能自检的复利系统。

## English Introduction

**Compound Engineering** is an AI-powered personal knowledge management methodology and Claude Code Skill. Instead of asking AI to generate one-shot results, it builds a system that accumulates, self-corrects, outputs, and self-audits through a four-step loop:

```
Ingest → Digest → Output → Inspect
```

Every interaction strengthens the system. Today's work becomes tomorrow's foundation.

- **Zero external dependencies** — pure Markdown + Claude Code Skill
- **File-first** — all assets are plain Markdown, never locked into a single app
- **Incremental** — only processes new or changed content, never rebuilds the entire system
- **Self-auditing** — periodic structural health checks without auto-modifying your content

## 这是什么

Compound Engineering 是一套 **AI 驱动的个人知识管理方法论 + Claude Code Skill**。

核心理念来自 [Andrej Karpathy 的 LLM Wiki](https://x.com/karpathy/status/1909034003289653500) 和[数字游牧人的复合工程实践](https://lcnaoyjp4e3z.feishu.cn/docx/LpbXdRfevoE2c0xfoLWcEY2an7b)。它的工作流是四步闭环：

```
摄取 → 消化 → 输出 → 巡检
```

## 快速开始

### 1. 克隆本项目

```bash
git clone https://github.com/junrumeng/knowledge-compound-engineering ~/knowledge-compound-engineering
```

### 2. 初始化你的知识库

```bash
mkdir ~/my-knowledge-base
cp -r ~/knowledge-compound-engineering/template/* ~/my-knowledge-base/
cp -r ~/knowledge-compound-engineering/.claude ~/my-knowledge-base/
cd ~/my-knowledge-base
```

### 3. 跑通最小闭环

在 Claude Code 中：

```
请用 knowledge-loop 整理这篇文章：[你的文章链接或文件]
```

完成后你会看到 `raw/` `knowledge/` `outputs/` `inspection/` 四个目录下各生成对应文件。

## 目录结构

```
knowledge-compound-engineering/
  README.md
  LICENSE
  CONTRIBUTING.md

  .claude/
    skills/
      knowledge-loop/
        SKILL.md              ← 核心 Skill

  template/                   ← 空模板，复制到你的工作目录
    raw/2026/
    knowledge/{summaries,concepts,topics,index.md}
    outputs/{memo,article,infographic,social,pdf,ppt,qa}
    inspection/
    AGENTS.md

  examples/                   ← 完整示例：MCP 学习笔记
    raw/2026/06/2026-06-13-what-is-mcp.md
    knowledge/{summaries,concepts,topics,index.md}
    outputs/memo/
    inspection/

  docs/
    方法论.md
    使用教程.md
    四步闭环详解.md
```

## 四步闭环

| 步骤 | 做什么 | 产出 |
|------|--------|------|
| **摄取** | 把外部内容转为标准化 Markdown | `raw/YYYY/MM/slug.md` |
| **消化** | 抽取概念、组织主题、更新索引 | `knowledge/{summaries,concepts,topics,index.md}` |
| **输出** | 基于知识层生成交付物 | `outputs/{memo,article,infographic,...}` |
| **巡检** | 审计结构问题 | `inspection/` |

## 关键原则

- **文件优先**：所有产物落 Markdown，不锁在单个应用里
- **增量更新**：只处理新增，不全量重建
- **Atomic Notes**：每条笔记只表达一个独立知识单元
- **不静默覆盖**：发现冲突时标记，不偷偷改
- **巡检只报告**：默认不自动修复

## 依赖

本系统零外部服务依赖。可选配套 Skills（按需安装）：

| Skill | 用途 | 来源 |
|-------|------|------|
| [youtube-transcript](https://github.com/badlogic/pi-skills) | 摄取 YouTube 视频字幕 | badlogic/pi-skills |
| [ljg-card](https://github.com/lijigang/ljg-skills) | 生成知识卡片、长图、信息图 | lijigang/ljg-skills |
| [drawio-diagram](https://github.com/nicepkg/drawio-diagram) | 生成线框图、流程图、架构图 | nicepkg/drawio-diagram |
| [llm-ingest](https://github.com/example/llm-ingest) | Karpathy 风格 Wiki 摄取编译 | 飞书文档附件 |

> 以上 skill 需自行下载到 `.claude/skills/` 目录。`knowledge-loop` 工作流会自动引用它们。

## 许可证

MIT
