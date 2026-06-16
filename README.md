<p align="center">
  <strong>🌐 Language:</strong>
  <a href="README.md">English</a> ·
  <a href="README.zh.md">中文</a>
</p>

---

# Knowledge Compound Engineering — AI-Powered Knowledge System

> Don't just let AI generate one-shot results. Let AI build you a system that accumulates, corrects itself, produces output, and audits itself — interest-bearing knowledge.

## What This Is

Compound Engineering is an **AI-powered personal knowledge management methodology + Claude Code Skill**.

Inspired by [Andrej Karpathy's LLM Wiki](https://x.com/karpathy/status/1909034003289653500) and the [Digital Nomad's Compound Engineering Practice](https://lcnaoyjp4e3z.feishu.cn/docx/LpbXdRfevoE2c0xfoLWcEY2an7b), it follows a four-step loop:

```
Ingest → Digest → Output → Inspect
```

- **Zero external dependencies** — pure Markdown + Claude Code Skill
- **File-first** — all assets are plain Markdown, never locked into a single app
- **Incremental** — only processes new or changed content
- **Self-auditing** — periodic structural health checks without auto-modifying your content

## Quick Start

### 1. Clone

```bash
git clone https://github.com/junrumeng/knowledge-compound-engineering ~/knowledge-compound-engineering
```

### 2. Initialize your knowledge base

```bash
mkdir ~/my-knowledge-base
cp -r ~/knowledge-compound-engineering/template/* ~/my-knowledge-base/
cp -r ~/knowledge-compound-engineering/.claude ~/my-knowledge-base/
cd ~/my-knowledge-base
```

### 3. Run the minimal loop

In Claude Code:

```
Process this article with knowledge-loop: [url or file path]
```

You'll see files generated under `raw/` `knowledge/` `outputs/` and `inspection/`.

## Directory Structure

```
knowledge-compound-engineering/
  README.md
  README.zh.md
  LICENSE
  CONTRIBUTING.md

  .claude/
    skills/
      knowledge-loop/
        SKILL.md              ← Core Skill

  template/                   ← Empty template — copy to start
    raw/2026/
    knowledge/{summaries,concepts,topics,index.md}
    outputs/{memo,article,infographic,social,pdf,ppt,qa}
    inspection/
    AGENTS.md

  examples/                   ← Full example: MCP learning notes
    raw/2026/06/2026-06-13-what-is-mcp.md
    knowledge/{summaries,concepts,topics,index.md}
    outputs/memo/
    inspection/

  docs/
    methodology.md
    usage-guide.md
    four-step-loop.md
```

## The Four Steps

| Step | Action | Output |
|------|--------|--------|
| **Ingest** | Normalize external content to Markdown | `raw/YYYY/MM/slug.md` |
| **Digest** | Extract concepts, organize topics, update index | `knowledge/{summaries,concepts,topics,index.md}` |
| **Output** | Generate deliverables from the knowledge layer | `outputs/{memo,article,infographic,...}` |
| **Inspect** | Audit structural health | `inspection/` |

## Key Principles

- **File-first** — everything lands as plain Markdown, never locked in proprietary apps
- **Incremental** — process only what's new, never rebuild the entire system
- **Atomic Notes** — each note expresses exactly one knowledge unit
- **Never silently overwrite** — mark conflicts explicitly
- **Inspect is read-only** — reports only, no auto-fix by default

## Dependencies

Zero external service dependencies. Optional companion Skills (install as needed):

| Skill | Purpose | Source |
|-------|---------|--------|
| [youtube-transcript](https://github.com/badlogic/pi-skills) | Extract YouTube video transcripts | badlogic/pi-skills |
| [ljg-card](https://github.com/lijigang/ljg-skills) | Generate knowledge cards, infographics | lijigang/ljg-skills |
| [drawio-diagram](https://github.com/nicepkg/drawio-diagram) | Generate wireframes, flowcharts | nicepkg/drawio-diagram |
| [llm-ingest](https://github.com/example/llm-ingest) | Karpathy-style Wiki ingestion & compilation | Feishu attachment |

> Install skills to `.claude/skills/`. The `knowledge-loop` workflow references them automatically.

## About

- **GitHub**: [junrumeng](https://github.com/junrumeng)
- **Topics**: AI application development, knowledge management, Claude Code Skills

## License

MIT
