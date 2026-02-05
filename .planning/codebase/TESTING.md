# Testing Practices

## Overview

This is an OpenClaw agent skills project (markdown-based prompt engineering). No traditional automated testing frameworks exist. Quality assurance is achieved through structured validation, confidence thresholds, and iterative refinement.

## Testing Tooling

| Tool | Status |
|------|--------|
| Jest | Not present |
| Vitest | Not present |
| Mocha | Not present |
| Cypress | Not present |
| Playwright | Not present |

**Reason**: Project contains no compiled source code (TypeScript, JavaScript, Python). All artifacts are markdown skill definitions and documentation.

## Quality Assurance Mechanisms

### 1. Confidence Thresholds

Agents must meet minimum confidence scores before results are accepted:

| Phase | Threshold | Action on Failure |
|-------|-----------|-------------------|
| Phase 1 (Macro) | 70% | Iterate up to 3 times |
| Phase 2 (Ticker) | 80% | Iterate up to 3 times |
| User-specified | 85%+ | Configurable |

Reference: `Market research/speculative-growth-investment-agent-v2.0/openclaw-skills/investment-orchestrator-v2/SKILL.md:29-44`

### 2. Source Count Requirements

Minimum data sources enforced per analysis type:

| Analysis Type | Minimum Sources |
|---------------|-----------------|
| Macro report | 5 sources |
| Ticker report | 8 sources |

Reference: `Market research/speculative-growth-investment-agent-v2.0/openclaw-skills/industry-macro-researcher/SKILL.md:28-30`

### 3. Iteration Loops

When quality thresholds are not met:

```yaml
iteration_trigger: confidence < threshold
max_iterations: 3
final_action: exclude_if_still_low
```

Reference: `Market research/speculative-growth-investment-agent-v2.0/openclaw-skills/investment-orchestrator-v2/SKILL.md:42-44`

### 4. Schema Validation

Handoff protocols enforce JSON structure between phases:

```yaml
handoff:
  phase_1_to_1_5:
    format: JSON
    required_fields:
      - task_id
      - agent_name
      - sector
      - macro_score
      - confidence_score
      
  validation:
    checksum: true
    schema_validation: true
    required_sections_check: true
```

Reference: `Market research/speculative-growth-investment-agent-v2.0/openclaw-skills/investment-orchestrator-v2/SKILL.md:474-517`

## Error Handling as Testing

Error matrices function as runtime validation:

### Phase 1 Errors
- `agent_timeout`: Retry once (180s), fallback to marking incomplete
- `insufficient_sources`: Request expansion (max 2 attempts)

### Phase 2 Errors
- `low_confidence_tickers`: Iterate research (max 3 attempts)
- `insufficient_sources`: Flag for review, include note in report

### Critical Failures (Abort Conditions)
- All Phase 1 agents failed
- Zero industries selected
- All Phase 2 agents failed

Reference: `Market research/speculative-growth-investment-agent-v2.0/openclaw-skills/investment-orchestrator-v2/SKILL.md:392-468`

## Manual Testing

### CLI Command Testing

User commands validated through runtime execution:

```
Проведи исследование рынка US
Исследуй только Technology и Healthcare
Установи минимальный confidence 85% для тикеров
Покажи статус исследования
```

Reference: `Market research/speculative-growth-investment-agent-v2.0/openclaw-skills/investment-orchestrator-v2/SKILL.md:571-588`

### Troubleshooting Validation

Quick start guide documents common failure modes:

| Issue | Validation Method |
|-------|-------------------|
| API Key not found | Check MCP config, verify env vars |
| Agent timeout | Increase timeout, check connection |
| Low confidence | Check data source availability |
| DOCX conversion | Install pandoc, use alternative converter |

Reference: `Market research/speculative-growth-investment-agent-v2.0/quick-start-guide-v2.md:283-317`

## Metrics and Monitoring

Execution metrics tracked for quality monitoring:

```yaml
metrics:
  track:
    - total_execution_time
    - average_confidence_phase_1
    - average_confidence_phase_2
    - sources_per_macro_report
    - sources_per_ticker_report
    - iteration_count_per_ticker
    - error_rate_by_phase
```

Reference: `Market research/speculative-growth-investment-agent-v2.0/openclaw-skills/investment-orchestrator-v2/SKILL.md:551-566`

## Recommendations

### For Future Testing

If automated testing is added:

1. **Schema validators** for JSON task structures
2. **Markdown linters** (markdownlint) for SKILL.md consistency
3. **YAML validators** for embedded configuration blocks
4. **Link checkers** for cross-references between skills

### Integration Testing

Agent workflows could be tested via:
- Mock MCP servers returning controlled responses
- Snapshot testing of generated reports
- End-to-end workflow timing benchmarks
