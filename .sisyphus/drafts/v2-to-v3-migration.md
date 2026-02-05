# V2 to V3 Migration Analysis

## Current Understanding

### V2 Architecture (Skill-based)
- **Format**: SKILL.md files with frontmatter (name, description, version, tags)
- **Prompts**: All-in-one markdown with role, methodology, output formats
- **Configuration**: Embedded YAML blocks within prompts
- **Agents**: 5 total
  1. investment-orchestrator-v2
  2. industry-macro-researcher (×6 sector variants)
  3. industry-selection-analyst
  4. ticker-deep-researcher-template (×dynamic)
  5. report-compiler-v2

### V3 Architecture (Dedicated Agents)
- **Format**: Separate agent.yaml + system.md per agent
- **Configuration**: Centralized openclaw.yaml + per-agent agent.yaml
- **Model flexibility**: Different models per agent (not just one kimi-k2p5)
- **Thinking levels**: Granular control (low/medium/high per agent)
- **MCP servers**: Per-agent assignment instead of shared
- **Prompts**: Clean system.md without config overhead

## Key Migration Changes

### 1. File Structure
**V2:**
```
openclaw-skills/
  agent-name/
    SKILL.md (all-in-one)
```

**V3:**
```
agents/
  agent-name/
    agent.yaml (config)
    system.md (prompt only)
    sectors/ (optional context files)
```

### 2. Configuration Split
**V2:** Everything in SKILL.md frontmatter + embedded YAML
**V3:** Split into:
- `agent.yaml` - agent-specific config
- `openclaw.yaml` - global registry
- `system.md` - pure prompt

### 3. Model Assignment
**V2:** All agents use same model (implied)
**V3:** Per-agent model selection:
- Orchestrator: kimi-coding/k2p5 (fast, low thinking)
- Macro researchers: kimi-coding/k2p5 (medium thinking)
- Selection analyst: kimi-coding/k2p5 (high thinking)
- Deep researchers: kimi-coding/k2p5 (high thinking)
- Compiler: kimi-coding/k2p5 (medium thinking)

### 4. MCP Server Assignment
**V2:** Shared/implicit
**V3:** Explicit per agent:
- Orchestrator: sessions_spawn, cron, memory_search
- Macro: brave-search, fetch, memory
- Selection: sequentialthinking, memory
- Deep: brave-search, fetch, memory, sequentialthinking
- Compiler: filesystem

## Decision Points

1. **Keep Russian language output?** YES (specified in v2)
2. **Preserve all screening criteria?** YES (guardrail in v2)
3. **Maintain Devil's Advocate validation?** YES (mandatory in v2)
4. **Confidence thresholds:** Phase 1: 70%, Phase 2: 80%
5. **Source requirements:** Phase 1: 5 min, Phase 2: 8 min
6. **Output formats:** JSON + verbose MD (both)
7. **Report types:** Executive + Detailed (both HTML + DOCX)
