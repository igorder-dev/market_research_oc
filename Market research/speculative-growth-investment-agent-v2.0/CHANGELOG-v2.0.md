# CHANGELOG v2.0 — Speculative Growth Investment Agent

## Overview

**Version:** 2.0.0  
**Release Date:** February 2026  
**Previous Version:** 1.0.0

This document outlines all changes from v1.0 to v2.0 of the OpenClaw Speculative Growth Investment Agent.

---

## Summary of Changes

| Category | v1.0 | v2.0 | Impact |
|----------|------|------|--------|
| **Architecture** | Single-phase | Two-phase (macro → selection → deep) | Major |
| **Agent Count** | 6 researchers + orchestrator + compiler | 6 macro + 1 selector + 3-4 deep + orchestrator + compiler | Major |
| **Output Format** | JSON only | JSON + verbose MD reports | Major |
| **Report Types** | Single combined | Executive (2pg) + Detailed (40-60pg) | Major |
| **Source Requirements** | Not specified | 5 (macro) / 8 (ticker) minimum | Medium |
| **Confidence Gating** | Fixed threshold | Iteration loop if < threshold | Medium |
| **Word Generation** | Manual | Automated | Medium |
| **Chart Data** | No | JSON format included | Minor |

---

## Detailed Changes

### 1. Two-Phase Architecture (NEW)

**v1.0 Workflow:**
```
User Request → 6 Researchers (parallel) → Report Compiler → Output
```

**v2.0 Workflow:**
```
User Request → Phase 1: 6 Macro Researchers (parallel) → 
              Phase 1.5: Industry Selection Analyst → 
              Phase 2: 3-4 Deep Researchers (selected only) → 
              Phase 3: Report Compiler v2 → 
              Dual Output (Executive + Detailed)
```

**Benefits:**
- **Resource Efficiency:** Deep research only for best industries (3-4 vs 6)
- **Quality Focus:** More time per ticker in selected sectors
- **Better Allocation:** Capital directed to highest-opportunity sectors

**Migration:**
- Orchestrator now manages 4 phases instead of 2
- New configuration parameters for phase management
- Updated timeout settings (Phase 2: 600s vs 300s)

---

### 2. Industry Selection Analyst (NEW AGENT)

**What's New:**
- NEW agent: `industry-selection-analyst`
- Receives 6 Phase 1 macro reports
- Applies weighted scoring matrix:
  - Macro Score: 30%
  - Tailwind Strength: 25%
  - Catalyst Proximity: 20%
  - Low Headwind Risk: 15%
  - Rotation Timing: 10%
- Selects exactly 3-4 industries
- Enforces diversification (max 2 per super-sector)

**Why Added:**
- Prevents dilution of research resources
- Ensures focus on highest-probability sectors
- Provides transparent selection rationale

**Files:**
- `openclaw-skills/industry-selection-analyst/SKILL.md` (NEW)

---

### 3. Verbose MD Reports (NEW)

**v1.0:**
- Output: JSON only
- Limited transparency into reasoning
- No intermediate documentation

**v2.0:**
- Output: JSON + verbose MD report for EVERY agent
- Full transparency with:
  - Data sources table (with dates, types)
  - Calculation formulas shown
  - Step-by-step reasoning
  - Chart data points (JSON)
  - Confidence justification paragraphs

**Benefits:**
- **Auditability:** Full research trail
- **Trust:** Clear reasoning builds confidence
- **Reproducibility:** Others can verify analysis
- **Compliance:** Meets institutional standards

**Example Structure:**
```markdown
# Ticker Research Report: PLTR

## Executive Summary
## Data Sources Used (8 sources)
## Quantitative Analysis (with formulas)
## Qualitative Analysis
## Technical Analysis
## Catalyst Timeline
## Devil's Advocate Analysis
## Confidence Score Calculation (with breakdown)
## Chart Data Points (JSON)
## Confidence Justification
```

---

### 4. Deep Research Requirements (ENHANCED)

**v1.0:**
- No minimum source requirement
- Single-pass analysis
- Fixed confidence threshold

**v2.0:**

| Phase | Min Sources | Confidence Threshold | Iteration |
|-------|-------------|---------------------|-----------|
| Phase 1 (Macro) | 5 | 70% | Max 3 |
| Phase 2 (Ticker) | 8 | 80% | Max 3 |

**Iteration Protocol:**
```
IF confidence < threshold:
  1. Identify weak factors
  2. Research additional sources (+3 minimum)
  3. Re-evaluate
  4. Recalculate confidence
  5. Repeat up to 3 times
```

**Why Enhanced:**
- Higher confidence in recommendations
- More comprehensive research
- Better risk assessment

---

### 5. Dual Report Output (NEW)

**v1.0:**
- Single HTML report
- Manual Word conversion
- One-size-fits-all format

**v2.0:**
- **Executive Report:** 2 pages, dry actionable format
- **Detailed Report:** 40-60 pages, full research trail
- Both in HTML + Word (DOCX)
- Automated conversion

**Executive Report Contents:**
- Market snapshot
- Top 5 recommendations table
- Key catalysts (next 60 days)
- Quick risk matrix
- Entry/exit points
- Portfolio construction guidelines

**Detailed Report Contents:**
- Executive summary
- Methodology overview
- ALL Phase 1 reports (verbatim)
- Industry selection rationale
- ALL Phase 2 reports (verbatim)
- Aggregated risk analysis
- Data tables appendix
- Source citations appendix

**Why Dual:**
- **Executives:** Quick decision-making (2 pages)
- **Analysts:** Full transparency (40-60 pages)
- **Compliance:** Complete audit trail

---

### 6. Word Generation (AUTOMATED)

**v1.0:**
- HTML only
- Manual conversion required
- No styling consistency

**v2.0:**
- Automated DOCX generation
- Multiple methods supported:
  - Pandoc (recommended)
  - LibreOffice
  - Python docx library
- Consistent professional styling
- Table of contents included

**Usage:**
```bash
# Method 1: Pandoc
pandoc report.html -o report.docx --reference-doc=template.docx

# Method 2: LibreOffice
libreoffice --headless --convert-to docx report.html
```

---

### 7. Chart Data Points (NEW)

**v1.0:**
- No structured chart data
- Charts embedded as images only

**v2.0:**
- JSON format chart data in every report
- Enables interactive visualizations
- Supports multiple chart types:
  - Price history
  - Confidence breakdown
  - Peer comparison
  - Catalyst timeline
  - Risk/return scatter

**Example:**
```json
{
  "chart_data": {
    "price_history": {
      "dates": ["2025-08", "2025-09", "2025-10"],
      "prices": [28.50, 31.20, 29.80]
    },
    "confidence_breakdown": {
      "labels": ["Fundamental", "Growth", "Valuation"],
      "scores": [88, 90, 75],
      "weights": [25, 20, 15]
    }
  }
}
```

---

## Migration Guide

### For Existing Users

**Step 1: Update Folder Structure**
```bash
# Create new v2.0 directory structure
mkdir -p openclaw-skills-v2/{investment-orchestrator-v2,industry-macro-researcher,industry-selection-analyst,ticker-deep-researcher-template,report-compiler-v2}
```

**Step 2: Replace Agent Files**
- Replace `investment-orchestrator/SKILL.md` → `investment-orchestrator-v2/SKILL.md`
- Replace `industry-researcher-template/SKILL.md` → `industry-macro-researcher/SKILL.md` (6 copies)
- Add NEW `industry-selection-analyst/SKILL.md`
- Replace `report-compiler/SKILL.md` → `report-compiler-v2/SKILL.md`

**Step 3: Update Configuration**

**v1.0 Config:**
```yaml
parallel_agents: 6
timeout_per_agent: 300s
min_confidence: 80
```

**v2.0 Config:**
```yaml
phase_1:
  parallel_agents: 6
  timeout: 300s
  min_sources: 5
  confidence_threshold: 70

phase_1_5:
  timeout: 180s
  selection_range: [3, 4]

phase_2:
  parallel_agents: dynamic
  timeout: 600s
  min_sources: 8
  confidence_threshold: 80
  max_iterations: 3
```

**Step 4: Update API Calls**

**v1.0:**
```json
{
  "agent": "industry-researcher",
  "tickers_per_industry": 5
}
```

**v2.0:**
```json
{
  "agent": "industry-macro-researcher",
  "min_sources": 5,
  "output": ["json", "verbose_md"]
}
```

---

## Configuration Changes

### New Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `phase_1.min_sources` | 5 | Minimum sources for macro research |
| `phase_2.min_sources` | 8 | Minimum sources per ticker |
| `phase_2.max_iterations` | 3 | Max research iterations |
| `selection_range` | [3, 4] | Industries to select |
| `verbatim_reports` | true | Include full agent reports |
| `output_formats` | [HTML, DOCX] | Report formats |

### Changed Parameters

| Parameter | v1.0 | v2.0 | Reason |
|-----------|------|------|--------|
| `timeout_per_agent` | 300s | 600s (Phase 2) | Deep research takes longer |
| `min_confidence` | 80 | 70 (Phase 1) | Macro threshold lower |
| `parallel_agents` | 6 | dynamic | Based on selection |

### Removed Parameters

| Parameter | Replacement |
|-----------|-------------|
| `tickers_per_industry` | Handled by Phase 2 agents |
| `single_report` | `report_types: [executive, detailed]` |

---

## Breaking Changes

### ⚠️ Not Backward Compatible

1. **Agent Names Changed:**
   - `industry-researcher-template` → `industry-macro-researcher`
   - `report-compiler` → `report-compiler-v2`

2. **Output Structure Changed:**
   - v1.0: Single `tickers` array
   - v2.0: Separate `phase_1_reports`, `phase_2_reports`

3. **New Required Agent:**
   - `industry-selection-analyst` must be deployed

4. **Confidence Thresholds:**
   - Phase 1: 70% (was 80%)
   - Phase 2: 80% (unchanged)

---

## Performance Impact

### Resource Usage

| Metric | v1.0 | v2.0 | Change |
|--------|------|------|--------|
| Agents per run | 6 | 6 + 1 + 3-4 | +1 to +2 |
| Time (Phase 1) | — | ~300s | New |
| Time (Phase 1.5) | — | ~180s | New |
| Time (Phase 2) | 300s | ~600s | +100% |
| Time (Phase 3) | 300s | ~300s | Same |
| **Total Time** | **~600s** | **~1380-1680s** | **+130-180%** |

### Quality Improvements

| Metric | v1.0 | v2.0 | Improvement |
|--------|------|------|-------------|
| Sources per ticker | ~3-4 | 8+ | **+100%** |
| Confidence accuracy | Moderate | High | **Significant** |
| Research depth | Shallow | Deep | **Major** |
| Transparency | Low | High | **Major** |
| Audit trail | None | Complete | **Complete** |

---

## File Structure Changes

### v1.0 Structure
```
speculative-growth-investment-agent-v1.0/
├── openclaw-skills/
│   ├── investment-orchestrator/SKILL.md
│   ├── industry-researcher-template/SKILL.md
│   └── report-compiler/SKILL.md
├── speculative-growth-agent-prompts.md
└── quick-start-guide.md
```

### v2.0 Structure
```
speculative-growth-investment-agent-v2.0/
├── openclaw-skills/
│   ├── investment-orchestrator-v2/SKILL.md      # Updated
│   ├── industry-macro-researcher/SKILL.md       # New (Phase 1)
│   ├── industry-selection-analyst/SKILL.md      # New (Phase 1.5)
│   ├── ticker-deep-researcher-template/SKILL.md # New (Phase 2)
│   └── report-compiler-v2/SKILL.md              # Updated
├── speculative-growth-agent-prompts-v2.md       # Updated
├── quick-start-guide-v2.md                      # Updated
└── CHANGELOG-v2.0.md                            # New (this file)
```

---

## Known Issues & Limitations

### Current Limitations

1. **Execution Time:** v2.0 takes 2-3x longer than v1.0
   - Mitigation: Parallel execution where possible
   - Future: Async optimization

2. **Token Usage:** Verbose MD reports increase token consumption
   - Mitigation: Efficient prompting
   - Trade-off: Transparency vs cost

3. **Storage:** Larger output files (JSON + MD)
   - Mitigation: Compression
   - Typical size: 500KB-2MB per report

### Not Implemented (Future Versions)

- Real-time data feeds
- Machine learning confidence calibration
- Automated backtesting
- Multi-market simultaneous analysis

---

## Rollback Instructions

If v2.0 issues arise, rollback to v1.0:

```bash
# Backup v2.0
cp -r speculative-growth-investment-agent-v2.0 v2.0-backup

# Restore v1.0
cp -r speculative-growth-investment-agent-v1.0 v1.0-restored

# Update symlinks/config to point to v1.0
ln -sf v1.0-restored current
```

---

## Support

### Documentation
- Main docs: `speculative-growth-agent-prompts-v2.md`
- Quick start: `quick-start-guide-v2.md`
- This changelog: `CHANGELOG-v2.0.md`

### Troubleshooting

**Issue:** Phase 2 agents timeout frequently  
**Solution:** Increase `phase_2.timeout` to 900s

**Issue:** Confidence scores consistently low  
**Solution:** Check data source availability, verify API keys

**Issue:** DOCX conversion fails  
**Solution:** Install pandoc: `apt-get install pandoc`

---

## Credits

**v2.0 Development Team:**
- Architecture: Investment Research Team
- Agent Design: AI Research Division
- Documentation: Technical Writing Team

**Special Thanks:**
- v1.0 users for feedback
- Beta testers for validation
- OpenClaude community

---

## License

Same as v1.0 — see main documentation for details.

---

*End of CHANGELOG v2.0*
