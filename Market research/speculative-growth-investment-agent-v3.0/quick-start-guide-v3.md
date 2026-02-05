# OpenClaw v3.0 Quick Start Guide

Welcome to the OpenClaw v3.0 Quick Start Guide. This document provides a comprehensive overview of how to set up, configure, and run the Speculative Growth Investment Agent v3.0. This version introduces a more modular agent-based architecture, improved configuration management, and enhanced reporting capabilities.

---

## Table of Contents
1. [Prerequisites](#prerequisites)
2. [Installation](#installation)
3. [Configuration](#configuration)
    - [agent.yaml Structure](#agentyaml-structure)
    - [system.md Structure](#systemmd-structure)
    - [openclaw.yaml](#openclawyaml)
4. [Running the System](#running-the-system)
5. [Understanding Output](#understanding-output)
6. [Troubleshooting](#troubleshooting)
7. [Advanced Usage](#advanced-usage)

---

## Prerequisites

Before you begin, ensure you have the following installed and configured on your system:

### 1. Node.js and NPM
- **Version:** Node.js >= 18.0.0
- **NPM:** Comes bundled with Node.js. Ensure it is updated to the latest stable version.
- **Verification:** Run `node -v` and `npm -v` in your terminal.

### 2. API Keys
You will need active API keys for the following services:
- **Kimi (Moonshot AI):** Used for primary LLM reasoning and analysis.
- **Brave Search API:** Used for real-time web searching and data gathering.
- **Optional:** Other LLM providers if you plan to use fallback models.

### 3. MCP Servers
OpenClaw v3.0 relies on Model Context Protocol (MCP) servers for tool execution. Ensure you have the following MCP servers installed and accessible:
- **Google Search MCP:** For broader web search capabilities.
- **Fetch MCP:** For retrieving content from specific URLs.
- **FileSystem MCP:** For reading and writing local data files.
- **Sequential Thinking MCP:** For complex reasoning tasks.

### 4. Git
- Used for cloning the repository and managing version control.
- **Verification:** Run `git --version`.

---

## Installation

Follow these steps to get the system up and running:

### Step 1: Clone the Repository
```bash
git clone https://github.com/your-repo/openclaw-v3.git
cd openclaw-v3
```

### Step 2: Install Dependencies
```bash
npm install
```

### Step 3: Configure Environment Variables
Create a `.env` file in the root directory and add your API keys:
```env
KIMI_API_KEY=your_kimi_key_here
BRAVE_API_KEY=your_brave_key_here
```

### Step 4: Initialize MCP Servers
Ensure your MCP configuration file (`config/mcp-servers.yaml`) points to the correct executable paths for your installed MCP servers.

---

## Configuration

OpenClaw v3.0 uses a decentralized configuration approach where each agent has its own configuration and system prompt.

### agent.yaml Structure
Each agent directory (e.g., `agents/industry-macro-researcher/`) contains an `agent.yaml` file. This file defines the agent's identity and capabilities.

**Example `agent.yaml`:**
```yaml
name: "Industry Macro Researcher"
role: "Macroeconomic Analyst"
description: "Analyzes broad market trends and sector-specific tailwinds."
model: "kimi-latest"
temperature: 0.7
tools:
  - name: "brave_search"
    description: "Search the web for latest news"
  - name: "fetch_url"
    description: "Retrieve content from a specific webpage"
```

### system.md Structure
The `system.md` file contains the core instructions for the agent. It defines the agent's persona, goals, and constraints.

**Key Sections in `system.md`:**
- **Persona:** Who the agent is (e.g., "You are a senior investment analyst...").
- **Objectives:** What the agent is trying to achieve.
- **Methodology:** Step-by-step instructions on how to perform the analysis.
- **Output Format:** Specific requirements for the data the agent returns.

### openclaw.yaml
The global `config/openclaw.yaml` file orchestrates the entire system.

**Example `openclaw.yaml`:**
```yaml
version: "3.0"
project_name: "Speculative Growth Investment Research"
orchestrator:
  agent_path: "agents/investment-orchestrator"
workflow:
  - step: 1
    agent: "industry-macro-researcher"
    output: "data/macro_trends.json"
  - step: 2
    agent: "industry-selection-analyst"
    input: "data/macro_trends.json"
    output: "data/selected_industries.json"
  - step: 3
    agent: "ticker-deep-researcher"
    input: "data/selected_industries.json"
    output: "data/ticker_analysis.json"
  - step: 4
    agent: "report-compiler"
    input: "data/ticker_analysis.json"
    output: "reports/final_investment_report.md"
```

---

## Running the System

### Starting OpenClaw
To start the full research pipeline, run the following command from the root directory:
```bash
npm start
```

### Triggering Specific Research
You can trigger research for a specific sector or ticker by passing arguments:
```bash
npm run research -- --sector "Fintech"
npm run research -- --ticker "PLTR"
```

### Monitoring Progress
- **Console Logs:** The system provides real-time updates on which agent is active and what task it is performing.
- **Logs Directory:** Detailed execution logs are stored in the `logs/` folder.
- **Intermediate Data:** You can inspect intermediate JSON files in the `data/` folder to see the raw analysis from each step.

---

## Understanding Output

The system generates several types of output to cater to different needs.

### 1. Executive Report
Located in `reports/executive_summary.md`. This is a high-level overview designed for quick decision-making. It includes:
- Top investment recommendations.
- Key macro drivers.
- Risk assessment summary.

### 2. Detailed Report
Located in `reports/final_investment_report.md`. This is the full-length analysis containing:
- Deep dives into specific companies.
- Competitive landscape analysis.
- Financial metrics and projections.
- Detailed source citations.

### 3. JSON Data
Located in the `data/` directory. These files contain structured data that can be imported into other tools or used for further programmatic analysis.
- `macro_trends.json`
- `ticker_analysis.json`
- `risk_metrics.json`

---

## Troubleshooting

### Common Issues

**1. API Key Errors**
- **Symptom:** "Unauthorized" or "Invalid API Key" messages in logs.
- **Solution:** Check your `.env` file. Ensure there are no spaces around the `=` sign and that the keys are active.

**2. MCP Server Connection Failures**
- **Symptom:** Agent fails to execute a tool (e.g., "brave_search not found").
- **Solution:** Verify that the MCP servers are running. Check `config/mcp-servers.yaml` for correct paths. Try restarting the MCP host.

**3. Rate Limiting**
- **Symptom:** "429 Too Many Requests" errors.
- **Solution:** The system has built-in backoff logic, but if you hit limits frequently, consider upgrading your API tier or increasing the `delay` parameter in `openclaw.yaml`.

**4. Context Window Overflow**
- **Symptom:** "Token limit exceeded" errors.
- **Solution:** This usually happens during the `report-compiler` phase. Try reducing the number of tickers analyzed or refining the `system.md` to request more concise summaries.

**5. Missing Dependencies**
- **Symptom:** `Error: Cannot find module '...'`
- **Solution:** Run `npm install` again to ensure all packages are correctly installed.

---

## Advanced Usage

### Customizing Agents
You can create new agents by following the existing folder structure:
1. Create a new folder in `agents/`.
2. Add `agent.yaml` and `system.md`.
3. Register the new agent in `config/openclaw.yaml`.

### Modifying the Workflow
The workflow in `openclaw.yaml` is fully customizable. You can add parallel steps, conditional branching, or loops depending on your research needs.

### Integrating New Tools
To add a new tool to an agent:
1. Ensure the tool is provided by an MCP server.
2. Add the tool name to the `tools` list in the agent's `agent.yaml`.
3. Update the agent's `system.md` to explain when and how to use the new tool.

---

## Folder Structure Overview

```text
speculative-growth-investment-agent-v3.0/
├── agents/                         # Individual AI agents
│   ├── industry-macro-researcher/  # Analyzes macro trends
│   ├── industry-selection-analyst/ # Selects promising sectors
│   ├── investment-orchestrator/    # Manages the workflow
│   ├── report-compiler/            # Generates final reports
│   └── ticker-deep-researcher/     # Deep dive into companies
├── config/                         # Global configuration
│   ├── mcp-servers.yaml            # MCP server definitions
│   └── openclaw.yaml               # Workflow orchestration
├── data/                           # Intermediate JSON data
├── logs/                           # Execution logs
├── reports/                        # Final markdown reports
├── .env                            # API keys (not committed)
├── package.json                    # Node.js dependencies
└── quick-start-guide-v3.md         # This guide
```

---

## Support and Contribution

If you encounter any issues not covered in the troubleshooting section, please open an issue on the repository or contact the development team. We welcome contributions to improve the agents' reasoning and the overall system architecture.

---

## Disclaimer

*This tool is for informational purposes only. It does not constitute financial advice. Always perform your own due diligence before making any investment decisions.*

---

## Appendix: Agent Communication Protocol

In v3.0, agents communicate via structured JSON messages. When an agent completes its task, it must output a JSON object that follows the schema defined in its `system.md`. This ensures that the next agent in the pipeline can reliably parse and use the data.

### Example Handover Format:
```json
{
  "status": "success",
  "agent": "industry-macro-researcher",
  "timestamp": "2026-02-06T12:00:00Z",
  "data": {
    "top_sectors": ["Fintech", "AI Infrastructure"],
    "macro_summary": "..."
  }
}
```

---

## Appendix: System Requirements Detail

### Hardware
- **CPU:** Dual-core or better.
- **RAM:** 4GB minimum (8GB recommended for running multiple MCP servers).
- **Storage:** 500MB for installation and logs.

### Software
- **OS:** Windows 10/11, macOS, or Linux.
- **Shell:** Bash, PowerShell, or Zsh.

---

## Appendix: Version History

### v1.0
- Initial release with basic search and report generation.
- Single-agent architecture.

### v2.0
- Introduced multi-agent collaboration.
- Added Brave Search integration.
- Improved report formatting.

### v3.0 (Current)
- Full MCP integration.
- Modular agent structure with `agent.yaml` and `system.md`.
- Enhanced error handling and troubleshooting.
- Structured JSON handovers between agents.

---

## Final Notes

OpenClaw v3.0 is designed to be a robust platform for speculative growth research. By leveraging the power of specialized agents and the Model Context Protocol, it provides a level of depth and accuracy previously unavailable in automated research tools. Happy researching!

---
*End of Quick Start Guide*
