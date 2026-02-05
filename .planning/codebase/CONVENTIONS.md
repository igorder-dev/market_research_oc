# Code Conventions

## Project Type

OpenClaw/OpenClaude agent skills project (markdown-based prompt engineering). No compiled source code, package managers, or linting tooling.

## File Naming Conventions

| Type | Convention | Example |
|------|------------|---------|
| Skill files | `SKILL.md` (uppercase) | `openclaw-skills/investment-orchestrator-v2/SKILL.md` |
| Directories | kebab-case | `industry-macro-researcher`, `ticker-deep-researcher-template` |
| Documentation | kebab-case with version suffix | `quick-start-guide-v2.md`, `CHANGELOG-v2.0.md` |
| Archives | kebab-case with version | `speculative-growth-agent-v2.0.tar.gz` |

## Markdown Structure

### YAML Frontmatter (Required for Skills)

```yaml
---
name: skill-name-kebab-case
description: "Brief description in quotes"
version: X.Y.Z  # Semantic versioning
author: Team Name (optional)
tags: [tag1, tag2, tag3]
---
```

Reference: `Market research/speculative-growth-investment-agent-v2.0/openclaw-skills/investment-orchestrator-v2/SKILL.md:1-7`

### Section Headers

- **H1 (#)**: Skill title with emoji prefix (e.g., `# 🎯 Investment Research Orchestrator v2`)
- **H2 (##)**: Major sections (Role, Configuration, Workflow, Error Handling)
- **H3 (###)**: Subsections (individual phases, steps)

### Language

- **Agent instructions**: Russian (Cyrillic)
- **Configuration blocks**: English
- **User-facing documentation**: English

### Embedded Configuration

Use fenced code blocks with language identifiers:

```yaml
system:
  version: 2.0.0
  workflow_type: two-phase
  output_language: Russian
```

Reference: `Market research/speculative-growth-investment-agent-v2.0/openclaw-skills/investment-orchestrator-v2/SKILL.md:17-62`

### ASCII Diagrams

Workflow visualizations use box-drawing characters:

```
┌──────────────────────────────────────────────────────────────────────┐
│                    PHASE 1: MACRO RESEARCH                           │
├──────────────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐               │
│  │ Tech-AI      │  │ Healthcare   │  │ Energy       │               │
│  │ Researcher   │  │ Researcher   │  │ Researcher   │               │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘               │
└──────────────────────────────────────────────────────────────────────┘
```

Reference: `Market research/speculative-growth-investment-agent-v2.0/openclaw-skills/investment-orchestrator-v2/SKILL.md:69-95`

## Versioning

- Semantic versioning: `MAJOR.MINOR.PATCH`
- Version in YAML frontmatter and filename
- Changelog maintained separately (`CHANGELOG-vX.Y.md`)

## Skill Document Structure

Standard sections in order:

1. **Role** - Agent persona and mission (Russian)
2. **Configuration** - System settings (YAML)
3. **Workflow** - ASCII flow diagrams
4. **Methodology** - Step-by-step process
5. **Task Formats** - JSON task specifications
6. **Error Handling** - Error matrix (YAML)
7. **Handoff Protocol** - Inter-agent communication specs
8. **Monitoring/Logging** - Metrics configuration

## Error Handling Conventions

Structured as YAML matrices with:
- `action`: Primary response (retry_once, log_error, abort_with_error)
- `fallback`: Secondary action if primary fails
- `continue_with_remaining`: Boolean for fault tolerance

Reference: `Market research/speculative-growth-investment-agent-v2.0/openclaw-skills/investment-orchestrator-v2/SKILL.md:388-468`

## JSON Task Specifications

Task objects include:
- `task_id`: Pattern `{action}_{sector}_{timestamp}`
- `agent`: Target agent name
- `instructions`: Nested configuration object
- `deadline_seconds`: Timeout value

Reference: `Market research/speculative-growth-investment-agent-v2.0/openclaw-skills/investment-orchestrator-v2/SKILL.md:272-293`

## Tables

Markdown tables for:
- Feature comparisons (v1.0 vs v2.0)
- Agent variant mappings
- Scoring matrices with weights
- Threshold configurations

## No Linting/Formatting Tools

This project has no:
- ESLint/Prettier configuration
- EditorConfig
- Pre-commit hooks
- Package.json

Consistency maintained through document templates and structure patterns.
