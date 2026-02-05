# Architecture Overview

## System Type

This is a **documentation-based AI agent configuration project**, not a traditional software codebase. It defines system prompts, agent behaviors, and workflows for an AI-powered speculative investment research platform using the OpenClaw multi-agent orchestration framework.

---

## Architectural Pattern

### Multi-Agent Orchestration

The system follows a **hierarchical multi-agent pattern** where a central orchestrator coordinates specialized worker agents:

```
                    ┌─────────────────────────────┐
                    │   Investment Orchestrator   │
                    │   (Coordinator Agent)       │
                    └────────────┬────────────────┘
                                 │
        ┌────────────────────────┼────────────────────────┐
        │                        │                        │
        ▼                        ▼                        ▼
┌───────────────┐      ┌─────────────────┐      ┌─────────────────┐
│ Phase 1       │      │ Phase 1.5       │      │ Phase 2         │
│ Macro         │ ───▶ │ Selection       │ ───▶ │ Deep            │
│ Researchers   │      │ Analyst         │      │ Researchers     │
└───────────────┘      └─────────────────┘      └────────┬────────┘
                                                         │
                                                         ▼
                                                ┌─────────────────┐
                                                │ Phase 3         │
                                                │ Report          │
                                                │ Compiler        │
                                                └─────────────────┘
```

---

## Data Flow

### Four-Phase Pipeline

| Phase | Name | Parallelism | Input | Output |
|-------|------|-------------|-------|--------|
| **Phase 1** | Macro Research | Parallel (6 agents) | Market request | 6 macro reports (JSON + MD) |
| **Phase 1.5** | Industry Selection | Sequential (1 agent) | 6 macro reports | 3-4 selected industries |
| **Phase 2** | Deep Ticker Research | Parallel (3-4 agents) | Selected industries | 15-20 ticker reports |
| **Phase 3** | Report Compilation | Sequential (1 agent) | All reports | Executive + Detailed reports |

### Handoff Protocol

Data flows between phases using structured JSON with required fields:

- **Phase 1 → 1.5**: `macro_score`, `tailwinds`, `headwinds`, `rotation_phase`, `catalyst_density`
- **Phase 1.5 → 2**: `selected_industries`, `selection_rationale_md`, `scoring_matrix`
- **Phase 2 → 3**: `tickers`, `verbose_md_reports`, `confidence_scores`

---

## Agent Layers

### Layer 1: Orchestration

| Component | File | Purpose |
|-----------|------|---------|
| `investment-orchestrator-v2` | `openclaw-skills/investment-orchestrator-v2/SKILL.md` | Coordinates 4-phase workflow, dispatches agents, handles errors |

### Layer 2: Research Agents

| Component | File | Purpose |
|-----------|------|---------|
| `industry-macro-researcher` | `openclaw-skills/industry-macro-researcher/SKILL.md` | Phase 1: Sector-level macro analysis |
| `industry-selection-analyst` | `openclaw-skills/industry-selection-analyst/SKILL.md` | Phase 1.5: Weighted scoring and selection |
| `ticker-deep-researcher` | `openclaw-skills/ticker-deep-researcher-template/SKILL.md` | Phase 2: Individual ticker analysis |

### Layer 3: Output Generation

| Component | File | Purpose |
|-----------|------|---------|
| `report-compiler-v2` | `openclaw-skills/report-compiler-v2/SKILL.md` | Phase 3: Dual report generation (executive + detailed) |

---

## Key Patterns

### 1. Skill-Based Agent Definition

Each agent is defined in a `SKILL.md` file containing:
- YAML frontmatter (name, version, tags)
- Role definition
- Methodology steps
- Input/output specifications
- Error handling rules

**Example structure** (`SKILL.md`):
```markdown
---
name: agent-name
version: 2.0.0
tags: [investing, research]
---
# Agent Title
## Role
## Methodology
## Output Format (JSON + MD)
## Error Handling
```

### 2. Dual Output Format

All research agents produce **two outputs**:
- **JSON**: Structured data for orchestration and machine processing
- **Verbose MD**: Human-readable report with calculations and citations

### 3. Confidence-Based Iteration

Agents implement iteration loops when confidence thresholds are not met:
- Phase 1: `confidence_threshold: 70`, `max_iterations: 3`
- Phase 2: `confidence_threshold: 80`, `max_iterations: 3`

### 4. Weighted Scoring Matrix

Both Phase 1.5 (industry selection) and Phase 2 (ticker scoring) use weighted multi-factor scoring:

**Phase 1.5 Scoring**:
| Factor | Weight |
|--------|--------|
| Macro Score | 30% |
| Tailwind Strength | 25% |
| Catalyst Proximity | 20% |
| Low Headwind Risk | 15% |
| Rotation Timing | 10% |

---

## External Integrations

### MCP Servers (Model Context Protocol)

The system integrates with financial data sources via MCP:

| Server | Purpose |
|--------|---------|
| `alpha_vantage` | Price data, technicals, sector ETFs |
| `perplexity` | Deep research, AI-powered search |
| `financial_datasets` | SEC filings, industry data |
| `brave-search` | Web search for news and reports |
| `memory` | Knowledge graph for persistent context |

### Model Configuration

Agents use tiered model/thinking configurations:
- **Orchestrator**: Fast model, low thinking (coordination only)
- **Macro Researchers**: Medium thinking
- **Deep Researchers**: High thinking (complex analysis)
- **Compiler**: Medium thinking

---

## Error Handling Strategy

### Phase-Specific Error Handling

| Error Type | Action | Fallback |
|------------|--------|----------|
| Agent timeout | Retry once | Mark incomplete, continue |
| Low confidence | Iterate (+sources) | Exclude if still low after 3 iterations |
| Insufficient sources | Request expansion | Flag for review |
| Critical failure (all agents fail) | Abort | Error message to user |

---

## Version Evolution

### v1.0 → v2.0 Changes

| Aspect | v1.0 | v2.0 |
|--------|------|------|
| Workflow | Single phase | Four phases |
| Industry processing | All 6 always | Only 3-4 selected |
| Sources/ticker | Not specified | Min 8 |
| Report format | JSON only | JSON + Verbose MD |
| Reports | Single combined | Dual (exec + detailed) |

---

## Entry Points

| Entry Point | File | Triggered By |
|-------------|------|--------------|
| Research request | `DEDICATED_AGENTS_SETUP_GUIDE.md` | User command: `/market_research US` |
| Agent spawn | `openclaw-skills/investment-orchestrator-v2/SKILL.md` | Orchestrator `sessions_spawn` |
| Skill activation | Individual `SKILL.md` files | OpenClaw runtime |

---

## Critical Flows

### 1. Full Research Cycle

```
User: "/market_research US"
  ↓
Orchestrator dispatches 6 macro researchers (parallel)
  ↓
6 macro reports collected
  ↓
Selection analyst evaluates → 3-4 industries selected
  ↓
Deep researchers dispatched for selected industries (parallel)
  ↓
15-20 ticker reports collected
  ↓
Report compiler generates:
  - Executive Report (2 pages)
  - Detailed Report (40-60 pages)
```

### 2. Iteration Loop (Low Confidence)

```
Agent produces analysis
  ↓
Confidence < threshold?
  ├─ No → Complete, return results
  └─ Yes → iteration < 3?
           ├─ Yes → Gather more sources, recalculate
           └─ No → Mark as "insufficient data", return with disclaimer
```
