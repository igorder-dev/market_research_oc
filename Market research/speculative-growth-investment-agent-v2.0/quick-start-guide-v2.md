# Quick Start Guide v2.0 — OpenClaw Speculative Growth Investment Agent

## 🚀 Getting Started in 5 Minutes

This guide will help you set up and run the OpenClaw v2.0 agents for speculative growth investment research.

---

## Prerequisites

### Required API Keys

You'll need the following API keys:

| Service | Purpose | Get Key At |
|---------|---------|------------|
| **Alpha Vantage** | Stock prices, technicals | [alphavantage.co/support/#api-key](https://www.alphavantage.co/support/#api-key) |
| **Perplexity** | Deep research, news | [perplexity.ai/settings/api](https://www.perplexity.ai/settings/api) |
| **Financial Datasets** | SEC filings | [financialdatasets.ai](https://financialdatasets.ai) |

### System Requirements

- **OpenClaude** or compatible AI system
- **MCP Servers** configured (see below)
- **Disk Space:** ~10MB for agents + output storage
- **Time:** 25-30 minutes per full research cycle

---

## Installation

### Step 1: Download v2.0 Package

```bash
# Download and extract
curl -O speculative-growth-agent-v2.0.zip
unzip speculative-growth-agent-v2.0.zip
cd speculative-growth-investment-agent-v2.0
```

### Step 2: Configure MCP Servers

Add to your MCP configuration:

```json
{
  "mcpServers": {
    "alpha_vantage": {
      "command": "npx",
      "args": ["-y", "@anthropics/mcp-alpha-vantage"],
      "env": {
        "ALPHA_VANTAGE_API_KEY": "your_key_here"
      }
    },
    "perplexity": {
      "command": "npx",
      "args": ["-y", "@anthropics/mcp-perplexity"],
      "env": {
        "PERPLEXITY_API_KEY": "your_key_here"
      }
    },
    "financial_datasets": {
      "command": "npx",
      "args": ["-y", "@anthropics/mcp-financial-datasets"],
      "env": {
        "FINANCIAL_DATASETS_API_KEY": "your_key_here"
      }
    }
  }
}
```

### Step 3: Deploy Agent Skills

Copy SKILL.md files to your OpenClaude skills directory:

```bash
# Create skills directory
mkdir -p ~/.openclaude/skills

# Copy all v2.0 skills
cp -r openclaw-skills/investment-orchestrator-v2 ~/.openclaude/skills/
cp -r openclaw-skills/industry-macro-researcher ~/.openclaude/skills/
cp -r openclaw-skills/industry-selection-analyst ~/.openclaude/skills/
cp -r openclaw-skills/ticker-deep-researcher-template ~/.openclaude/skills/
cp -r openclaw-skills/report-compiler-v2 ~/.openclaude/skills/
```

---

## Folder Structure

After installation, your structure should look like:

```
speculative-growth-investment-agent-v2.0/
├── openclaw-skills/
│   ├── investment-orchestrator-v2/
│   │   └── SKILL.md          # Main coordinator (602 lines)
│   ├── industry-macro-researcher/
│   │   └── SKILL.md          # Phase 1 agents (589 lines)
│   ├── industry-selection-analyst/
│   │   └── SKILL.md          # Phase 1.5 selector (598 lines)
│   ├── ticker-deep-researcher-template/
│   │   └── SKILL.md          # Phase 2 agents (979 lines)
│   └── report-compiler-v2/
│       └── SKILL.md          # Report generator (853 lines)
├── speculative-growth-agent-prompts-v2.md  # Full documentation
├── quick-start-guide-v2.md                 # This file
└── CHANGELOG-v2.0.md                       # Version changes
```

---

## Running a Research Cycle

### Basic Usage

**Simple command:**
```
Проведи исследование рынка US
```

**With parameters:**
```
Проведи исследование рынка US с горизонтом 6 месяцев и минимальным confidence 85%
```

### Two-Phase Workflow Explained

**Phase 1: Industry Macro Research (6 agents)**
- All 6 industry researchers run in parallel
- Each produces macro analysis + verbose MD report
- Time: ~5 minutes

**Phase 1.5: Industry Selection (1 agent)**
- Selection analyst evaluates all 6 reports
- Selects top 3-4 industries
- Time: ~3 minutes

**Phase 2: Deep Ticker Research (3-4 agents)**
- Deep researchers analyze only selected industries
- Each ticker gets 8+ sources, detailed analysis
- Time: ~10-15 minutes

**Phase 3: Report Compilation (1 agent)**
- Generates Executive Report (2 pages)
- Generates Detailed Report (40-60 pages)
- Converts to HTML + DOCX
- Time: ~5 minutes

**Total Time:** 25-30 minutes

---

## Understanding the Output

### Files Generated

After a research cycle completes, you'll find:

```
output/
├── executive-summary.html      # 2-page quick reference
├── executive-summary.docx      # Word version
├── detailed-research.html      # 40-60 page full report
├── detailed-research.docx      # Word version
├── data-export.json            # Structured data
└── charts/
    ├── confidence-distribution.png
    ├── sector-allocation.png
    └── risk-return-scatter.png
```

### Executive Report Contents

**Page 1:**
- Market snapshot (market, horizon, strategy)
- Top 5 recommendations table
- Key catalysts (next 60 days)

**Page 2:**
- Quick risk matrix
- Entry/exit points for each ticker
- Portfolio construction guidelines

### Detailed Report Contents

- Executive summary
- Methodology overview
- **ALL Phase 1 reports (verbatim)** — full transparency
- Industry selection rationale with scoring
- **ALL Phase 2 reports (verbatim)** — full transparency
- Aggregated risk analysis
- Data tables appendix
- Source citations

---

## Configuration Options

### Adjusting Confidence Thresholds

**Default thresholds:**
- Phase 1 (Macro): 70%
- Phase 2 (Ticker): 80%

**To increase quality:**
```
Проведи исследование с confidence threshold 85% для тикеров
```

### Selecting Specific Industries

**Bypass Phase 1.5 (manual selection):**
```
Исследуй только Technology и Healthcare
```

**Exclude specific sectors:**
```
Проведи исследование исключая Energy и Industrial
```

### Customizing Output

**Generate only executive report:**
```
Сгенерируй только краткий отчет
```

**Change market:**
```
Проведи исследование рынка EU
```

---

## Example Commands

### Basic Research

```
# US market, default settings
Проведи исследование рынка US

# EU market
Проведи исследование рынка EU

# 6-month horizon
Проведи исследование с горизонтом 6 месяцев
```

### Advanced Research

```
# High confidence requirement
Проведи исследование с минимальным confidence 85%

# Specific sectors only
Исследуй только Technology, Healthcare и Fintech

# Extended analysis
Проведи глубокое исследование с максимальными источниками
```

### Status & Monitoring

```
# Check research status
Покажи статус исследования

# View progress
На какой фазе текущее исследование?

# List active agents
Какие агенты сейчас работают?
```

---

## Troubleshooting

### Common Issues

#### Issue: "API Key not found"
**Solution:**
```bash
# Check MCP config
cat ~/.openclaude/mcp-config.json

# Verify env vars
echo $ALPHA_VANTAGE_API_KEY
echo $PERPLEXITY_API_KEY
```

#### Issue: "Agent timeout"
**Solution:**
- Phase 2 agents may need more time
- Normal timeout: 600 seconds (10 minutes)
- For slow connections: Increase to 900 seconds

#### Issue: "Low confidence scores"
**Solution:**
- Check data source availability
- Verify API rate limits not exceeded
- Try different market or sectors

#### Issue: "DOCX conversion fails"
**Solution:**
```bash
# Install pandoc
sudo apt-get install pandoc

# Or use alternative
libreoffice --headless --convert-to docx report.html
```

### Performance Optimization

**Slow research? Try:**
1. Reduce `max_iterations` from 3 to 2
2. Increase parallel agent limit
3. Use faster MCP servers
4. Pre-warm API connections

**High token usage?**
1. Disable verbose MD reports (not recommended)
2. Reduce `min_sources` slightly
3. Use shorter analysis horizons

---

## Key Differences from v1.0

| Feature | v1.0 | v2.0 |
|---------|------|------|
| **Workflow** | Single phase | Two-phase (macro → deep) |
| **Agents** | 6 + orchestrator | 6 + 1 + 3-4 + orchestrator |
| **Output** | JSON only | JSON + verbose MD |
| **Reports** | Single combined | Executive + Detailed |
| **Sources** | Not specified | 5 (macro) / 8 (ticker) |
| **Time** | ~10 minutes | ~25-30 minutes |
| **Quality** | Good | Excellent |

---

## Best Practices

### 1. Start with Default Settings

Don't change thresholds until you understand the system:
```
Проведи исследование рынка US  # Use defaults
```

### 2. Review Verbose Reports

Always check the detailed MD reports for:
- Data source quality
- Calculation logic
- Devil's Advocate analysis

### 3. Validate Key Assumptions

For high-confidence tickers, verify:
- Earnings dates
- Catalyst timelines
- Stop-loss levels

### 4. Use Both Reports

- **Executive:** Quick decisions, sharing with team
- **Detailed:** Due diligence, compliance, audit

### 5. Monitor API Usage

Track your API consumption:
- Alpha Vantage: 5 calls/minute (free tier)
- Perplexity: Usage-based pricing
- Financial Datasets: Rate limited

---

## Advanced Usage

### Custom Screening Criteria

Modify screening parameters:
```yaml
# In agent configuration
screening_criteria:
  revenue_growth_yoy:
    min: 20  # Was 15
  peg_ratio:
    max: 1.2  # Was 1.5
```

### Custom Scoring Weights

Adjust confidence formula:
```yaml
confidence_weights:
  fundamental_strength: 0.30  # Was 0.25
  growth_trajectory: 0.20
  valuation_attractiveness: 0.15
```

### Integration with External Systems

**Export to Excel:**
```bash
# Convert JSON to CSV
python scripts/json_to_csv.py data-export.json
```

**Import to Portfolio Manager:**
```python
import json
with open('data-export.json') as f:
    data = json.load(f)
    # Process recommendations
```

---

## Support & Resources

### Documentation

- **Full Documentation:** `speculative-growth-agent-prompts-v2.md`
- **This Guide:** `quick-start-guide-v2.md`
- **Changelog:** `CHANGELOG-v2.0.md`

### Getting Help

1. Check this guide first
2. Review the detailed documentation
3. Check CHANGELOG for known issues
4. Consult agent SKILL.md files for specifics

### Contributing

To suggest improvements:
1. Document the issue/enhancement
2. Test with current version
3. Submit detailed feedback

---

## Next Steps

### For New Users

1. ✅ Set up API keys
2. ✅ Deploy agent skills
3. ✅ Run first research cycle
4. ✅ Review both reports
5. ✅ Adjust settings as needed

### For v1.0 Users

1. Review [Migration Guide](CHANGELOG-v2.0.md#migration-guide)
2. Update agent files
3. Test with familiar settings
4. Compare v1.0 vs v2.0 outputs
5. Gradually adopt new features

---

## Summary

**OpenClaw v2.0** delivers:
- ✅ **Higher quality** research with deep analysis
- ✅ **Full transparency** via verbose MD reports
- ✅ **Better resource allocation** via two-phase workflow
- ✅ **Dual outputs** for different use cases
- ✅ **Automated Word generation**

**Trade-offs:**
- ⏱️ Longer execution time (25-30 min vs 10 min)
- 💰 Higher token usage
- 📁 Larger output files

**Recommendation:** Use v2.0 for important decisions; v1.0 for quick scans.

---

*Quick Start Guide v2.0 — February 2026*
