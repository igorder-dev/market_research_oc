# Migration Guide: V2 (Skill-based) → V3 (Dedicated Agents)

## Overview

This guide provides detailed instructions for migrating the OpenClaw Speculative Growth Investment Agent from the v2.0 Skill-based architecture to the v3.0 Dedicated Agents architecture. The v3.0 architecture introduces a cleaner separation between agent configuration and system prompts, granular control over model and thinking parameters, and explicit MCP server assignments.

### Architecture Comparison

| Aspect | V2 (Skill-based) | V3 (Dedicated Agents) |
|--------|------------------|----------------------|
| **File Structure** | Single `SKILL.md` per agent | `agent.yaml` + `system.md` per agent |
| **Configuration** | Embedded in prompts (YAML blocks) | Centralized `openclaw.yaml` + per-agent `agent.yaml` |
| **Model Assignment** | One model for all agents | Per-agent model selection |
| **Thinking Control** | Main agent only | Granular per-agent (low/medium/high) |
| **MCP Servers** | Shared/implicit | Explicit per-agent assignment |
| **Prompt Overhead** | 10KB+ (config included) | Clean system prompts only |
| **Cost Control** | Limited | Tiered by phase (low → medium → high) |
| **Testing** | Complex (full system) | Isolated per agent |
| **Retry** | Full prompt resent | Clean restart with state preservation |

---

## Key Changes

### 1. File Structure

In V2, each agent was defined by a single `SKILL.md` file that contained both the system prompt and the configuration in a YAML block. In V3, this is split into a dedicated directory for each agent, containing an `agent.yaml` for configuration and a `system.md` for the system prompt.

**V2 Structure:**
```
Market research/speculative-growth-investment-agent-v2.0/
├── investment-orchestrator-v2/
│   └── SKILL.md
├── industry-macro-researcher/
│   └── SKILL.md
├── industry-selection-analyst/
│   └── SKILL.md
├── ticker-deep-researcher-template/
│   └── SKILL.md
└── report-compiler-v2/
    └── SKILL.md
```

**V3 Structure:**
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
│   │       └── ...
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
└── ...
```

### 2. Configuration Split

The most significant change is the removal of YAML configuration blocks from the system prompts.

- **V2**: Configuration was inside `SKILL.md` within `---yaml ... ---` blocks.
- **V3**: Configuration is moved to `agent.yaml`. The `system.md` file now contains *only* the instructions for the agent (the "Role", "Methodology", "Output Format", etc.).

This split reduces prompt overhead, prevents the model from hallucinating configuration changes, and allows for easier programmatic updates to agent settings.

### 3. Model & Thinking Assignment

V3 allows you to specify different models and thinking levels for each agent. This is crucial for cost and performance optimization.

- **Orchestrator**: Uses `thinking: low` as it primarily coordinates other agents.
- **Macro Researcher**: Uses `thinking: medium` for sector analysis.
- **Selection Analyst**: Uses `thinking: high` for complex scoring logic.
- **Deep Researcher**: Uses `thinking: high` for deep financial analysis and Devil's Advocate validation.
- **Report Compiler**: Uses `thinking: medium` for formatting and compilation.

### 4. MCP Server Assignment

In V3, MCP servers are explicitly assigned to agents in their `agent.yaml`. This improves security by limiting which tools each agent can access.

- **Macro Researcher**: Accesses `brave-search`, `fetch`, and `memory`.
- **Deep Researcher**: Accesses `brave-search`, `fetch`, `memory`, and `sequentialthinking`.
- **Report Compiler**: Accesses `filesystem` for saving reports.

---

## Migration Steps

### Step 1: Backup V2

Before starting the migration, ensure you have a full backup of your V2 environment.
```bash
cp -r "Market research/speculative-growth-investment-agent-v2.0" "Market research/speculative-growth-investment-agent-v2.0-backup"
```

### Step 2: Create V3 Structure

Create the new directory structure as defined in the "Key Changes" section.
```bash
mkdir -p "Market research/speculative-growth-investment-agent-v3.0/agents/investment-orchestrator"
mkdir -p "Market research/speculative-growth-investment-agent-v3.0/agents/industry-macro-researcher/sectors"
mkdir -p "Market research/speculative-growth-investment-agent-v3.0/agents/industry-selection-analyst"
mkdir -p "Market research/speculative-growth-investment-agent-v3.0/agents/ticker-deep-researcher"
mkdir -p "Market research/speculative-growth-investment-agent-v3.0/agents/report-compiler"
mkdir -p "Market research/speculative-growth-investment-agent-v3.0/config"
```

### Step 3: Convert Agents

For each agent, follow these detailed sub-steps:

1.  **Create `agent.yaml`**: 
    - Use the templates provided in the `DEDICATED_AGENTS_SETUP_GUIDE.md`.
    - Carefully select the `thinking` level. Remember: `low` for orchestrator, `medium` for macro/compiler, `high` for selection/deep research.
    - Define `mcpServers` explicitly. Do not include servers the agent doesn't need.
    - Set `permissions` strictly. For example, the `industry-selection-analyst` does not need `webAccess`.

2.  **Create `system.md`**:
    - Open the V2 `SKILL.md`.
    - Copy the content *outside* the YAML configuration blocks.
    - Remove any frontmatter (e.g., `---name: ... ---`).
    - **Preserve Russian Language**: This is a critical requirement. Ensure all headers (e.g., `## Роль`, `## Методология`) and instructional text remain in Russian.
    - **Clean Up Formatting**: Ensure the markdown is clean and follows the V3 standard (no embedded YAML).
    - Save as `system.md` in the agent's directory.

3.  **Handle Sector Contexts (Macro Researcher only)**:
    - The V2 Macro Researcher had sector information embedded in its prompt.
    - In V3, this is moved to `agents/industry-macro-researcher/sectors/*.md`.
    - Create these files and ensure they are referenced in the `contextFiles` section of the Macro Researcher's `agent.yaml`.

### Step 4: Update Configuration

1.  **Centralized `openclaw.yaml`**: 
    - Create `config/openclaw.yaml`.
    - Register all 5 agents.
    - Use environment variable placeholders for API keys (e.g., `${KIMI_API_KEY}`). This ensures security and portability.
    - Configure the `gateway` settings (host, port, token).
    - Set global `defaults` for model, thinking, and timeout.

2.  **MCP Servers**: 
    - Create `config/mcp-servers.yaml`.
    - Configure the required servers:
        - `brave-search`: Requires an API key.
        - `fetch`: Standard stdio server.
        - `memory`: Standard stdio server.
        - `filesystem`: Requires a workspace path.
        - `sequentialthinking`: Standard stdio server.
    - Ensure the `command` and `args` are correct for your environment (usually `npx -y ...`).

3.  **Environment Variables**: 
    - Create `config/.env.template`.
    - List all required keys: `OPENCLAW_TOKEN`, `KIMI_API_KEY`, `BRAVE_API_KEY`, etc.
    - Provide links in comments to where users can obtain these keys.

### Step 5: Test and Validate

1.  **Syntax Check**:
    - Use `yq` to validate all YAML files: `yq eval . config/openclaw.yaml`.
    - Ensure no YAML blocks remain in `system.md` files: `grep "---yaml" agents/*/system.md`.

2.  **Isolated Agent Testing**:
    - If your environment supports it, test agents individually before running the full orchestrator.
    - Verify that the Macro Researcher can fetch data using Brave Search.
    - Verify that the Deep Researcher can perform calculations using the `exec` tool.

3.  **Full System Integration**:
    - Run the `investment-orchestrator`.
    - Monitor the logs to ensure sub-agents are spawned correctly.
    - Verify that Phase 1 reports are saved to the expected directory.
    - Verify that Phase 2 deep research only targets the industries selected in Phase 1.5.

---

## Configuration Mapping

### Agent Configuration Mapping

| V2 Property (in SKILL.md) | V3 Property (in agent.yaml) | Notes |
|---------------------------|-----------------------------|-------|
| `name` | `name` | Identical |
| `description` | `description` | Identical |
| `model` | `model.model` | Now nested under `model` |
| `provider` | `model.provider` | Now nested under `model` |
| `thinking` | `thinking` | Values: `low`, `medium`, `high` |
| `tools` | `tools` | List of tool names |
| `mcp_servers` | `mcpServers` | List of server names |
| `permissions` | `permissions` | Boolean flags for fs, web, etc. |
| `timeout` | `timeouts.default` | Now nested under `timeouts` |
| `max_tokens` | `model.maxTokens` | Now nested under `model` |

### Global Configuration Mapping

| V2 Concept | V3 Location | Description |
|------------|-------------|-------------|
| API Keys | `config/.env` | Loaded via `openclaw.yaml` placeholders |
| Agent Registry | `config/openclaw.yaml` | Central list of all available agents |
| MCP Server Definitions | `config/mcp-servers.yaml` | Definitions of how to run MCP servers |
| Default Model | `config/openclaw.yaml` | `defaults.model` used if agent doesn't specify |
| Logging Config | `config/openclaw.yaml` | `logging` section for levels and paths |

---

## Best Practices for V3

### 1. Principle of Least Privilege
Only grant agents the permissions and tools they absolutely need. For example, the `report-compiler` needs `fileSystem` access but not `webAccess`. The `investment-orchestrator` needs `sessions_spawn` but not `codeExecution`.

### 2. Granular Thinking Levels
Use `thinking: high` sparingly. It is powerful but increases latency and cost. Reserve it for agents performing complex reasoning, like the `industry-selection-analyst` and `ticker-deep-researcher`.

### 3. Environment Variable Security
Never hardcode API keys in `openclaw.yaml` or `agent.yaml`. Always use the `${VAR_NAME}` syntax and define the values in a `.env` file that is excluded from version control.

### 4. System Prompt Modularity
Keep `system.md` files focused on instructions. If you find yourself adding configuration-like data (e.g., a list of URLs or company names), consider moving that to a context file in the `sectors/` directory or similar.

### 5. Regular MCP Updates
MCP servers are frequently updated. Periodically check for new versions of `@modelcontextprotocol/server-*` packages to benefit from bug fixes and new features.

---

## Post-Migration Checklist

- [ ] All 5 agent directories created with `agent.yaml` and `system.md`.
- [ ] `config/openclaw.yaml` contains all 5 agent registrations.
- [ ] `config/mcp-servers.yaml` defines all required servers.
- [ ] `config/.env.template` lists all required API keys.
- [ ] All `system.md` files are free of YAML configuration blocks.
- [ ] Russian language instructions are intact in all `system.md` files.
- [ ] Macro Researcher has 6 sector context files in `sectors/`.
- [ ] Deep Researcher has `exec` tool and `codeExecution: true`.
- [ ] Report Compiler has `filesystem` MCP and `fileSystem: true`.
- [ ] All YAML files pass syntax validation.
- [ ] Initial test run of the orchestrator completes Phase 1 successfully.

---

## Troubleshooting

### Common Issues

**1. Agent fails to spawn**
- **Cause**: Agent not registered in `config/openclaw.yaml` or path to `system.md` is incorrect.
- **Solution**: Verify the `agents` section in `openclaw.yaml`. Ensure `systemPrompt: file://agents/.../system.md` points to the correct relative path from the root. Check for typos in agent names.

**2. MCP Tool not found**
- **Cause**: MCP server not defined in `config/mcp-servers.yaml` or not assigned to the agent in `agent.yaml`.
- **Solution**: Check both YAML files. Ensure the server name matches exactly. Verify that the MCP server is actually installed and accessible via the `command` specified.

**3. Model thinking level ignored**
- **Cause**: Provider does not support the specified thinking level or the model ID is incorrect.
- **Solution**: Ensure you are using a compatible model (e.g., `kimi-k2.5`) and the provider configuration in `openclaw.yaml` is correct. Check the provider's documentation for supported thinking levels.

**4. Russian output missing**
- **Cause**: System prompt was accidentally translated or truncated during migration.
- **Solution**: Re-copy the Russian sections from the original V2 `SKILL.md`. Ensure the model is instructed to respond in Russian in the `system.md`.

**5. Financial calculations failing**
- **Cause**: `exec` tool or `codeExecution` permission missing for the Deep Researcher.
- **Solution**: Add `exec` to `tools` and set `codeExecution: true` in `agents/ticker-deep-researcher/agent.yaml`. Ensure the environment has the necessary runtimes (e.g., Python or Node.js) for the `exec` tool.

**6. File system access denied**
- **Cause**: `fileSystem` permission set to `false` or MCP `filesystem` server not configured with the correct workspace path.
- **Solution**: Set `fileSystem: true` in the agent's `agent.yaml`. Check `config/mcp-servers.yaml` to ensure the `filesystem` server has access to the required directories.

**7. Timeout errors during deep research**
- **Cause**: The default timeout is too short for complex research tasks.
- **Solution**: Increase the `timeouts.default` and `timeouts.longRunning` values in `agents/ticker-deep-researcher/agent.yaml`.

**8. API Key not found**
- **Cause**: Environment variable not set or placeholder name mismatch.
- **Solution**: Ensure the `.env` file is loaded and the variable names match those used in `openclaw.yaml`.


---

## Rollback Instructions

If the V3 migration encounters critical issues that cannot be resolved quickly, follow these steps to rollback to V2:

1.  **Restore Backup**: Replace the V3 directory with the V2 backup created in Step 1.
    ```bash
    rm -rf "Market research/speculative-growth-investment-agent-v3.0"
    cp -r "Market research/speculative-growth-investment-agent-v2.0-backup" "Market research/speculative-growth-investment-agent-v2.0"
    ```
2.  **Environment Variables**: Revert any changes made to your global `.env` file if they conflict with V2 requirements.
3.  **MCP Servers**: If you updated your MCP server installations, ensure they are still compatible with the V2 `SKILL.md` configurations.
4.  **Verify**: Run a V2 test session to ensure the system is back to its original state.

---

## Detailed Methodology Preservation

It is critical that the following methodologies from V2 are preserved in the V3 `system.md` files:

### 1. Devil's Advocate (Deep Researcher)
The Deep Researcher *must* perform a "Devil's Advocate" analysis. This involves:
- Identifying the strongest bear case for the stock.
- Challenging the bull case assumptions.
- Checking for market efficiency (why is this stock "undervalued"?).
- Listing potential "black swan" events for the specific ticker.

### 2. Confidence Gating
Both the Macro Researcher and Deep Researcher use confidence gating:
- **Macro**: Minimum 70% confidence.
- **Deep**: Minimum 80% confidence.
- If confidence is below the threshold, the agent *must* perform another iteration of research (up to 3 times).
- Confidence can never exceed 95% to maintain analytical humility.

### 3. Source Requirements
- **Macro Research**: Minimum 5 distinct sources.
- **Deep Research**: Minimum 8 distinct sources.
- Sources must be listed in a table at the end of the report.

### 4. Russian Language Output
All final reports and internal reasoning (where specified) must be in Russian. The orchestrator coordinates in Russian, and all sub-agents produce Russian MD reports.

### 5. Dual Report Generation
The Report Compiler must produce:
1.  **Executive Report**: 2-page summary with key recommendations.
2.  **Detailed Report**: 40-60 page comprehensive research trail including all agent outputs verbatim.

---

## Conclusion

The migration to V3.0 Dedicated Agents architecture provides a robust, scalable, and cost-effective foundation for the OpenClaw Investment Agent. By following this guide, you ensure that the high-quality research and rigorous validation processes of V2 are maintained while benefiting from the modern architecture of V3.

For further assistance, refer to the `DEDICATED_AGENTS_SETUP_GUIDE.md` or contact the development team.

---
*End of Migration Guide*
