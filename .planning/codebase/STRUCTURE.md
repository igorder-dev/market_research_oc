# Codebase Structure

## Project Type

Documentation-based AI agent configuration project for speculative investment research.

---

## Directory Tree

```
fin AI/
├── .planning/                          # Project planning artifacts
│   └── codebase/                       # Architecture documentation
│       ├── ARCHITECTURE.md             # System patterns and data flow
│       └── STRUCTURE.md                # This file
│
├── .sisyphus/                          # Session management (Sisyphus framework)
│   ├── boulder.json                    # Current work state
│   ├── drafts/                         # Plan drafts
│   │   └── map-codebase.md
│   ├── notepads/                       # Learning notepads by plan
│   │   ├── map-codebase/
│   │   │   ├── decisions.md
│   │   │   ├── issues.md
│   │   │   ├── learnings.md
│   │   │   └── problems.md
│   │   └── openclaw-agents-v2/
│   │       └── learnings.md
│   └── plans/                          # Execution plans
│       └── openclaw-agents-v2.md
│
├── Market research/                    # Core research agent packages
│   ├── speculative-growth-investment-agent-v1.0/
│   │   ├── openclaw-skills/            # V1 agent definitions
│   │   │   ├── industry-researcher-template/SKILL.md
│   │   │   ├── investment-orchestrator/SKILL.md
│   │   │   └── report-compiler/SKILL.md
│   │   ├── quick-start-guide.md
│   │   ├── speculative-growth-agent-prompts.md
│   │   └── *.zip                       # Distribution archive
│   │
│   └── speculative-growth-investment-agent-v2.0/
│       ├── openclaw-skills/            # V2 agent definitions
│       │   ├── industry-macro-researcher/SKILL.md
│       │   ├── industry-selection-analyst/SKILL.md
│       │   ├── investment-orchestrator-v2/SKILL.md
│       │   ├── report-compiler-v2/SKILL.md
│       │   └── ticker-deep-researcher-template/SKILL.md
│       ├── CHANGELOG-v2.0.md
│       ├── quick-start-guide-v2.md
│       ├── speculative-growth-agent-prompts-v2.md
│       └── *.tar.gz                    # Distribution archive
│
├── DEDICATED_AGENTS_SETUP_GUIDE.md     # Setup guide for agent migration
└── Improvements.md                     # Known issues and improvement ideas
```

---

## Key Directories

### `.sisyphus/`

Framework for session state and task management.

| Path | Purpose |
|------|---------|
| `boulder.json` | Current work state tracking |
| `drafts/` | Work-in-progress plan documents |
| `notepads/{plan}/` | Learnings, issues, decisions per plan |
| `plans/` | Finalized execution plans |

### `Market research/`

Contains versioned research agent packages. Each version is a complete, self-contained package with:
- Agent skill definitions (`openclaw-skills/`)
- System prompts and methodology documentation
- Quick-start guides
- Distribution archives

### `Market research/speculative-growth-investment-agent-v2.0/openclaw-skills/`

Core agent definitions (5 agents total):

| Agent | File | Line Count | Purpose |
|-------|------|------------|---------|
| **Orchestrator** | `investment-orchestrator-v2/SKILL.md` | 603 | Phase coordination, agent dispatch |
| **Macro Researcher** | `industry-macro-researcher/SKILL.md` | 590 | Phase 1: Sector macro analysis |
| **Selection Analyst** | `industry-selection-analyst/SKILL.md` | 598 | Phase 1.5: Industry selection |
| **Deep Researcher** | `ticker-deep-researcher-template/SKILL.md` | 979 | Phase 2: Individual ticker analysis |
| **Report Compiler** | `report-compiler-v2/SKILL.md` | 853 | Phase 3: Report generation |

---

## Key Files

### Configuration & Documentation

| File | Purpose |
|------|---------|
| `DEDICATED_AGENTS_SETUP_GUIDE.md` | Complete setup guide with architecture diagrams, MCP config, deployment steps |
| `Improvements.md` | Known issues, glitches, and improvement proposals |
| `speculative-growth-agent-prompts-v2.md` | Master documentation with methodology, scoring, report formats |
| `quick-start-guide-v2.md` | Abbreviated setup instructions |
| `CHANGELOG-v2.0.md` | Version history and migration notes |

### Agent Skill Files

Each `SKILL.md` contains:
- YAML frontmatter: `name`, `version`, `description`, `tags`
- Role description
- Input/output specifications
- Methodology (step-by-step)
- Error handling matrix
- MCP tool integration
- Example JSON/MD outputs

---

## File Naming Conventions

| Pattern | Purpose |
|---------|---------|
| `SKILL.md` | Agent behavior definition (OpenClaw standard) |
| `*-v2.md` | Version 2 documentation |
| `*-v2.0/` | Version 2 directory |
| `*.tar.gz`, `*.zip` | Distribution archives |

---

## Version Layout

```
speculative-growth-investment-agent-v{VERSION}/
├── openclaw-skills/
│   ├── {agent-name}/
│   │   └── SKILL.md              # Agent definition
│   └── ...
├── speculative-growth-agent-prompts-v{VERSION}.md
├── quick-start-guide-v{VERSION}.md
├── CHANGELOG-v{VERSION}.md       # V2+ only
└── {archive-file}                # Distribution
```

---

## Important Locations

### Entry Points (for understanding the system)

1. **Start here**: `DEDICATED_AGENTS_SETUP_GUIDE.md` - Complete architecture and setup
2. **Master prompts**: `speculative-growth-agent-prompts-v2.md` - Detailed methodology
3. **Orchestrator logic**: `investment-orchestrator-v2/SKILL.md` - Workflow control

### Agent Definitions (for modifying agent behavior)

1. `industry-macro-researcher/SKILL.md` - Phase 1 sector analysis
2. `industry-selection-analyst/SKILL.md` - Phase 1.5 selection logic
3. `ticker-deep-researcher-template/SKILL.md` - Phase 2 ticker analysis
4. `report-compiler-v2/SKILL.md` - Phase 3 report generation

### Issue Tracking

- `Improvements.md` - Known bugs and enhancement proposals
- `.sisyphus/notepads/*/issues.md` - Session-specific issues

---

## No Source Code

This project contains **no executable source code**. It consists entirely of:
- Markdown documentation
- System prompt engineering
- Agent configuration in SKILL.md format
- Distribution archives

The actual runtime is provided by the **OpenClaw** multi-agent platform which interprets these skill definitions.
