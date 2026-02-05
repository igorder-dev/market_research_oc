# OpenClaw Investment Agents: V2 to V3 Migration Plan

## TL;DR

> **Quick Summary**: Migrate the OpenClaw Speculative Growth Investment Agent from v2.0 (Skill-based) to v3.0 (Dedicated Agents) architecture with separate agent.yaml configs, centralized openclaw.yaml registry, granular model/thinking control, and clean system prompts.
> 
> **Deliverables**:
> - 5 agent folders with agent.yaml + system.md each
> - Centralized openclaw.yaml configuration
> - MCP servers configuration file
> - Environment setup (.env template)
> - Migration guide documentation
> - Complete v3.0 package (ZIP)
> 
> **Estimated Effort**: Large
> **Parallel Execution**: YES - 3 waves
> **Critical Path**: Setup → Agent Configs (parallel) → System Prompts (parallel) → Integration → Testing

---

## Context

### Original Request
Migrate the existing v2.0 OpenClaw investment research system from Skill-based architecture to Dedicated Agents architecture (v3.0) following the specifications in DEDICATED_AGENTS_SETUP_GUIDE.md.

### Key Architecture Changes

| Aspect | V2 (Skill-based) | V3 (Dedicated Agents) |
|--------|------------------|----------------------|
| **File Structure** | Single SKILL.md per agent | agent.yaml + system.md per agent |
| **Configuration** | Embedded in prompts | Centralized openclaw.yaml + per-agent yaml |
| **Model Assignment** | One model for all | Per-agent model selection |
| **Thinking Control** | Main agent only | Granular per-agent (low/med/high) |
| **MCP Servers** | Shared/implicit | Explicit per-agent assignment |
| **Prompt Overhead** | 10KB+ (config included) | Clean system prompts only |
| **Cost Control** | Limited | Tiered by phase (low→med→high) |
| **Testing** | Complex | Isolated per agent |
| **Retry** | Full prompt resent | Clean restart |

### Research Findings
- V2 has excellent verbose MD report format (preserve)
- Devil's Advocate validation is critical (preserve)
- Confidence scoring methodology works well (preserve)
- Russian language output required (preserve)
- Two-phase workflow proven effective (preserve)
- All screening criteria must carry forward

---

## Work Objectives

### Core Objective
Migrate the complete OpenClaw v2.0 investment research system to v3.0 Dedicated Agents architecture while preserving all functionality, quality gates, and output formats.

### Concrete Deliverables
```
Market research/speculative-growth-investment-agent-v3.0/
├── agents/
│   ├── investment-orchestrator/
│   │   ├── agent.yaml
│   │   └── system.md
│   ├── industry-macro-researcher/
│   │   ├── agent.yaml
│   │   ├── system.md
│   │   └── sectors/
│   │       ├── tech-ai.md
│   │       ├── healthcare.md
│   │       ├── energy.md
│   │       ├── fintech.md
│   │       ├── consumer.md
│   │       └── industrial.md
│   ├── industry-selection-analyst/
│   │   ├── agent.yaml
│   │   └── system.md
│   ├── ticker-deep-researcher/
│   │   ├── agent.yaml
│   │   └── system.md
│   └── report-compiler/
│       ├── agent.yaml
│       └── system.md
├── config/
│   ├── openclaw.yaml
│   ├── mcp-servers.yaml
│   └── .env.template
├── MIGRATION-GUIDE-v3.md
├── quick-start-guide-v3.md
└── speculative-growth-agent-v3.0.zip
```

### Definition of Done
- [x] All 5 agents converted to v3 structure (agent.yaml + system.md)
- [x] Centralized openclaw.yaml with all agent registrations
- [x] MCP servers configuration complete
- [x] Environment template created
- [x] Migration guide documents v2→v3 changes
- [x] Quick-start guide updated for v3
- [x] All v2 functionality preserved
- [x] All quality gates preserved (Devil's Advocate, confidence thresholds, source requirements)
- [x] Russian language output maintained
- [x] ZIP package created with full v3 system

### Must Have
- Clean separation: config (agent.yaml) vs prompts (system.md)
- Per-agent model and thinking level specification
- Explicit MCP server assignments per agent
- All v2 screening criteria preserved
- Devil's Advocate validation preserved
- Confidence gating with iteration loops preserved
- Verbose MD + JSON dual output preserved
- Dual report types (executive + detailed) preserved
- Russian language output
- Chart data points JSON format
- 6 sector-specific context files for macro researcher

### Must NOT Have (Guardrails)
- NO removing Devil's Advocate validation
- NO changing core screening criteria
- NO removing confidence thresholds
- NO removing source requirements (5 macro / 8 ticker)
- NO removing iteration loops
- NO changing to English-only output
- NO merging agent.yaml back into system.md
- NO removing verbose MD report formats
- NO removing dual report generation

---

## Verification Strategy

> **UNIVERSAL RULE: ZERO HUMAN INTERVENTION**

### Test Decision
- **Infrastructure exists**: N/A (configuration/documentation files, not code)
- **Automated tests**: File structure validation, YAML syntax checks
- **Framework**: Bash scripting

### Agent-Executed QA Scenarios (MANDATORY)

**For each agent.yaml:**
```
Scenario: Agent YAML structure validation
  Tool: Bash (yq/grep)
  Steps:
    1. test -f agents/[agent-name]/agent.yaml
    2. yq eval '.name' [file] → returns agent name
    3. yq eval '.model.provider' [file] → returns "kimi-coding"
    4. yq eval '.thinking' [file] → returns low|medium|high
    5. yq eval '.mcpServers | length' [file] → > 0
  Expected: All fields present and valid
```

**For openclaw.yaml:**
```
Scenario: Central config validation
  Tool: Bash (yq)
  Steps:
    1. test -f config/openclaw.yaml
    2. yq eval '.agents | length' → equals 5 (or more with variants)
    3. yq eval '.providers.kimi-coding.apiKey' → contains ${KIMI_API_KEY}
    4. yq eval '.defaults.model' → returns "kimi-coding/k2p5"
  Expected: All agents registered, providers configured
```

**For system.md files:**
```
Scenario: System prompt migration validation
  Tool: Bash (grep)
  Steps:
    1. test -f agents/[agent-name]/system.md
    2. grep -c "## Роль" → >= 1 (Russian role section exists)
    3. grep -c "yaml\|YAML\|```yaml" → == 0 (no config blocks embedded)
    4. grep -c "Devil.*Advocate" agents/ticker-deep-researcher/system.md → >= 1
  Expected: Clean prompts, no config, Russian language, key sections preserved
```

**For complete v3 package:**
```
Scenario: Full system integration validation
  Tool: Bash
  Steps:
    1. ls agents/ | wc -l → >= 5 (all agent directories)
    2. find agents/ -name "agent.yaml" | wc -l → >= 5
    3. find agents/ -name "system.md" | wc -l → >= 5
    4. test -f config/openclaw.yaml
    5. test -f config/mcp-servers.yaml
    6. test -f config/.env.template
  Expected: Complete v3 structure present
```

---

## Execution Strategy

### Parallel Execution Waves

```
Wave 1 (Foundation - Sequential):
├── Task 1: Create v3.0 folder structure
└── Task 2: Create centralized openclaw.yaml

Wave 2 (Agent Configs - Parallel):
├── Task 3: Create investment-orchestrator agent.yaml
├── Task 4: Create industry-macro-researcher agent.yaml
├── Task 5: Create industry-selection-analyst agent.yaml
├── Task 6: Create ticker-deep-researcher agent.yaml
└── Task 7: Create report-compiler agent.yaml

Wave 3 (System Prompts - Parallel):
├── Task 8: Migrate orchestrator system.md
├── Task 9: Migrate macro-researcher system.md + sector files
├── Task 10: Migrate selection-analyst system.md
├── Task 11: Migrate deep-researcher system.md
└── Task 12: Migrate compiler system.md

Wave 4 (Supporting Configs - Parallel):
├── Task 13: Create MCP servers config
├── Task 14: Create .env template
└── Task 15: Create sector context files

Wave 5 (Documentation - Parallel):
├── Task 16: Create MIGRATION-GUIDE-v3.md
└── Task 17: Create quick-start-guide-v3.md

Wave 6 (Final):
└── Task 18: Create v3.0 ZIP package

Critical Path: Task 1 → Task 2 → Tasks 3-7 → Tasks 8-12 → Tasks 13-15 → Tasks 16-17 → Task 18
Parallel Speedup: ~60% faster than sequential
```

### Dependency Matrix

| Task | Depends On | Blocks | Can Parallelize With |
|------|------------|--------|---------------------|
| 1 | None | All | None |
| 2 | 1 | 3-7 | None |
| 3-7 | 2 | 8-12 | Each other |
| 8-12 | 3-7 | 16-17 | Each other |
| 13-15 | 1 | 16-17 | Each other |
| 16-17 | 8-15 | 18 | Each other |
| 18 | All | None | None |

---

## TODOs

### Wave 1: Foundation

- [x] 1. Create v3.0 folder structure

  **What to do**:
  - Create `Market research/speculative-growth-investment-agent-v3.0/` root
  - Create `agents/` subdirectory
  - Create 5 agent subdirectories with proper names
  - Create `config/` subdirectory
  - Create `sectors/` within industry-macro-researcher

  **Must NOT do**:
  - Don't modify v2.0 files
  - Don't create SKILL.md files (v2 format)

  **Recommended Agent Profile**:
  - **Category**: `quick`
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: NO
  - **Blocks**: All other tasks
  - **Blocked By**: None

  **References**:
  - V3 spec: `DEDICATED_AGENTS_SETUP_GUIDE.md` lines 203-234 (folder structure)
  - V2 structure: `Market research/speculative-growth-investment-agent-v2.0/`

  **Acceptance Criteria**:
  - [ ] Directory exists: `Market research/speculative-growth-investment-agent-v3.0/`
  - [ ] `agents/` directory exists
  - [ ] 5 agent subdirectories exist
  - [ ] `config/` directory exists
  - [ ] `agents/industry-macro-researcher/sectors/` directory exists

  **Agent-Executed QA**:
  ```
  Scenario: V3 folder structure validation
    Tool: Bash (ls/test)
    Steps:
      1. test -d "Market research/speculative-growth-investment-agent-v3.0"
      2. test -d "Market research/speculative-growth-investment-agent-v3.0/agents"
      3. test -d "Market research/speculative-growth-investment-agent-v3.0/config"
      4. ls "Market research/speculative-growth-investment-agent-v3.0/agents" | wc -l → >= 5
      5. test -d "Market research/speculative-growth-investment-agent-v3.0/agents/industry-macro-researcher/sectors"
    Expected: All directories created
  ```

  **Commit**: YES
  - Message: `feat(openclaw-v3): initialize v3.0 folder structure for Dedicated Agents`
  - Files: `Market research/speculative-growth-investment-agent-v3.0/`

---

- [x] 2. Create centralized openclaw.yaml

  **What to do**:
  - Create `config/openclaw.yaml` with gateway, providers, agents registry
  - Configure kimi-coding provider with API key placeholder
  - Register all 5 base agents (6 macro variants handled by orchestrator)
  - Set defaults (model, thinking, timeout)
  - Configure logging paths

  **Must NOT do**:
  - Don't hardcode API keys (use ${VARIABLE} placeholders)
  - Don't skip any agent registration

  **Recommended Agent Profile**:
  - **Category**: `writing`
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: NO
  - **Blocks**: Tasks 3-7 (agent configs reference this)
  - **Blocked By**: Task 1

  **References**:
  - V3 openclaw.yaml template: `DEDICATED_AGENTS_SETUP_GUIDE.md` lines 296-425
  - V2 agent list: All 5 SKILL.md files

  **Content Structure**:
  ```yaml
  gateway:
    host: 0.0.0.0
    port: 8080
    token: ${OPENCLAW_TOKEN}

  providers:
    kimi-coding:
      baseUrl: https://api.moonshot.cn
      apiKey: ${KIMI_API_KEY}
      models:
        k2p5:
          id: kimi-k2.5
          contextWindow: 262144

  agents:
    investment-orchestrator:
      model: kimi-coding/k2p5
      thinking: low
      systemPrompt: file://agents/investment-orchestrator/system.md
      allowedTools: [sessions_spawn, cron, memory_search, message]
      mcpServers: []
      
    # (+ 4 more agents)

  defaults:
    model: kimi-coding/k2p5
    thinking: medium
    timeout: 300

  logging:
    level: info
    transcripts: true
    transcriptsPath: ~/.openclaw/transcripts
  ```

  **Acceptance Criteria**:
  - [ ] File exists: `config/openclaw.yaml`
  - [ ] Gateway section present
  - [ ] kimi-coding provider configured
  - [ ] All 5 agents registered
  - [ ] Defaults section present
  - [ ] Logging configured
  - [ ] All API keys use ${PLACEHOLDER} format

  **Agent-Executed QA**:
  ```
  Scenario: openclaw.yaml validation
    Tool: Bash (yq)
    Steps:
      1. test -f "config/openclaw.yaml"
      2. yq eval '.gateway.port' → 8080
      3. yq eval '.providers.kimi-coding.apiKey' → contains "${KIMI_API_KEY}"
      4. yq eval '.agents | length' → >= 5
      5. yq eval '.defaults.model' → "kimi-coding/k2p5"
    Expected: Valid YAML, all sections present
  ```

  **Commit**: YES
  - Message: `feat(openclaw-v3): add centralized openclaw.yaml with 5 agents registered`
  - Files: `config/openclaw.yaml`

---

### Wave 2: Agent Configurations (Parallel)

- [x] 3. Create investment-orchestrator agent.yaml

  **What to do**:
  - Create `agents/investment-orchestrator/agent.yaml`
  - Model: kimi-coding/k2p5, temperature 0.3, maxTokens 8000
  - Thinking: **low** (coordination only, not deep reasoning)
  - MCP servers: None (orchestrator doesn't need external data)
  - Tools: sessions_spawn, cron, memory_search, message
  - Permissions: fileSystem false, webAccess false, codeExecution false
  - Timeout: 300s

  **Must NOT do**:
  - Don't give orchestrator high thinking (wastes tokens on coordination)
  - Don't assign data MCP servers (delegates to researchers)

  **Recommended Agent Profile**:
  - **Category**: `writing`
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES (with Tasks 4-7)
  - **Parallel Group**: Wave 2
  - **Blocks**: Task 8
  - **Blocked By**: Task 2

  **References**:
  - V3 agent.yaml template: `DEDICATED_AGENTS_SETUP_GUIDE.md` lines 238-289
  - V2 orchestrator: `investment-orchestrator-v2/SKILL.md` (role, workflow)

  **Content Structure**:
  ```yaml
  name: investment-orchestrator
  description: |
    Two-phase orchestrator for speculative growth research.
    Phase 1: 6 macro researchers → Phase 1.5: Selection → Phase 2: Deep research

  model:
    provider: kimi-coding
    model: k2p5
    temperature: 0.3
    maxTokens: 8000

  thinking: low

  mcpServers: []

  tools:
    - sessions_spawn
    - cron
    - memory_search
    - message

  permissions:
    fileSystem: true
    webAccess: false
    codeExecution: false
    shellAccess: false

  timeouts:
    default: 300
    longRunning: 600

  logging:
    level: info
    transcript: true
  ```

  **Acceptance Criteria**:
  - [ ] File exists: `agents/investment-orchestrator/agent.yaml`
  - [ ] Model: kimi-coding/k2p5
  - [ ] Thinking: low
  - [ ] Tools include sessions_spawn
  - [ ] mcpServers is empty array
  - [ ] Description mentions two-phase workflow

  **Agent-Executed QA**:
  ```
  Scenario: Orchestrator agent.yaml validation
    Tool: Bash (yq)
    Steps:
      1. test -f "agents/investment-orchestrator/agent.yaml"
      2. yq eval '.thinking' → "low"
      3. yq eval '.mcpServers | length' → 0
      4. yq eval '.tools | contains(["sessions_spawn"])' → true
    Expected: Valid config with correct settings
  ```

  **Commit**: YES
  - Message: `feat(openclaw-v3): add investment-orchestrator agent.yaml`
  - Files: `agents/investment-orchestrator/agent.yaml`

---

- [x] 4. Create industry-macro-researcher agent.yaml

  **What to do**:
  - Create `agents/industry-macro-researcher/agent.yaml`
  - Model: kimi-coding/k2p5, temperature 0.3, maxTokens 8000
  - Thinking: **medium** (sector analysis requires moderate reasoning)
  - MCP servers: brave-search, fetch, memory
  - Tools: web_search, web_fetch, read, write
  - Context files: sectors/*.md (6 sector variants)
  - Permissions: fileSystem true, webAccess true
  - Timeout: 300s

  **Must NOT do**:
  - Don't set thinking to high (macro doesn't need deep logical chains)
  - Don't skip MCP servers (needs web research)

  **Recommended Agent Profile**:
  - **Category**: `writing`
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES (with Tasks 3, 5-7)
  - **Parallel Group**: Wave 2
  - **Blocks**: Task 9
  - **Blocked By**: Task 2

  **References**:
  - V3 agent.yaml template: `DEDICATED_AGENTS_SETUP_GUIDE.md` lines 238-289
  - V2 macro researcher: `industry-macro-researcher/SKILL.md`

  **Content Structure**:
  ```yaml
  name: industry-macro-researcher
  description: |
    Phase 1 macro analysis for industry sectors.
    Minimum 5 sources, verbose MD reports with chart data.

  model:
    provider: kimi-coding
    model: k2p5
    temperature: 0.3
    maxTokens: 8000

  thinking: medium

  mcpServers:
    - brave-search
    - fetch
    - memory

  tools:
    - web_search
    - web_fetch
    - read
    - write

  contextFiles:
    - agents/industry-macro-researcher/sectors/tech-ai.md
    - agents/industry-macro-researcher/sectors/healthcare.md
    - agents/industry-macro-researcher/sectors/energy.md
    - agents/industry-macro-researcher/sectors/fintech.md
    - agents/industry-macro-researcher/sectors/consumer.md
    - agents/industry-macro-researcher/sectors/industrial.md

  permissions:
    fileSystem: true
    webAccess: true
    codeExecution: false
    shellAccess: false

  timeouts:
    default: 300
    longRunning: 600

  logging:
    level: info
    transcript: true
  ```

  **Acceptance Criteria**:
  - [ ] File exists: `agents/industry-macro-researcher/agent.yaml`
  - [ ] Thinking: medium
  - [ ] mcpServers includes brave-search, fetch, memory
  - [ ] contextFiles lists all 6 sector variants
  - [ ] webAccess: true

  **Agent-Executed QA**:
  ```
  Scenario: Macro researcher agent.yaml validation
    Tool: Bash (yq)
    Steps:
      1. test -f "agents/industry-macro-researcher/agent.yaml"
      2. yq eval '.thinking' → "medium"
      3. yq eval '.mcpServers | length' → 3
      4. yq eval '.contextFiles | length' → 6
      5. yq eval '.permissions.webAccess' → true
    Expected: Valid config with web research capabilities
  ```

  **Commit**: YES
  - Message: `feat(openclaw-v3): add industry-macro-researcher agent.yaml with 6 sector contexts`
  - Files: `agents/industry-macro-researcher/agent.yaml`

---

- [x] 5. Create industry-selection-analyst agent.yaml

  **What to do**:
  - Create `agents/industry-selection-analyst/agent.yaml`
  - Model: kimi-coding/k2p5, temperature 0.3, maxTokens 8000
  - Thinking: **high** (complex scoring and selection logic)
  - MCP servers: sequentialthinking, memory
  - Tools: read, write, memory_search
  - Permissions: fileSystem true, webAccess false (analyzes existing reports)
  - Timeout: 180s (faster than research phases)

  **Must NOT do**:
  - Don't set thinking to low/medium (needs deep reasoning for selection)
  - Don't add web search MCPs (analyzes Phase 1 outputs, doesn't fetch new data)

  **Recommended Agent Profile**:
  - **Category**: `writing`
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES (with Tasks 3-4, 6-7)
  - **Parallel Group**: Wave 2
  - **Blocks**: Task 10
  - **Blocked By**: Task 2

  **References**:
  - V3 agent.yaml template: `DEDICATED_AGENTS_SETUP_GUIDE.md` lines 238-289
  - V2 selection analyst: `industry-selection-analyst/SKILL.md`

  **Content Structure**:
  ```yaml
  name: industry-selection-analyst
  description: |
    Phase 1.5: Selects top 3-4 industries from Phase 1 macro reports.
    Uses weighted scoring matrix and sequential thinking.

  model:
    provider: kimi-coding
    model: k2p5
    temperature: 0.3
    maxTokens: 8000

  thinking: high

  mcpServers:
    - sequentialthinking
    - memory

  tools:
    - read
    - write
    - memory_search

  permissions:
    fileSystem: true
    webAccess: false
    codeExecution: false
    shellAccess: false

  timeouts:
    default: 180
    longRunning: 300

  logging:
    level: info
    transcript: true
  ```

  **Acceptance Criteria**:
  - [ ] File exists: `agents/industry-selection-analyst/agent.yaml`
  - [ ] Thinking: high
  - [ ] mcpServers includes sequentialthinking
  - [ ] webAccess: false (doesn't need web)
  - [ ] Timeout: 180s

  **Agent-Executed QA**:
  ```
  Scenario: Selection analyst agent.yaml validation
    Tool: Bash (yq)
    Steps:
      1. test -f "agents/industry-selection-analyst/agent.yaml"
      2. yq eval '.thinking' → "high"
      3. yq eval '.mcpServers | contains(["sequentialthinking"])' → true
      4. yq eval '.permissions.webAccess' → false
      5. yq eval '.timeouts.default' → 180
    Expected: High thinking, sequential thinking MCP, no web access
  ```

  **Commit**: YES
  - Message: `feat(openclaw-v3): add industry-selection-analyst agent.yaml with high thinking`
  - Files: `agents/industry-selection-analyst/agent.yaml`

---

- [x] 6. Create ticker-deep-researcher agent.yaml

  **What to do**:
  - Create `agents/ticker-deep-researcher/agent.yaml`
  - Model: kimi-coding/k2p5, temperature 0.3, maxTokens 8000
  - Thinking: **high** (deep analysis, calculations, Devil's Advocate)
  - MCP servers: brave-search, fetch, memory, sequentialthinking
  - Tools: web_search, web_fetch, read, write, exec (for calculations)
  - Permissions: fileSystem true, webAccess true, codeExecution true (calculator)
  - Timeout: 600s (deep research takes time)

  **Must NOT do**:
  - Don't set thinking to low/medium (needs maximum reasoning)
  - Don't skip exec tool (needed for financial calculations)
  - Don't reduce timeout below 600s (deep research is slow)

  **Recommended Agent Profile**:
  - **Category**: `writing`
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES (with Tasks 3-5, 7)
  - **Parallel Group**: Wave 2
  - **Blocks**: Task 11
  - **Blocked By**: Task 2

  **References**:
  - V3 agent.yaml template: `DEDICATED_AGENTS_SETUP_GUIDE.md` lines 238-289
  - V2 deep researcher: `ticker-deep-researcher-template/SKILL.md`

  **Content Structure**:
  ```yaml
  name: ticker-deep-researcher
  description: |
    Phase 2 deep ticker analysis with verbose MD reports.
    Minimum 8 sources, Devil's Advocate validation, confidence iteration.

  model:
    provider: kimi-coding
    model: k2p5
    temperature: 0.3
    maxTokens: 8000

  thinking: high

  mcpServers:
    - brave-search
    - fetch
    - memory
    - sequentialthinking

  tools:
    - web_search
    - web_fetch
    - read
    - write
    - exec

  permissions:
    fileSystem: true
    webAccess: true
    codeExecution: true
    shellAccess: false

  timeouts:
    default: 600
    longRunning: 1200

  logging:
    level: info
    transcript: true
  ```

  **Acceptance Criteria**:
  - [ ] File exists: `agents/ticker-deep-researcher/agent.yaml`
  - [ ] Thinking: high
  - [ ] mcpServers includes all 4 (brave-search, fetch, memory, sequentialthinking)
  - [ ] Tools include exec
  - [ ] codeExecution: true
  - [ ] Timeout: 600s

  **Agent-Executed QA**:
  ```
  Scenario: Deep researcher agent.yaml validation
    Tool: Bash (yq)
    Steps:
      1. test -f "agents/ticker-deep-researcher/agent.yaml"
      2. yq eval '.thinking' → "high"
      3. yq eval '.mcpServers | length' → 4
      4. yq eval '.tools | contains(["exec"])' → true
      5. yq eval '.permissions.codeExecution' → true
      6. yq eval '.timeouts.default' → 600
    Expected: High thinking, all MCP servers, exec enabled
  ```

  **Commit**: YES
  - Message: `feat(openclaw-v3): add ticker-deep-researcher agent.yaml with high thinking and exec`
  - Files: `agents/ticker-deep-researcher/agent.yaml`

---

- [x] 7. Create report-compiler agent.yaml

  **What to do**:
  - Create `agents/report-compiler/agent.yaml`
  - Model: kimi-coding/k2p5, temperature 0.3, maxTokens 8000
  - Thinking: **medium** (formatting/compilation, not deep analysis)
  - MCP servers: filesystem
  - Tools: read, write, exec (for pandoc/docx conversion)
  - Permissions: fileSystem true, webAccess false, codeExecution true (pandoc)
  - Timeout: 300s

  **Must NOT do**:
  - Don't set thinking to high (doesn't need deep reasoning)
  - Don't skip exec tool (needed for pandoc HTML→DOCX conversion)

  **Recommended Agent Profile**:
  - **Category**: `writing`
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES (with Tasks 3-6)
  - **Parallel Group**: Wave 2
  - **Blocks**: Task 12
  - **Blocked By**: Task 2

  **References**:
  - V3 agent.yaml template: `DEDICATED_AGENTS_SETUP_GUIDE.md` lines 238-289
  - V2 report compiler: `report-compiler-v2/SKILL.md`

  **Content Structure**:
  ```yaml
  name: report-compiler
  description: |
    Phase 3: Dual report generation (Executive + Detailed) in HTML and DOCX.
    Includes all agent reports verbatim for transparency.

  model:
    provider: kimi-coding
    model: k2p5
    temperature: 0.3
    maxTokens: 8000

  thinking: medium

  mcpServers:
    - filesystem

  tools:
    - read
    - write
    - exec

  permissions:
    fileSystem: true
    webAccess: false
    codeExecution: true
    shellAccess: false

  timeouts:
    default: 300
    longRunning: 600

  logging:
    level: info
    transcript: true
  ```

  **Acceptance Criteria**:
  - [ ] File exists: `agents/report-compiler/agent.yaml`
  - [ ] Thinking: medium
  - [ ] mcpServers includes filesystem
  - [ ] Tools include exec
  - [ ] codeExecution: true
  - [ ] webAccess: false

  **Agent-Executed QA**:
  ```
  Scenario: Report compiler agent.yaml validation
    Tool: Bash (yq)
    Steps:
      1. test -f "agents/report-compiler/agent.yaml"
      2. yq eval '.thinking' → "medium"
      3. yq eval '.mcpServers | contains(["filesystem"])' → true
      4. yq eval '.tools | contains(["exec"])' → true
      5. yq eval '.permissions.codeExecution' → true
      6. yq eval '.permissions.webAccess' → false
    Expected: Medium thinking, filesystem MCP, exec enabled
  ```

  **Commit**: YES
  - Message: `feat(openclaw-v3): add report-compiler agent.yaml with medium thinking`
  - Files: `agents/report-compiler/agent.yaml`

---

### Wave 3: System Prompts (Parallel)

- [x] 8. Migrate orchestrator system.md

  **What to do**:
  - Extract pure prompt content from v2 `investment-orchestrator-v2/SKILL.md`
  - Create `agents/investment-orchestrator/system.md`
  - Remove ALL YAML configuration blocks (now in agent.yaml)
  - Remove frontmatter (---name/description/etc---)
  - Keep Russian language content
  - Preserve workflow phases description
  - Preserve agent spawn protocol
  - Keep error handling and timeout management sections

  **Must NOT do**:
  - Don't include configuration YAML blocks
  - Don't include frontmatter metadata
  - Don't change Russian to English

  **Recommended Agent Profile**:
  - **Category**: `writing`
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES (with Tasks 9-12)
  - **Parallel Group**: Wave 3
  - **Blocks**: Task 16
  - **Blocked By**: Task 3

  **References**:
  - V2 orchestrator: `investment-orchestrator-v2/SKILL.md` lines 9-602
  - V3 system prompt example: `DEDICATED_AGENTS_SETUP_GUIDE.md` lines 450-486

  **Content Structure**:
  ```markdown
  # system.md — Investment Orchestrator v3

  ## Роль
  Ты — главный координатор исследовательской команды для выявления 
  недооцененных акций с взрывным потенциалом роста (20-50%+) на горизонте 3-6 месяцев.

  ## Архитектура workflow
  Ты управляешь четырёхфазным процессом:
  1. **Phase 1**: Параллельный запуск 6 макро-исследователей
  2. **Phase 1.5**: Селекция топ-3-4 отраслей
  3. **Phase 2**: Глубокий анализ тикеров только в выбранных отраслях
  4. **Phase 3**: Компиляция отчетов

  ## Доступные агенты (spawn)
  [List of agents for sessions_spawn]

  ## Protocol
  [Spawn protocol, handoff, error handling]

  ## Output format
  [Expected outputs from orchestrator]
  ```

  **Acceptance Criteria**:
  - [ ] File exists: `agents/investment-orchestrator/system.md`
  - [ ] NO YAML blocks present
  - [ ] NO frontmatter (---...---)
  - [ ] Russian language (## Роль)
  - [ ] Describes 4 phases
  - [ ] File length >= 200 lines

  **Agent-Executed QA**:
  ```
  Scenario: Orchestrator system.md migration validation
    Tool: Bash (grep)
    Steps:
      1. test -f "agents/investment-orchestrator/system.md"
      2. grep -c "^---$" → 0 (no frontmatter)
      3. grep -c "yaml\|```yaml" → 0 (no config blocks)
      4. grep -c "## Роль" → 1 (Russian role section)
      5. grep -c "Phase 1\|Phase 2\|Phase 3" → >= 3
      6. wc -l → >= 200
    Expected: Clean prompt, Russian, no config
  ```

  **Commit**: YES
  - Message: `feat(openclaw-v3): migrate orchestrator system.md (clean prompt, no config)`
  - Files: `agents/investment-orchestrator/system.md`

---

- [x] 9. Migrate macro-researcher system.md + sector files

  **What to do**:
  - Extract pure prompt from v2 `industry-macro-researcher/SKILL.md`
  - Create `agents/industry-macro-researcher/system.md`
  - Remove YAML blocks and frontmatter
  - Keep Russian language
  - Preserve all methodology steps (1-7)
  - Preserve verbose MD report template
  - Preserve minimum 5 sources requirement
  - Preserve confidence iteration loop
  - Create 6 sector context files in `sectors/`:
    - tech-ai.md
    - healthcare.md
    - energy.md
    - fintech.md
    - consumer.md
    - industrial.md
  - Each sector file: brief context (key companies, trends, ETF ticker)

  **Must NOT do**:
  - Don't remove verbose MD template
  - Don't remove source requirements
  - Don't skip sector context files

  **Recommended Agent Profile**:
  - **Category**: `writing`
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES (with Tasks 8, 10-12)
  - **Parallel Group**: Wave 3
  - **Blocks**: Task 16
  - **Blocked By**: Task 4

  **References**:
  - V2 macro researcher: `industry-macro-researcher/SKILL.md` lines 9-589
  - V3 system prompt example: `DEDICATED_AGENTS_SETUP_GUIDE.md` lines 488-561

  **Content Structure (system.md)**:
  ```markdown
  # system.md — Industry Macro Researcher

  ## Роль
  Ты — старший макро-аналитик, специализирующийся на отраслевом анализе.

  ## Sector Variants
  [Table of 6 sectors - loaded from contextFiles]

  ## Требования к исследованию
  - Minimum sources: 5
  - Confidence threshold: 70%
  - Iteration on low confidence: YES

  ## Методология
  ### Step 1: Sector Performance Analysis
  ### Step 2-7: [All methodology steps]

  ## Output Format
  ### JSON Output
  ### MD Report Output (VERBOSE)

  ## MD Report Template
  [Full verbose template with source table, chart data]
  ```

  **Content Structure (sector files)**:
  ```markdown
  # Technology & AI Sector Context

  ## Primary ETF
  - XLK (Technology Select Sector SPDR)

  ## Key Companies
  - AAPL, MSFT, NVDA, META, GOOGL, AVGO, AMD, CRM

  ## Recent Trends
  - AI revolution, cloud growth, cybersecurity demand

  ## Typical Catalysts
  - Earnings seasons, product launches, AI advancements
  ```

  **Acceptance Criteria**:
  - [ ] File exists: `agents/industry-macro-researcher/system.md`
  - [ ] NO YAML/frontmatter
  - [ ] Russian language
  - [ ] Contains verbose MD template
  - [ ] Minimum 5 sources stated
  - [ ] All 6 sector files created in `sectors/`
  - [ ] Each sector file >= 20 lines

  **Agent-Executed QA**:
  ```
  Scenario: Macro researcher migration validation
    Tool: Bash (grep/ls)
    Steps:
      1. test -f "agents/industry-macro-researcher/system.md"
      2. grep -c "yaml" → 0
      3. grep -c "минимум.*5\|minimum.*5" → >= 1
      4. grep -c "MD Report\|verbose" → >= 2
      5. ls "agents/industry-macro-researcher/sectors" | wc -l → 6
      6. wc -l "agents/industry-macro-researcher/sectors/tech-ai.md" → >= 20
    Expected: Clean prompt, 6 sector files
  ```

  **Commit**: YES
  - Message: `feat(openclaw-v3): migrate macro-researcher system.md + 6 sector context files`
  - Files: `agents/industry-macro-researcher/system.md`, `agents/industry-macro-researcher/sectors/*.md`

---

- [x] 10. Migrate selection-analyst system.md

  **What to do**:
  - Extract pure prompt from v2 `industry-selection-analyst/SKILL.md`
  - Create `agents/industry-selection-analyst/system.md`
  - Remove YAML/frontmatter
  - Keep Russian language
  - Preserve scoring matrix (5 factors with weights)
  - Preserve selection rules (3-4 industries, min score 70)
  - Preserve diversification rule (max 2 per super-sector)

  **Must NOT do**:
  - Don't remove scoring matrix
  - Don't remove selection constraints

  **Recommended Agent Profile**:
  - **Category**: `writing`
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES (with Tasks 8-9, 11-12)
  - **Parallel Group**: Wave 3
  - **Blocks**: Task 16
  - **Blocked By**: Task 5

  **References**:
  - V2 selection analyst: `industry-selection-analyst/SKILL.md` lines 9-598
  - V3 system prompt requirements: Clean, no config

  **Content Structure**:
  ```markdown
  # system.md — Industry Selection Analyst

  ## Роль
  Ты — старший аналитик, выбирающий топ-отрасли для глубокого исследования.

  ## Input
  Получаешь 6 макро-отчетов из Phase 1

  ## Selection Criteria
  ### Scoring Matrix
  | Factor | Weight |
  | Macro Score | 30% |
  | Tailwind Strength | 25% |
  | Catalyst Proximity | 20% |
  | Low Headwind Risk | 15% |
  | Rotation Timing | 10% |

  ## Selection Rules
  - Select TOP 3-4 industries
  - Minimum score: 70
  - Diversification: max 2 from same super-sector

  ## Output Format
  [JSON + rationale MD]
  ```

  **Acceptance Criteria**:
  - [ ] File exists: `agents/industry-selection-analyst/system.md`
  - [ ] NO YAML/frontmatter
  - [ ] Russian language
  - [ ] Scoring matrix present (5 factors)
  - [ ] Selection rules: 3-4 industries
  - [ ] File length >= 150 lines

  **Agent-Executed QA**:
  ```
  Scenario: Selection analyst migration validation
    Tool: Bash (grep)
    Steps:
      1. test -f "agents/industry-selection-analyst/system.md"
      2. grep -c "yaml" → 0
      3. grep -c "3-4\|топ-3\|топ-4" → >= 1
      4. grep -c "Scoring Matrix\|scoring matrix" → >= 1
      5. wc -l → >= 150
    Expected: Clean prompt with scoring matrix
  ```

  **Commit**: YES
  - Message: `feat(openclaw-v3): migrate selection-analyst system.md (clean prompt)`
  - Files: `agents/industry-selection-analyst/system.md`

---

- [x] 11. Migrate deep-researcher system.md

  **What to do**:
  - Extract pure prompt from v2 `ticker-deep-researcher-template/SKILL.md`
  - Create `agents/ticker-deep-researcher/system.md`
  - Remove YAML/frontmatter
  - Keep Russian language
  - Preserve ALL screening criteria (growth, valuation, profitability, health, liquidity, ownership)
  - Preserve Devil's Advocate section (MANDATORY)
  - Preserve verbose MD report template with:
    - Data sources table (min 8)
    - All calculation formulas shown
    - Confidence score breakdown
    - Chart data JSON
  - Preserve minimum 8 sources requirement
  - Preserve confidence iteration loop (max 3 iterations)
  - Preserve confidence ceiling (max 95%)

  **Must NOT do**:
  - Don't remove ANY screening criteria
  - Don't remove Devil's Advocate validation
  - Don't remove formulas/calculations
  - Don't remove verbose MD template

  **Recommended Agent Profile**:
  - **Category**: `writing`
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES (with Tasks 8-10, 12)
  - **Parallel Group**: Wave 3
  - **Blocks**: Task 16
  - **Blocked By**: Task 6

  **References**:
  - V2 deep researcher: `ticker-deep-researcher-template/SKILL.md` lines 9-979
  - V3 system prompt example: `DEDICATED_AGENTS_SETUP_GUIDE.md` lines 563-655

  **Content Structure**:
  ```markdown
  # system.md — Ticker Deep Researcher

  ## Роль
  Ты — старший инвестиционный аналитик, специализирующийся на глубоком анализе тикеров.

  ## Требования к глубокому исследованию
  - Minimum sources: 8
  - Confidence threshold: 80%
  - Max iterations: 3
  - Confidence ceiling: 95%

  ## Методология

  ### ШАГ 1: Количественный скрининг
  [ALL screening criteria with formulas]

  ### ШАГ 2-7: [All methodology steps]

  ### Devil's Advocate Analysis (MANDATORY)
  [Bear case, assumptions, market efficiency check]

  ## Output Format
  ### JSON Output
  ### MD Report Output (VERBOSE)

  ## MD Report Template
  [Complete template with:
   - Data sources table (8+)
   - All calculations with formulas
   - Devil's Advocate section
   - Confidence breakdown
   - Chart data JSON]
  ```

  **Acceptance Criteria**:
  - [ ] File exists: `agents/ticker-deep-researcher/system.md`
  - [ ] NO YAML/frontmatter
  - [ ] Russian language
  - [ ] ALL screening criteria preserved
  - [ ] Devil's Advocate section present (detailed)
  - [ ] Verbose MD template with formulas
  - [ ] Minimum 8 sources stated
  - [ ] Confidence ceiling 95% mentioned
  - [ ] File length >= 500 lines

  **Agent-Executed QA**:
  ```
  Scenario: Deep researcher migration validation
    Tool: Bash (grep)
    Steps:
      1. test -f "agents/ticker-deep-researcher/system.md"
      2. grep -c "yaml" → 0
      3. grep -c "Devil.*Advocate" → >= 3
      4. grep -c "минимум.*8\|minimum.*8" → >= 1
      5. grep -c "PEG Ratio\|ROE\|ROIC" → >= 3 (formulas present)
      6. grep -c "95%" → >= 1 (confidence ceiling)
      7. wc -l → >= 500
    Expected: All criteria, Devil's Advocate, verbose template
  ```

  **Commit**: YES
  - Message: `feat(openclaw-v3): migrate deep-researcher system.md (all criteria + Devil's Advocate)`
  - Files: `agents/ticker-deep-researcher/system.md`

---

- [x] 12. Migrate compiler system.md

  **What to do**:
  - Extract pure prompt from v2 `report-compiler-v2/SKILL.md`
  - Create `agents/report-compiler/system.md`
  - Remove YAML/frontmatter
  - Keep Russian language
  - Preserve dual report requirement (Executive + Detailed)
  - Preserve VERBATIM inclusion of agent reports (transparency)
  - Preserve HTML + DOCX output formats
  - Preserve HTML templates (styling from v2)
  - Preserve pandoc conversion instructions

  **Must NOT do**:
  - Don't remove dual report structure
  - Don't remove VERBATIM requirement
  - Don't remove HTML styling
  - Don't remove DOCX conversion methods

  **Recommended Agent Profile**:
  - **Category**: `writing`
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES (with Tasks 8-11)
  - **Parallel Group**: Wave 3
  - **Blocks**: Task 16
  - **Blocked By**: Task 7

  **References**:
  - V2 report compiler: `report-compiler-v2/SKILL.md` lines 9-853
  - HTML templates: v2 report-compiler lines 114-530

  **Content Structure**:
  ```markdown
  # system.md — Report Compiler v3

  ## Роль
  Ты — специалист по генерации отчетов.

  ## Dual Output Requirement
  | Report | Pages | Format | Purpose |
  | Executive | 2 | HTML+DOCX | Quick recommendations |
  | Detailed | 40-60 | HTML+DOCX | Full research trail |

  ## Executive Report Structure
  [2-page format]

  ## Detailed Report Structure
  [VERBATIM inclusion of all agent reports]

  ## HTML Templates
  [Executive template with styling]
  [Detailed template with styling]

  ## Word Conversion
  [Pandoc/LibreOffice methods]
  ```

  **Acceptance Criteria**:
  - [ ] File exists: `agents/report-compiler/system.md`
  - [ ] NO YAML/frontmatter
  - [ ] Russian language
  - [ ] Dual report structure documented
  - [ ] VERBATIM requirement stated
  - [ ] HTML templates included
  - [ ] DOCX conversion methods documented
  - [ ] File length >= 400 lines

  **Agent-Executed QA**:
  ```
  Scenario: Report compiler migration validation
    Tool: Bash (grep)
    Steps:
      1. test -f "agents/report-compiler/system.md"
      2. grep -c "yaml" → 0
      3. grep -c "Executive\|Detailed" → >= 4
      4. grep -c "VERBATIM\|verbatim" → >= 1
      5. grep -c "DOCX\|docx\|pandoc" → >= 2
      6. wc -l → >= 400
    Expected: Dual reports, verbatim, DOCX conversion
  ```

  **Commit**: YES
  - Message: `feat(openclaw-v3): migrate report-compiler system.md (dual reports + DOCX)`
  - Files: `agents/report-compiler/system.md`

---

### Wave 4: Supporting Configs (Parallel)

- [x] 13. Create MCP servers config

  **What to do**:
  - Create `config/mcp-servers.yaml`
  - Configure all MCP servers used by agents:
    - brave-search (HTTP API)
    - fetch (stdio)
    - memory (stdio)
    - filesystem (stdio)
    - sequentialthinking (stdio)
  - Include API key placeholders
  - Include installation instructions comments

  **Must NOT do**:
  - Don't hardcode API keys
  - Don't skip any MCP server used by agents

  **Recommended Agent Profile**:
  - **Category**: `writing`
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES (with Tasks 14-15)
  - **Parallel Group**: Wave 4
  - **Blocks**: Tasks 16-17
  - **Blocked By**: Task 1

  **References**:
  - V3 MCP config: `DEDICATED_AGENTS_SETUP_GUIDE.md` lines 169-198
  - Agent.yaml files (tasks 3-7) for MCP server requirements

  **Content Structure**:
  ```yaml
  # MCP Servers Configuration for OpenClaw v3.0
  # Install: npm install -g mcporter

  mcpServers:
    brave-search:
      type: http
      url: https://api.search.brave.com/mcp
      headers:
        X-Subscription-Token: ${BRAVE_API_KEY}
      
    fetch:
      type: stdio
      command: npx
      args: ["-y", "@modelcontextprotocol/server-fetch"]
      
    memory:
      type: stdio
      command: npx
      args: ["-y", "@modelcontextprotocol/server-memory"]
      
    filesystem:
      type: stdio
      command: npx
      args: ["-y", "@modelcontextprotocol/server-filesystem", "/opt/openclaw/workspace"]
      
    sequentialthinking:
      type: stdio
      command: npx
      args: ["-y", "@modelcontextprotocol/server-sequentialthinking"]
  ```

  **Acceptance Criteria**:
  - [ ] File exists: `config/mcp-servers.yaml`
  - [ ] All 5 MCP servers configured
  - [ ] API keys use ${PLACEHOLDER} format
  - [ ] Installation instructions in comments

  **Agent-Executed QA**:
  ```
  Scenario: MCP servers config validation
    Tool: Bash (yq)
    Steps:
      1. test -f "config/mcp-servers.yaml"
      2. yq eval '.mcpServers | length' → 5
      3. yq eval '.mcpServers.brave-search.headers."X-Subscription-Token"' → contains "${BRAVE_API_KEY}"
      4. yq eval '.mcpServers.fetch.type' → "stdio"
    Expected: All 5 servers configured correctly
  ```

  **Commit**: YES
  - Message: `feat(openclaw-v3): add MCP servers configuration`
  - Files: `config/mcp-servers.yaml`

---

- [x] 14. Create .env template

  **What to do**:
  - Create `config/.env.template`
  - List all required API keys with descriptions:
    - OPENCLAW_TOKEN
    - KIMI_API_KEY
    - BRAVE_API_KEY
    - ALPHAVANTAGE_API_KEY (if used)
    - PERPLEXITY_API_KEY (if used)
    - FINANCIAL_DATASETS_API_KEY (if used)
  - Include MCP_MEMORY_PATH
  - Include comments with links to get API keys

  **Must NOT do**:
  - Don't include actual API keys (template only)

  **Recommended Agent Profile**:
  - **Category**: `quick`
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES (with Tasks 13, 15)
  - **Parallel Group**: Wave 4
  - **Blocks**: Tasks 16-17
  - **Blocked By**: Task 1

  **References**:
  - V3 env template: `DEDICATED_AGENTS_SETUP_GUIDE.md` lines 429-443
  - V2 quick-start API keys: `quick-start-guide-v2.md` lines 16-19

  **Content Structure**:
  ```bash
  # OpenClaw v3.0 Environment Variables

  # OpenClaw Gateway
  OPENCLAW_TOKEN=your_secure_token_here

  # API Keys
  # Get from: https://platform.moonshot.cn
  KIMI_API_KEY=sk-your-kimi-key-here

  # Get from: https://brave.com/search/api/
  BRAVE_API_KEY=BS-your-brave-key-here

  # Optional: Get from https://www.alphavantage.co/support/#api-key
  ALPHAVANTAGE_API_KEY=your-alphavantage-key

  # Optional: Get from https://www.perplexity.ai/settings/api
  PERPLEXITY_API_KEY=pplx-your-key

  # Optional: Get from https://financialdatasets.ai
  FINANCIAL_DATASETS_API_KEY=your-key

  # MCP Configuration
  MCP_MEMORY_PATH=~/.openclaw/mcp-memory.json
  ```

  **Acceptance Criteria**:
  - [ ] File exists: `config/.env.template`
  - [ ] All required keys listed
  - [ ] Comments with API key source links
  - [ ] No actual keys (template only)

  **Agent-Executed QA**:
  ```
  Scenario: .env template validation
    Tool: Bash (grep)
    Steps:
      1. test -f "config/.env.template"
      2. grep -c "OPENCLAW_TOKEN" → 1
      3. grep -c "KIMI_API_KEY" → 1
      4. grep -c "BRAVE_API_KEY" → 1
      5. grep -c "https://" → >= 3 (API key source links)
    Expected: All keys listed with sources
  ```

  **Commit**: YES
  - Message: `feat(openclaw-v3): add .env.template with API key placeholders`
  - Files: `config/.env.template`

---

- [x] 15. Create sector context files

  **What to do**:
  - Create 6 sector context files in `agents/industry-macro-researcher/sectors/`:
    1. tech-ai.md
    2. healthcare.md
    3. energy.md
    4. fintech.md
    5. consumer.md
    6. industrial.md
  - Each file contains:
    - Primary ETF ticker
    - Key companies (8-10 major players)
    - Recent trends (2-3 bullet points)
    - Typical catalysts (earnings, events, product launches)
  - Keep files concise (20-40 lines each)

  **Must NOT do**:
  - Don't create verbose files (context, not full analysis)
  - Don't skip any of the 6 sectors

  **Recommended Agent Profile**:
  - **Category**: `writing`
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES (with Tasks 13-14)
  - **Parallel Group**: Wave 4
  - **Blocks**: Tasks 16-17
  - **Blocked By**: Task 1

  **References**:
  - V2 macro researcher for sector list: `industry-macro-researcher/SKILL.md` lines 15-24
  - Context file purpose: Loaded via contextFiles in agent.yaml (task 4)

  **Content Structure (example for tech-ai.md)**:
  ```markdown
  # Technology & AI Sector Context

  ## Primary ETF
  - **XLK** (Technology Select Sector SPDR Fund)

  ## Key Companies
  - AAPL (Apple)
  - MSFT (Microsoft)
  - NVDA (NVIDIA)
  - META (Meta Platforms)
  - GOOGL (Alphabet)
  - AVGO (Broadcom)
  - AMD (Advanced Micro Devices)
  - CRM (Salesforce)

  ## Recent Trends
  - AI revolution driving semiconductor demand
  - Cloud infrastructure expansion
  - Cybersecurity increasing priority

  ## Typical Catalysts
  - Quarterly earnings (Jan, Apr, Jul, Oct)
  - Product launches (iPhone, new AI chips)
  - AI advancement announcements
  - Regulatory decisions (antitrust, data privacy)
  ```

  **Acceptance Criteria**:
  - [ ] All 6 sector files created
  - [ ] Each file has Primary ETF section
  - [ ] Each file lists 8-10 key companies
  - [ ] Each file has Recent Trends section
  - [ ] Each file has Typical Catalysts section
  - [ ] Each file 20-40 lines

  **Agent-Executed QA**:
  ```
  Scenario: Sector context files validation
    Tool: Bash (ls/grep)
    Steps:
      1. ls "agents/industry-macro-researcher/sectors" | wc -l → 6
      2. for file in tech-ai healthcare energy fintech consumer industrial; do
           test -f "agents/industry-macro-researcher/sectors/${file}.md"
         done
      3. grep -c "Primary ETF" agents/industry-macro-researcher/sectors/tech-ai.md → 1
      4. grep -c "Key Companies" agents/industry-macro-researcher/sectors/tech-ai.md → 1
      5. wc -l agents/industry-macro-researcher/sectors/tech-ai.md → 20-40 range
    Expected: All 6 files with required sections
  ```

  **Commit**: YES
  - Message: `feat(openclaw-v3): add 6 sector context files for macro researcher`
  - Files: `agents/industry-macro-researcher/sectors/*.md`

---

### Wave 5: Documentation (Parallel)

- [x] 16. Create MIGRATION-GUIDE-v3.md

  **What to do**:
  - Create `MIGRATION-GUIDE-v3.md` documenting v2→v3 migration
  - Cover architecture changes (Skill-based → Dedicated Agents)
  - Explain file structure changes
  - Explain configuration split (SKILL.md → agent.yaml + system.md)
  - Document model/thinking assignment changes
  - Provide step-by-step migration instructions
  - Include configuration comparison tables
  - Include troubleshooting section

  **Must NOT do**:
  - Don't skip any major change
  - Don't omit troubleshooting

  **Recommended Agent Profile**:
  - **Category**: `writing`
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES (with Task 17)
  - **Parallel Group**: Wave 5
  - **Blocks**: Task 18
  - **Blocked By**: Tasks 8-15

  **References**:
  - V3 spec: `DEDICATED_AGENTS_SETUP_GUIDE.md` entire file
  - V2 CHANGELOG: `CHANGELOG-v2.0.md` (migration guide pattern)
  - V2 structure: `quick-start-guide-v2.md`

  **Content Structure**:
  ```markdown
  # Migration Guide: V2 (Skill-based) → V3 (Dedicated Agents)

  ## Overview
  [Architecture comparison table]

  ## Key Changes
  ### 1. File Structure
  [V2 vs V3 comparison]

  ### 2. Configuration Split
  [SKILL.md → agent.yaml + system.md]

  ### 3. Model & Thinking Assignment
  [Per-agent control]

  ### 4. MCP Server Assignment
  [Explicit per-agent]

  ## Migration Steps
  ### Step 1: Backup V2
  ### Step 2: Create V3 Structure
  ### Step 3: Convert Agents
  ### Step 4: Update Configuration
  ### Step 5: Test

  ## Configuration Mapping
  [V2 config → V3 config tables]

  ## Troubleshooting
  [Common issues and solutions]

  ## Rollback Instructions
  [How to revert to V2 if needed]
  ```

  **Acceptance Criteria**:
  - [ ] File exists: `MIGRATION-GUIDE-v3.md`
  - [ ] Architecture comparison table
  - [ ] File structure comparison
  - [ ] Step-by-step migration instructions
  - [ ] Configuration mapping tables
  - [ ] Troubleshooting section
  - [ ] Rollback instructions
  - [ ] File length >= 300 lines

  **Agent-Executed QA**:
  ```
  Scenario: Migration guide validation
    Tool: Bash (grep)
    Steps:
      1. test -f "MIGRATION-GUIDE-v3.md"
      2. grep -c "## Key Changes\|## Migration Steps" → >= 2
      3. grep -c "SKILL.md\|agent.yaml\|system.md" → >= 5
      4. grep -c "Troubleshooting" → >= 1
      5. grep -c "Rollback" → >= 1
      6. wc -l → >= 300
    Expected: Comprehensive migration guide
  ```

  **Commit**: YES
  - Message: `docs(openclaw-v3): add comprehensive v2→v3 migration guide`
  - Files: `MIGRATION-GUIDE-v3.md`

---

- [x] 17. Create quick-start-guide-v3.md

  **What to do**:
  - Create `quick-start-guide-v3.md` for v3.0
  - Document v3-specific setup (agent.yaml + system.md structure)
  - Update folder structure documentation
  - Update configuration instructions (openclaw.yaml + mcp-servers.yaml)
  - Update deployment instructions
  - Keep API key setup section (unchanged from v2)
  - Update example commands (if any changes)
  - Highlight v3 improvements (cost control, testing, retry)

  **Must NOT do**:
  - Don't copy v2 guide verbatim (update for v3 structure)
  - Don't skip v3-specific configuration steps

  **Recommended Agent Profile**:
  - **Category**: `writing`
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES (with Task 16)
  - **Parallel Group**: Wave 5
  - **Blocks**: Task 18
  - **Blocked By**: Tasks 8-15

  **References**:
  - V2 quick-start: `quick-start-guide-v2.md`
  - V3 spec: `DEDICATED_AGENTS_SETUP_GUIDE.md` sections 7 (deployment), 4 (config)

  **Content Structure**:
  ```markdown
  # Quick Start Guide v3.0 — OpenClaw Investment Agents

  ## 🚀 Getting Started

  ## Prerequisites
  [API keys, system requirements]

  ## Installation
  ### Step 1: Download v3.0
  ### Step 2: Configure MCP Servers
  ### Step 3: Setup Environment Variables
  ### Step 4: Deploy Agents

  ## Folder Structure
  [V3 structure: agents/ with agent.yaml + system.md]

  ## Running Research
  [Same workflow as v2, backend improved]

  ## Understanding Output
  [Same output as v2]

  ## V3 Improvements
  - Per-agent model selection
  - Granular thinking control
  - Better cost management
  - Easier testing/debugging

  ## Troubleshooting
  [V3-specific issues]
  ```

  **Acceptance Criteria**:
  - [ ] File exists: `quick-start-guide-v3.md`
  - [ ] Documents v3 folder structure
  - [ ] Includes agent.yaml + system.md setup
  - [ ] Includes openclaw.yaml configuration
  - [ ] Includes MCP servers setup
  - [ ] Highlights v3 improvements
  - [ ] File length >= 200 lines

  **Agent-Executed QA**:
  ```
  Scenario: Quick-start guide v3 validation
    Tool: Bash (grep)
    Steps:
      1. test -f "quick-start-guide-v3.md"
      2. grep -c "agent.yaml\|system.md" → >= 3
      3. grep -c "openclaw.yaml" → >= 2
      4. grep -c "v3\|V3\|3.0" → >= 5
      5. grep -c "Improvements\|improvements" → >= 1
      6. wc -l → >= 200
    Expected: V3-specific quick-start guide
  ```

  **Commit**: YES
  - Message: `docs(openclaw-v3): add quick-start guide v3.0 with new structure`
  - Files: `quick-start-guide-v3.md`

---

### Wave 6: Final Package

- [x] 18. Create v3.0 ZIP package

  **What to do**:
  - Create ZIP file: `speculative-growth-agent-v3.0.zip`
  - Include entire v3.0 folder:
    - agents/ (all 5 agents with agent.yaml + system.md)
    - config/ (openclaw.yaml, mcp-servers.yaml, .env.template)
    - MIGRATION-GUIDE-v3.md
    - quick-start-guide-v3.md
  - Verify ZIP integrity
  - Test extraction

  **Must NOT do**:
  - Don't include v2.0 files
  - Don't include .sisyphus/ or .planning/ directories

  **Recommended Agent Profile**:
  - **Category**: `quick`
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: NO (final step)
  - **Blocks**: None
  - **Blocked By**: Tasks 16-17

  **References**:
  - V3 deliverable structure from Work Objectives

  **Acceptance Criteria**:
  - [ ] ZIP file exists: `speculative-growth-agent-v3.0.zip`
  - [ ] Contains agents/ directory with 5 agents
  - [ ] Contains config/ directory with 3 files
  - [ ] Contains MIGRATION-GUIDE-v3.md
  - [ ] Contains quick-start-guide-v3.md
  - [ ] ZIP extracts without errors

  **Agent-Executed QA**:
  ```
  Scenario: V3 ZIP package validation
    Tool: Bash (zip/unzip)
    Steps:
      1. cd "Market research/speculative-growth-investment-agent-v3.0"
      2. zip -r speculative-growth-agent-v3.0.zip agents/ config/ *.md
      3. test -f speculative-growth-agent-v3.0.zip
      4. unzip -l speculative-growth-agent-v3.0.zip | grep -c "agent.yaml" → >= 5
      5. unzip -l speculative-growth-agent-v3.0.zip | grep -c "system.md" → >= 5
      6. unzip -l speculative-growth-agent-v3.0.zip | grep -c "openclaw.yaml" → 1
    Expected: Complete v3 package
  ```

  **Commit**: YES
  - Message: `build(openclaw-v3): create v3.0 distribution package`
  - Files: `speculative-growth-agent-v3.0.zip`

---

## Commit Strategy

| After Task | Message | Files |
|------------|---------|-------|
| 1 | `feat(openclaw-v3): initialize v3.0 folder structure for Dedicated Agents` | v3.0 root and subdirectories |
| 2 | `feat(openclaw-v3): add centralized openclaw.yaml with 5 agents registered` | config/openclaw.yaml |
| 3 | `feat(openclaw-v3): add investment-orchestrator agent.yaml` | agents/investment-orchestrator/agent.yaml |
| 4 | `feat(openclaw-v3): add industry-macro-researcher agent.yaml with 6 sector contexts` | agents/industry-macro-researcher/agent.yaml |
| 5 | `feat(openclaw-v3): add industry-selection-analyst agent.yaml with high thinking` | agents/industry-selection-analyst/agent.yaml |
| 6 | `feat(openclaw-v3): add ticker-deep-researcher agent.yaml with high thinking and exec` | agents/ticker-deep-researcher/agent.yaml |
| 7 | `feat(openclaw-v3): add report-compiler agent.yaml with medium thinking` | agents/report-compiler/agent.yaml |
| 8 | `feat(openclaw-v3): migrate orchestrator system.md (clean prompt, no config)` | agents/investment-orchestrator/system.md |
| 9 | `feat(openclaw-v3): migrate macro-researcher system.md + 6 sector context files` | agents/industry-macro-researcher/ |
| 10 | `feat(openclaw-v3): migrate selection-analyst system.md (clean prompt)` | agents/industry-selection-analyst/system.md |
| 11 | `feat(openclaw-v3): migrate deep-researcher system.md (all criteria + Devil's Advocate)` | agents/ticker-deep-researcher/system.md |
| 12 | `feat(openclaw-v3): migrate report-compiler system.md (dual reports + DOCX)` | agents/report-compiler/system.md |
| 13 | `feat(openclaw-v3): add MCP servers configuration` | config/mcp-servers.yaml |
| 14 | `feat(openclaw-v3): add .env.template with API key placeholders` | config/.env.template |
| 15 | `feat(openclaw-v3): add 6 sector context files for macro researcher` | agents/industry-macro-researcher/sectors/*.md |
| 16 | `docs(openclaw-v3): add comprehensive v2→v3 migration guide` | MIGRATION-GUIDE-v3.md |
| 17 | `docs(openclaw-v3): add quick-start guide v3.0 with new structure` | quick-start-guide-v3.md |
| 18 | `build(openclaw-v3): create v3.0 distribution package` | speculative-growth-agent-v3.0.zip |

---

## Success Criteria

### Verification Commands
```bash
# Check v3 structure
ls -la "Market research/speculative-growth-investment-agent-v3.0/"
ls -la "Market research/speculative-growth-investment-agent-v3.0/agents/"
ls -la "Market research/speculative-growth-investment-agent-v3.0/config/"

# Verify agent files
find "Market research/speculative-growth-investment-agent-v3.0/agents" -name "agent.yaml" | wc -l  # Should be 5
find "Market research/speculative-growth-investment-agent-v3.0/agents" -name "system.md" | wc -l   # Should be 5

# Verify configs
test -f "Market research/speculative-growth-investment-agent-v3.0/config/openclaw.yaml"
test -f "Market research/speculative-growth-investment-agent-v3.0/config/mcp-servers.yaml"
test -f "Market research/speculative-growth-investment-agent-v3.0/config/.env.template"

# Verify sector files
ls "Market research/speculative-growth-investment-agent-v3.0/agents/industry-macro-researcher/sectors/" | wc -l  # Should be 6

# Verify docs
test -f "Market research/speculative-growth-investment-agent-v3.0/MIGRATION-GUIDE-v3.md"
test -f "Market research/speculative-growth-investment-agent-v3.0/quick-start-guide-v3.md"

# Verify ZIP
test -f "Market research/speculative-growth-investment-agent-v3.0/speculative-growth-agent-v3.0.zip"
unzip -l "Market research/speculative-growth-investment-agent-v3.0/speculative-growth-agent-v3.0.zip" | head -20
```

### Final Checklist
- [x] All 5 agents converted to v3 structure
- [x] All agent.yaml files valid YAML
- [x] All system.md files clean (no config/frontmatter)
- [x] Centralized openclaw.yaml with all agents registered
- [x] MCP servers configuration complete
- [x] Environment template created
- [x] 6 sector context files created
- [x] Migration guide comprehensive
- [x] Quick-start guide updated for v3
- [x] All v2 functionality preserved:
  - [x] Two-phase workflow
  - [x] Devil's Advocate validation
  - [x] Confidence gating (70% macro, 80% ticker)
  - [x] Source requirements (5 macro, 8 ticker)
  - [x] Verbose MD + JSON outputs
  - [x] Dual reports (executive + detailed)
  - [x] Russian language output
  - [x] All screening criteria
  - [x] Chart data JSON
- [x] ZIP package created and validated

---

*Migration Plan v2→v3 — Created for Игорядзе — February 2026*
