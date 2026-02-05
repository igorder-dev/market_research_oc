# Technology Stack

## Project Type

**AI Agent Skills Collection** - Markdown-based prompts and configurations for OpenClaw/OpenClaude AI agent orchestration platform.

This is NOT a traditional code project with runtime dependencies. The codebase consists of structured Markdown files defining AI agent behaviors for speculative growth investment research.

---

## Languages

| Language | Usage | Evidence |
|----------|-------|----------|
| **Markdown** | Primary format for all agent skills/prompts | `*.md` files throughout (`SKILL.md`, `system.md`) |
| **YAML** | Configuration blocks embedded in Markdown | Inline config in `SKILL.md` files (lines 17-63 in `investment-orchestrator-v2/SKILL.md`) |
| **JSON** | Data handoff structures between agents | Embedded in Markdown (`quick-start-guide-v2.md:45-71`) |
| **Python** | Example screening criteria (documentation only) | `ticker-deep-researcher-template/SKILL.md:46-78` |

---

## Runtimes

| Runtime | Purpose | Evidence |
|---------|---------|----------|
| **OpenClaw/OpenClaude** | AI agent orchestration platform | `DEDICATED_AGENTS_SETUP_GUIDE.md:167-425`, `quick-start-guide-v2.md:75-87` |
| **Node.js (npx)** | MCP server execution | `DEDICATED_AGENTS_SETUP_GUIDE.md:179-193` |

---

## Frameworks/Platforms

| Framework | Purpose | Evidence |
|-----------|---------|----------|
| **Model Context Protocol (MCP)** | Inter-agent communication & tool access | `DEDICATED_AGENTS_SETUP_GUIDE.md:90-198` |
| **ClawHub** | Skill distribution/installation | `DEDICATED_AGENTS_SETUP_GUIDE.md:661-680` |
| **mcporter** | MCP server management | `DEDICATED_AGENTS_SETUP_GUIDE.md:146-166` |

---

## File Structure

```
fin AI/
├── .sisyphus/                    # Planning & session management
│   ├── boulder.json
│   ├── drafts/
│   ├── notepads/
│   └── plans/
├── Market research/
│   ├── speculative-growth-investment-agent-v1.0/
│   │   ├── openclaw-skills/      # v1.0 agent skills
│   │   │   ├── investment-orchestrator/SKILL.md
│   │   │   ├── industry-researcher-template/SKILL.md
│   │   │   └── report-compiler/SKILL.md
│   │   ├── quick-start-guide.md
│   │   └── speculative-growth-agent-prompts.md
│   └── speculative-growth-investment-agent-v2.0/
│       ├── openclaw-skills/      # v2.0 agent skills (primary)
│       │   ├── investment-orchestrator-v2/SKILL.md
│       │   ├── industry-macro-researcher/SKILL.md
│       │   ├── industry-selection-analyst/SKILL.md
│       │   ├── ticker-deep-researcher-template/SKILL.md
│       │   └── report-compiler-v2/SKILL.md
│       ├── CHANGELOG-v2.0.md
│       ├── quick-start-guide-v2.md
│       └── speculative-growth-agent-prompts-v2.md
├── DEDICATED_AGENTS_SETUP_GUIDE.md
└── Improvements.md
```

---

## Configuration Format

**SKILL.md Structure:**
```yaml
---
name: agent-name
description: "Agent purpose"
version: X.X.X
author: Team
tags: [tag1, tag2]
---

# Agent Role

## Configuration (YAML block)
## Methodology
## Output Format (JSON schema)
## Error Handling
```

Evidence: `investment-orchestrator-v2/SKILL.md:1-63`

---

## Supported AI Models

| Model | Provider | Recommended Use |
|-------|----------|-----------------|
| **Opus 4.5** | Anthropic | Complex analysis |
| **Sonnet 4.5** | Anthropic | General tasks |
| **GPT 5.2 Codex** | OpenAI | Code-related |
| **Gemini 3 Flash/Pro** | Google | Fast/deep research |
| **Kimi 2.5 (k2p5)** | Moonshot | Default model |
| **GLM 4.7** | GLM | Alternative |

Evidence: `Improvements.md:14-21`, `DEDICATED_AGENTS_SETUP_GUIDE.md:307-321`

---

## Dependencies

No traditional package dependencies (no `package.json`, `requirements.txt`).

**Tool Dependencies (for MCP server execution):**
- `npx` (Node.js package runner)
- `pandoc` (optional, for DOCX generation)
- `libreoffice` (optional, DOCX fallback)

Evidence: `quick-start-guide-v2.md:309-317`
