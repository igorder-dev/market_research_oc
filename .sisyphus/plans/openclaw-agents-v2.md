# OpenClaw Speculative Growth Investment Agent v2.0

## TL;DR

> **Quick Summary**: Regenerate the entire OpenClaw agents pack with two-phase workflow, verbose MD reports, dual output (executive + detailed in HTML/Word), and deep research requirements with 80% confidence gating.
> 
> **Deliverables**:
> - Complete v2.0 agent SKILL.md files (6 agents)
> - CHANGELOG-v2.0.md with key differences
> - Updated quick-start-guide-v2.md
> - Main documentation file
> - ZIP package with all files
> 
> **Estimated Effort**: Large
> **Parallel Execution**: YES - 3 waves
> **Critical Path**: Task 1 → Task 2 → Task 3 → Tasks 4-8 (parallel) → Task 9 → Task 10

---

## Context

### Original Request
User identified 4 critical issues with OpenClaw v1.0:
1. Shallow research - agents grab first sources, don't go deep
2. Dry JSON output - no analysis insights, impacts trust
3. Fixed industries - all 6 run regardless of relevance
4. HTML only - Word missing, single combined report

### Interview Summary
**Key Requirements Confirmed**:
- Two-phase workflow: Phase 1 (macro research + selection) → Phase 2 (deep ticker research)
- Every agent outputs BOTH JSON + verbose MD report with chart data points
- Dual reports: Short executive (dry reco) + Detailed (all agent reports combined)
- Deep research: min 5 sources per agent, 80%+ confidence before proceeding
- Output formats: HTML + Word for both report types
- Final deliverable: ZIP with config guide highlighting changes

**Research Findings**:
- v1.0 Perplexity single-agent prompt has excellent verbose format to replicate
- v1.0 has good confidence scoring methodology (preserve)
- v1.0 Devil's Advocate validation is critical (preserve)
- MCP server configs work fine (no changes needed)

---

## Work Objectives

### Core Objective
Create production-ready OpenClaw agents pack v2.0 that produces trustworthy, well-documented investment research with transparent reasoning.

### Concrete Deliverables
```
Market research/speculative-growth-investment-agent-v2.0/
├── CHANGELOG-v2.0.md
├── quick-start-guide-v2.md
├── speculative-growth-agent-prompts-v2.md
├── openclaw-skills/
│   ├── investment-orchestrator-v2/SKILL.md
│   ├── industry-macro-researcher/SKILL.md
│   ├── industry-selection-analyst/SKILL.md
│   ├── ticker-deep-researcher-template/SKILL.md
│   └── report-compiler-v2/SKILL.md
└── speculative-growth-agent-v2.0.zip (final package)
```

### Definition of Done
- [x] All 5 SKILL.md files created with complete prompts
- [x] CHANGELOG clearly explains v1.0 → v2.0 differences
- [x] Quick-start guide updated for v2.0 workflow
- [x] Main documentation complete
- [x] ZIP file created with all contents
- [x] All files use Russian language for report output (per original spec)

### Must Have
- Two-phase architecture (macro → selection → ticker deep dive)
- Verbose MD report template in every researcher agent
- Minimum 5 sources requirement per agent
- Confidence gating with iteration loop
- Dual report output (executive + detailed)
- Word (DOCX) generation alongside HTML
- Chart data points JSON in MD reports
- Devil's Advocate validation preserved
- All v1.0 screening criteria preserved

### Must NOT Have (Guardrails)
- NO removing Devil's Advocate validation
- NO confidence scores > 95%
- NO tickers without stop-loss
- NO tickers with confidence < 80%
- NO changes to core screening criteria
- NO changes to MCP server configurations
- NO English-only reports (Russian required)
- NO single-report output (must be dual)

---

## Verification Strategy

> **UNIVERSAL RULE: ZERO HUMAN INTERVENTION**
> All tasks verifiable by agent using file system checks and content validation.

### Test Decision
- **Infrastructure exists**: N/A (documentation/config files, not code)
- **Automated tests**: None (Markdown files)
- **Framework**: N/A

### Agent-Executed QA Scenarios (MANDATORY)

**For each SKILL.md file:**
```
Scenario: SKILL.md file structure validation
  Tool: Bash (grep/cat)
  Steps:
    1. Check file exists: test -f [path]
    2. Check frontmatter present: grep "^---" [path] | wc -l >= 2
    3. Check required sections: grep -c "## Роль\|## Конфигурация\|## Методология\|## Output" [path]
    4. Check minimum length: wc -l [path] >= 200
  Expected Result: All checks pass
```

**For ZIP package:**
```
Scenario: ZIP contains all required files
  Tool: Bash (unzip -l)
  Steps:
    1. List ZIP contents: unzip -l [zip_path]
    2. Verify all 5 SKILL.md files present
    3. Verify CHANGELOG, quick-start, main doc present
  Expected Result: All 9+ files in ZIP
```

---

## Execution Strategy

### Parallel Execution Waves

```
Wave 1 (Start Immediately):
├── Task 1: Create folder structure
└── (setup only, fast)

Wave 2 (After Wave 1):
├── Task 2: Investment Orchestrator v2 SKILL.md
├── Task 3: Industry Macro Researcher SKILL.md  
├── Task 4: Industry Selection Analyst SKILL.md
├── Task 5: Ticker Deep Researcher SKILL.md
└── Task 6: Report Compiler v2 SKILL.md
(All 5 can run in parallel - independent agent definitions)

Wave 3 (After Wave 2):
├── Task 7: CHANGELOG-v2.0.md
├── Task 8: quick-start-guide-v2.md
└── Task 9: Main documentation file
(Can partially parallel - CHANGELOG independent, others reference skills)

Wave 4 (After Wave 3):
└── Task 10: Create ZIP package

Critical Path: Task 1 → Tasks 2-6 → Tasks 7-9 → Task 10
Parallel Speedup: ~50% faster than sequential
```

---

## TODOs

- [x] 1. Create v2.0 folder structure

  **What to do**:
  - Create `Market research/speculative-growth-investment-agent-v2.0/` directory
  - Create `openclaw-skills/` subdirectory with 5 agent folders
  - Verify structure exists

  **Must NOT do**:
  - Don't modify v1.0 files

  **Recommended Agent Profile**:
  - **Category**: `quick`
  - **Skills**: [`git-master`] (for clean file operations)

  **Parallelization**:
  - **Can Run In Parallel**: NO (prerequisite for all others)
  - **Blocks**: Tasks 2-10
  - **Blocked By**: None

  **References**:
  - Existing v1.0 structure: `Market research/speculative-growth-investment-agent-v1.0/openclaw-skills/`

  **Acceptance Criteria**:
  - [ ] Directory exists: `Market research/speculative-growth-investment-agent-v2.0/`
  - [ ] Subdirectories exist for all 5 agents
  - [ ] `ls -la` shows correct structure

  **Commit**: NO (group with others)

---

- [x] 2. Create Investment Orchestrator v2 SKILL.md

  **What to do**:
  - Create `investment-orchestrator-v2/SKILL.md`
  - Implement two-phase workflow coordination:
    - Phase 1: Dispatch 6 industry macro researchers in parallel
    - Phase 1.5: Wait for results, dispatch Industry Selection Analyst
    - Phase 2: Dispatch ticker deep researchers ONLY for selected industries (3-4)
    - Phase 3: Dispatch Report Compiler v2
  - Include error handling, timeout management, progress tracking
  - Add configuration for min sources, confidence thresholds
  - All output in Russian

  **Must NOT do**:
  - Don't hardcode industry selection (dynamic based on Phase 1)
  - Don't skip Phase 1.5 selection step

  **Recommended Agent Profile**:
  - **Category**: `writing`
  - **Skills**: []
  - Reason: Technical writing of detailed prompt/skill definition

  **Parallelization**:
  - **Can Run In Parallel**: YES (with Tasks 3-6)
  - **Parallel Group**: Wave 2 (with Tasks 3, 4, 5, 6)
  - **Blocks**: Tasks 7, 8, 9
  - **Blocked By**: Task 1

  **References**:
  - v1.0 orchestrator: `Market research/speculative-growth-investment-agent-v1.0/openclaw-skills/investment-orchestrator/SKILL.md`
  - Two-phase architecture design from analysis

  **Content Structure**:
  ```markdown
  ---
  name: investment-orchestrator-v2
  description: "Two-phase orchestrator for speculative growth research"
  version: 2.0.0
  ---
  
  # Investment Research Orchestrator v2
  
  ## Роль
  [Coordinator description - manages Phase 1, 1.5, 2, 3]
  
  ## Конфигурация системы
  [yaml config with phase settings, timeouts, thresholds]
  
  ## Phase 1: Industry Macro Research
  [Dispatch 6 macro researchers, collect results]
  
  ## Phase 1.5: Industry Selection
  [Dispatch selection analyst, get top 3-4 industries]
  
  ## Phase 2: Ticker Deep Research
  [Dispatch deep researchers only for selected industries]
  
  ## Phase 3: Report Compilation
  [Dispatch report compiler v2]
  
  ## Error Handling
  [Timeout, retry, fallback logic]
  
  ## Handoff Protocol
  [JSON structures between phases]
  ```

  **Acceptance Criteria**:
  - [ ] File exists at correct path
  - [ ] Contains frontmatter with name, description, version
  - [ ] Documents all 4 phases (1, 1.5, 2, 3)
  - [ ] Includes configuration yaml block
  - [ ] Includes error handling section
  - [ ] File length >= 300 lines

  **Agent-Executed QA**:
  ```
  Scenario: Orchestrator v2 structure validation
    Tool: Bash
    Steps:
      1. test -f "Market research/speculative-growth-investment-agent-v2.0/openclaw-skills/investment-orchestrator-v2/SKILL.md"
      2. grep -c "Phase 1\|Phase 2\|Phase 3" [file] >= 3
      3. grep -c "industry-selection-analyst\|Industry Selection" [file] >= 1
      4. wc -l [file] >= 300
    Expected: All pass
  ```

  **Commit**: YES
  - Message: `feat(openclaw): add Investment Orchestrator v2 with two-phase workflow`
  - Files: `Market research/speculative-growth-investment-agent-v2.0/openclaw-skills/investment-orchestrator-v2/SKILL.md`

---

- [x] 3. Create Industry Macro Researcher SKILL.md

  **What to do**:
  - Create `industry-macro-researcher/SKILL.md`
  - Template for Phase 1 agents (6 instances with different sectors)
  - Focus on MACRO analysis only (not individual tickers):
    - Sector performance vs S&P 500
    - Tailwinds/headwinds
    - Rotation phase
    - Catalyst density
    - Overall sector score
  - Output BOTH:
    - Structured JSON (for orchestrator)
    - Verbose MD report with:
      - Data sources table (min 5)
      - Analysis narrative
      - Chart data points JSON
      - Confidence justification
  - Minimum 5 sources requirement with iteration loop
  - Russian language output

  **Must NOT do**:
  - Don't include individual ticker analysis (that's Phase 2)
  - Don't skip source citation requirements

  **Recommended Agent Profile**:
  - **Category**: `writing`
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES (with Tasks 2, 4, 5, 6)
  - **Parallel Group**: Wave 2
  - **Blocks**: Tasks 7, 8, 9
  - **Blocked By**: Task 1

  **References**:
  - v1.0 industry template: `Market research/speculative-growth-investment-agent-v1.0/openclaw-skills/industry-researcher-template/SKILL.md`
  - Perplexity verbose format: `Market research/speculative-growth-investment-agent-v1.0/speculative-growth-agent-prompts.md` lines 269-430

  **Content Structure**:
  ```markdown
  ---
  name: industry-macro-researcher
  description: "Phase 1 macro analysis for industry sectors"
  version: 2.0.0
  ---
  
  # Industry Macro Researcher
  
  ## Роль
  [Macro analyst focusing on sector-level trends]
  
  ## Sector Variants
  [Table: tech-ai, healthcare, energy, fintech, consumer, industrial]
  
  ## Research Requirements
  - Minimum sources: 5
  - Confidence threshold: 70% for macro (lower than ticker)
  - Iteration on low confidence: YES
  
  ## Methodology
  ### Step 1: Sector Performance Analysis
  ### Step 2: Tailwind/Headwind Identification
  ### Step 3: Rotation Phase Assessment
  ### Step 4: Catalyst Density Scoring
  ### Step 5: Overall Macro Score Calculation
  
  ## Output Format
  ### JSON Output (for orchestrator)
  ### MD Report Output (verbose, for final report)
  
  ## MD Report Template
  [Full verbose template with source table, analysis, chart data]
  
  ## MCP Tools
  [alpha_vantage, perplexity, web_search]
  ```

  **Acceptance Criteria**:
  - [ ] File exists at correct path
  - [ ] Contains MD Report Template section with source table format
  - [ ] Specifies minimum 5 sources requirement
  - [ ] Includes confidence iteration loop description
  - [ ] Contains chart data points JSON format
  - [ ] File length >= 350 lines

  **Agent-Executed QA**:
  ```
  Scenario: Macro researcher structure validation
    Tool: Bash
    Steps:
      1. test -f [path]
      2. grep -c "MD Report\|Verbose\|verbose" [file] >= 2
      3. grep -c "minimum.*source\|min.*5\|минимум.*источник" [file] >= 1
      4. grep -c "chart.*data\|Chart Data\|график" [file] >= 1
    Expected: All pass
  ```

  **Commit**: YES
  - Message: `feat(openclaw): add Industry Macro Researcher with verbose MD output`
  - Files: `Market research/speculative-growth-investment-agent-v2.0/openclaw-skills/industry-macro-researcher/SKILL.md`

---

- [x] 4. Create Industry Selection Analyst SKILL.md

  **What to do**:
  - Create `industry-selection-analyst/SKILL.md`
  - NEW agent (doesn't exist in v1.0)
  - Receives macro analysis from all 6 industry researchers
  - Evaluates and ranks industries by:
    - Macro score
    - Tailwind strength
    - Catalyst proximity
    - Risk-adjusted opportunity
  - Selects TOP 3-4 industries for Phase 2 deep research
  - Outputs selection rationale with justification
  - Russian language output

  **Must NOT do**:
  - Don't select more than 4 industries (focus resources)
  - Don't select less than 2 industries (need diversification)

  **Recommended Agent Profile**:
  - **Category**: `writing`
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES (with Tasks 2, 3, 5, 6)
  - **Parallel Group**: Wave 2
  - **Blocks**: Tasks 7, 8, 9
  - **Blocked By**: Task 1

  **References**:
  - Industry scoring from v1.0: `speculative-growth-agent-prompts.md` lines 124-136

  **Content Structure**:
  ```markdown
  ---
  name: industry-selection-analyst
  description: "Selects top industries from Phase 1 for deep research"
  version: 2.0.0
  ---
  
  # Industry Selection Analyst
  
  ## Роль
  [Senior analyst selecting top industries]
  
  ## Input
  [Receives 6 industry macro reports]
  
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
  - Minimum score threshold: 70
  - Diversification: No more than 2 from same super-sector
  
  ## Output Format
  [JSON with selected industries + rationale MD]
  ```

  **Acceptance Criteria**:
  - [ ] File exists at correct path
  - [ ] Contains scoring matrix table
  - [ ] Specifies 3-4 industry selection limit
  - [ ] Includes selection rationale requirement
  - [ ] File length >= 150 lines

  **Agent-Executed QA**:
  ```
  Scenario: Selection analyst structure validation
    Tool: Bash
    Steps:
      1. test -f [path]
      2. grep -c "3-4\|top 3\|top 4\|топ" [file] >= 1
      3. grep -c "Selection\|selection\|выбор" [file] >= 2
    Expected: All pass
  ```

  **Commit**: YES
  - Message: `feat(openclaw): add Industry Selection Analyst for Phase 1.5`
  - Files: `Market research/speculative-growth-investment-agent-v2.0/openclaw-skills/industry-selection-analyst/SKILL.md`

---

- [x] 5. Create Ticker Deep Researcher SKILL.md

  **What to do**:
  - Create `ticker-deep-researcher-template/SKILL.md`
  - Phase 2 agent - deep individual ticker analysis
  - Comprehensive methodology:
    - Quantitative screening (all v1.0 criteria)
    - Qualitative analysis (moat, management, scalability)
    - Technical analysis
    - Catalyst mapping
    - Devil's Advocate (CRITICAL - preserve from v1.0)
    - Confidence scoring (multi-factor weighted)
  - Deep research requirements:
    - Minimum 8 sources per ticker
    - Iteration loop if confidence < 80%
    - Max 3 iterations before marking insufficient
  - Output BOTH:
    - Structured JSON (for compiler)
    - Verbose MD report per ticker with:
      - All data sources cited
      - Calculations shown with formulas
      - Chart data points
      - Devil's Advocate analysis detailed
      - Confidence justification paragraph
  - Russian language output

  **Must NOT do**:
  - Don't skip Devil's Advocate analysis
  - Don't allow confidence > 95%
  - Don't skip stop-loss specification
  - Don't include tickers with confidence < 80%

  **Recommended Agent Profile**:
  - **Category**: `writing`
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES (with Tasks 2, 3, 4, 6)
  - **Parallel Group**: Wave 2
  - **Blocks**: Tasks 7, 8, 9
  - **Blocked By**: Task 1

  **References**:
  - v1.0 researcher template: `Market research/speculative-growth-investment-agent-v1.0/openclaw-skills/industry-researcher-template/SKILL.md` (entire file)
  - Perplexity verbose format: `speculative-growth-agent-prompts.md` lines 269-430
  - Confidence scoring: `speculative-growth-agent-prompts.md` lines 1620-1733

  **Content Structure**:
  ```markdown
  ---
  name: ticker-deep-researcher
  description: "Phase 2 deep ticker analysis with verbose output"
  version: 2.0.0
  ---
  
  # Ticker Deep Researcher
  
  ## Роль
  [Senior analyst for individual ticker deep dives]
  
  ## Deep Research Requirements
  - Minimum sources per ticker: 8
  - Confidence threshold: 80%
  - Iteration on low confidence: YES (max 3)
  - All calculations must be shown
  
  ## Methodology
  [Full methodology from v1.0 PLUS verbose output requirements]
  
  ### Step 1-7: [Same as v1.0]
  
  ## Output Format
  ### JSON Output
  [Structured data for compiler]
  
  ### MD Report Output (VERBOSE)
  [Complete template with all sections]
  
  ## MD Report Template
  # Ticker Research Report: [SYMBOL]
  
  ## Executive Summary
  
  ## Data Sources Used
  | # | Source | Type | Date | Key Data |
  ...
  
  ## Quantitative Analysis
  [Metrics with calculations shown]
  
  ## Qualitative Analysis
  [Moat, management, scalability]
  
  ## Technical Analysis
  [Signals with chart data]
  
  ## Catalyst Timeline
  [Dated events]
  
  ## Devil's Advocate Analysis
  [DETAILED bear case, assumptions, market efficiency]
  
  ## Confidence Score Calculation
  | Factor | Score | Weight | Contribution |
  ...
  FORMULA: Confidence = Σ(Score × Weight) = XX%
  
  ## Chart Data Points
  ```json
  { "price_history": [...], "volume": [...], ... }
  ```
  
  ## Confidence Justification
  [Paragraph explaining the score]
  
  ## Risk Summary
  [Table with risks, probabilities, mitigations]
  ```

  **Acceptance Criteria**:
  - [ ] File exists at correct path
  - [ ] Contains all v1.0 screening criteria
  - [ ] Devil's Advocate section present and detailed
  - [ ] MD Report Template section with verbose format
  - [ ] Minimum 8 sources requirement stated
  - [ ] Confidence calculation formula shown
  - [ ] Chart data points JSON format included
  - [ ] File length >= 500 lines

  **Agent-Executed QA**:
  ```
  Scenario: Ticker researcher comprehensive validation
    Tool: Bash
    Steps:
      1. test -f [path]
      2. grep -c "Devil.*Advocate\|devil.*advocate" [file] >= 3
      3. grep -c "MD Report\|verbose\|Verbose" [file] >= 2
      4. grep -c "источник\|source\|Source" [file] >= 3
      5. grep -c "Chart Data\|chart.*data\|график" [file] >= 1
      6. wc -l [file] >= 500
    Expected: All pass
  ```

  **Commit**: YES
  - Message: `feat(openclaw): add Ticker Deep Researcher with verbose MD and 8-source minimum`
  - Files: `Market research/speculative-growth-investment-agent-v2.0/openclaw-skills/ticker-deep-researcher-template/SKILL.md`

---

- [x] 6. Create Report Compiler v2 SKILL.md

  **What to do**:
  - Create `report-compiler-v2/SKILL.md`
  - Dual report generation:
    - **Executive Report** (2 pages max):
      - Top recommendations table
      - Quick risk matrix
      - Entry/exit points
      - Dry, actionable format
    - **Detailed Report** (40-60 pages):
      - Executive summary
      - Methodology overview
      - ALL Phase 1 macro reports (verbatim from agents)
      - Industry selection rationale
      - ALL Phase 2 ticker reports (verbatim from agents)
      - Aggregated risk analysis
      - Appendix with full data tables
      - All source citations
  - Output formats:
    - HTML (primary)
    - Word/DOCX (automatic conversion)
  - Include charts:
    - Confidence distribution
    - Sector allocation
    - Risk/Return scatter
  - Russian language
  - Preserve v1.0 HTML styling (it's good)

  **Must NOT do**:
  - Don't generate only one report (must be dual)
  - Don't skip Word generation
  - Don't summarize agent reports (include verbatim for transparency)

  **Recommended Agent Profile**:
  - **Category**: `writing`
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES (with Tasks 2, 3, 4, 5)
  - **Parallel Group**: Wave 2
  - **Blocks**: Tasks 7, 8, 9
  - **Blocked By**: Task 1

  **References**:
  - v1.0 report compiler: `Market research/speculative-growth-investment-agent-v1.0/openclaw-skills/report-compiler/SKILL.md` (925 lines - HTML template)
  - HTML styling to preserve: lines 114-530 of v1.0 report-compiler

  **Content Structure**:
  ```markdown
  ---
  name: report-compiler-v2
  description: "Dual report generation - executive + detailed in HTML/Word"
  version: 2.0.0
  ---
  
  # Report Compiler v2
  
  ## Роль
  [Report generation specialist]
  
  ## Dual Output Requirement
  | Report | Pages | Format | Purpose |
  | Executive | 2 | HTML+DOCX | Quick recommendations |
  | Detailed | 40-60 | HTML+DOCX | Full research trail |
  
  ## Executive Report Structure
  1. Top Recommendations Table
  2. Quick Risk Matrix
  3. Entry/Exit Points
  
  ## Detailed Report Structure
  1. Executive Summary
  2. Methodology
  3. Phase 1: Industry Macro Reports (VERBATIM)
  4. Industry Selection Rationale
  5. Phase 2: Ticker Deep Dives (VERBATIM)
  6. Aggregated Risk Analysis
  7. Appendix: Data Tables
  8. Appendix: Source Citations
  
  ## HTML Templates
  [Executive template]
  [Detailed template]
  
  ## Word Conversion
  [Pandoc/LibreOffice methods]
  
  ## Chart Generation
  [Chart.js + matplotlib for embedded charts]
  ```

  **Acceptance Criteria**:
  - [ ] File exists at correct path
  - [ ] Documents both executive and detailed report structures
  - [ ] Includes HTML templates for both
  - [ ] Word conversion method documented
  - [ ] Specifies VERBATIM inclusion of agent reports
  - [ ] File length >= 400 lines

  **Agent-Executed QA**:
  ```
  Scenario: Report compiler v2 validation
    Tool: Bash
    Steps:
      1. test -f [path]
      2. grep -c "Executive\|executive" [file] >= 3
      3. grep -c "Detailed\|detailed" [file] >= 3
      4. grep -c "DOCX\|docx\|Word\|word" [file] >= 2
      5. grep -c "VERBATIM\|verbatim" [file] >= 1
    Expected: All pass
  ```

  **Commit**: YES
  - Message: `feat(openclaw): add Report Compiler v2 with dual HTML/Word output`
  - Files: `Market research/speculative-growth-investment-agent-v2.0/openclaw-skills/report-compiler-v2/SKILL.md`

---

- [x] 7. Create CHANGELOG-v2.0.md

  **What to do**:
  - Create `Market research/speculative-growth-investment-agent-v2.0/CHANGELOG-v2.0.md`
  - Document all changes from v1.0:
    - Two-phase architecture (NEW)
    - Verbose MD reports (NEW)
    - Deep research requirements (NEW)
    - Dual report output (NEW)
    - Industry Selection Analyst (NEW agent)
  - Include migration guide
  - Include config changes

  **Must NOT do**:
  - Don't omit any major change

  **Recommended Agent Profile**:
  - **Category**: `writing`
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES (with Tasks 8, 9)
  - **Parallel Group**: Wave 3
  - **Blocks**: Task 10
  - **Blocked By**: Tasks 2-6

  **References**:
  - v1.0 structure for comparison
  - All new SKILL.md files

  **Acceptance Criteria**:
  - [ ] File exists
  - [ ] Documents 5 major changes
  - [ ] Includes migration guide section
  - [ ] Includes config changes
  - [ ] File length >= 200 lines

  **Commit**: YES
  - Message: `docs(openclaw): add CHANGELOG v2.0 with migration guide`
  - Files: `Market research/speculative-growth-investment-agent-v2.0/CHANGELOG-v2.0.md`

---

- [x] 8. Create quick-start-guide-v2.md

  **What to do**:
  - Create updated quick-start guide for v2.0
  - Document new folder structure
  - Explain two-phase workflow to users
  - Update example commands
  - Keep API key setup (unchanged)

  **Recommended Agent Profile**:
  - **Category**: `writing`
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES (with Tasks 7, 9)
  - **Parallel Group**: Wave 3
  - **Blocks**: Task 10
  - **Blocked By**: Tasks 2-6

  **References**:
  - v1.0 quick-start: `Market research/speculative-growth-investment-agent-v1.0/quick-start-guide.md`

  **Acceptance Criteria**:
  - [ ] File exists
  - [ ] Documents v2.0 folder structure
  - [ ] Explains two-phase workflow
  - [ ] Includes example commands
  - [ ] File length >= 150 lines

  **Commit**: YES
  - Message: `docs(openclaw): add quick-start guide v2.0`
  - Files: `Market research/speculative-growth-investment-agent-v2.0/quick-start-guide-v2.md`

---

- [x] 9. Create main documentation file

  **What to do**:
  - Create `speculative-growth-agent-prompts-v2.md`
  - Comprehensive documentation including:
    - Architecture overview with diagrams
    - All agent descriptions
    - Perplexity single-agent prompt (updated for verbose output)
    - OpenClaw multi-agent system (v2.0)
    - MCP server configurations
    - Confidence scoring methodology
  - Adapt Perplexity prompt to include verbose output format

  **Recommended Agent Profile**:
  - **Category**: `writing`
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: PARTIAL (after core skills done)
  - **Parallel Group**: Wave 3 (with 7, 8)
  - **Blocks**: Task 10
  - **Blocked By**: Tasks 2-6

  **References**:
  - v1.0 main doc: `Market research/speculative-growth-investment-agent-v1.0/speculative-growth-agent-prompts.md` (1794 lines)

  **Acceptance Criteria**:
  - [ ] File exists
  - [ ] Includes architecture diagram (ASCII)
  - [ ] Includes updated Perplexity prompt
  - [ ] Documents all v2.0 agents
  - [ ] File length >= 1500 lines

  **Commit**: YES
  - Message: `docs(openclaw): add main documentation v2.0`
  - Files: `Market research/speculative-growth-investment-agent-v2.0/speculative-growth-agent-prompts-v2.md`

---

- [x] 10. Create ZIP package

  **What to do**:
  - Create ZIP file containing entire v2.0 folder
  - Verify all files included
  - Name: `speculative-growth-agent-v2.0.zip`

  **Recommended Agent Profile**:
  - **Category**: `quick`
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: NO (final step)
  - **Blocks**: None
  - **Blocked By**: Tasks 7, 8, 9

  **References**:
  - All created files in v2.0 folder

  **Acceptance Criteria**:
  - [ ] ZIP file exists
  - [ ] Contains all 9+ files
  - [ ] Unzip works correctly

  **Agent-Executed QA**:
  ```
  Scenario: ZIP package validation
    Tool: Bash
    Steps:
      1. cd "Market research/speculative-growth-investment-agent-v2.0"
      2. zip -r speculative-growth-agent-v2.0.zip .
      3. unzip -l speculative-growth-agent-v2.0.zip | wc -l >= 10
    Expected: ZIP created with all files
  ```

  **Commit**: YES
  - Message: `build(openclaw): create v2.0 distribution package`
  - Files: `Market research/speculative-growth-investment-agent-v2.0/speculative-growth-agent-v2.0.zip`

---

## Commit Strategy

| After Task | Message | Files |
|------------|---------|-------|
| 2 | `feat(openclaw): add Investment Orchestrator v2 with two-phase workflow` | orchestrator SKILL.md |
| 3 | `feat(openclaw): add Industry Macro Researcher with verbose MD output` | macro researcher SKILL.md |
| 4 | `feat(openclaw): add Industry Selection Analyst for Phase 1.5` | selection analyst SKILL.md |
| 5 | `feat(openclaw): add Ticker Deep Researcher with verbose MD and 8-source minimum` | ticker researcher SKILL.md |
| 6 | `feat(openclaw): add Report Compiler v2 with dual HTML/Word output` | report compiler SKILL.md |
| 7 | `docs(openclaw): add CHANGELOG v2.0 with migration guide` | CHANGELOG |
| 8 | `docs(openclaw): add quick-start guide v2.0` | quick-start |
| 9 | `docs(openclaw): add main documentation v2.0` | main doc |
| 10 | `build(openclaw): create v2.0 distribution package` | ZIP |

---

## Success Criteria

### Verification Commands
```bash
# Check all files exist
ls -la "Market research/speculative-growth-investment-agent-v2.0/"
ls -la "Market research/speculative-growth-investment-agent-v2.0/openclaw-skills/"

# Verify ZIP
unzip -l "Market research/speculative-growth-investment-agent-v2.0/speculative-growth-agent-v2.0.zip"

# Check file lengths
wc -l "Market research/speculative-growth-investment-agent-v2.0/openclaw-skills/"*/*.md
```

### Final Checklist
- [x] All 5 SKILL.md files created (Tasks 2-6)
- [x] CHANGELOG documents all v1.0 → v2.0 changes
- [x] Quick-start guide updated
- [x] Main documentation complete
- [x] ZIP package created and valid
- [x] All files use Russian language for report output
- [x] Two-phase architecture documented
- [x] Verbose MD report templates in all researcher agents
- [x] Minimum source requirements specified
- [x] Confidence gating with iteration loop documented
- [x] Dual report (executive + detailed) structure defined
- [x] Word/DOCX generation method included
