# External Integrations

## Overview

The AI agent system integrates with external services via **Model Context Protocol (MCP) servers**. These provide data fetching, memory persistence, and specialized capabilities to the agent network.

---

## Financial Data APIs

### Alpha Vantage
| Attribute | Value |
|-----------|-------|
| **Purpose** | Stock prices, technicals, fundamentals |
| **MCP Package** | `@anthropics/mcp-alpha-vantage` |
| **Environment Variable** | `ALPHA_VANTAGE_API_KEY` |
| **Rate Limit** | 5 calls/minute (free tier) |
| **Evidence** | `quick-start-guide-v2.md:17`, `DEDICATED_AGENTS_SETUP_GUIDE.md:109-114` |

### Financial Datasets
| Attribute | Value |
|-----------|-------|
| **Purpose** | SEC filings, financial statements |
| **MCP Package** | `@anthropics/mcp-financial-datasets` |
| **Environment Variable** | `FINANCIAL_DATASETS_API_KEY` |
| **Evidence** | `quick-start-guide-v2.md:19` |

---

## Research & Search APIs

### Perplexity
| Attribute | Value |
|-----------|-------|
| **Purpose** | Deep research, news aggregation |
| **MCP Package** | `@anthropics/mcp-perplexity` |
| **Environment Variable** | `PERPLEXITY_API_KEY` |
| **Pricing** | Usage-based |
| **Evidence** | `quick-start-guide-v2.md:18` |

### Brave Search
| Attribute | Value |
|-----------|-------|
| **Purpose** | Web search with high relevance |
| **Type** | HTTP MCP |
| **URL** | `https://api.search.brave.com/mcp` |
| **Environment Variable** | `BRAVE_API_KEY` |
| **Evidence** | `DEDICATED_AGENTS_SETUP_GUIDE.md:97-102`, `173-177` |

---

## MCP Reference Servers

### Fetch
| Attribute | Value |
|-----------|-------|
| **Purpose** | URL content extraction |
| **MCP Package** | `@modelcontextprotocol/server-fetch` |
| **Type** | Built-in/stdio |
| **Evidence** | `DEDICATED_AGENTS_SETUP_GUIDE.md:103-107`, `179-181` |

### Memory
| Attribute | Value |
|-----------|-------|
| **Purpose** | Knowledge graph for persistent memory |
| **MCP Package** | `@modelcontextprotocol/server-memory` |
| **Type** | stdio |
| **Environment Variable** | `MCP_MEMORY_PATH` |
| **Evidence** | `DEDICATED_AGENTS_SETUP_GUIDE.md:118-122`, `183-185` |

### Filesystem
| Attribute | Value |
|-----------|-------|
| **Purpose** | Secure file operations |
| **MCP Package** | `@modelcontextprotocol/server-filesystem` |
| **Type** | stdio |
| **Evidence** | `DEDICATED_AGENTS_SETUP_GUIDE.md:123-127`, `187-190` |

### Sequential Thinking
| Attribute | Value |
|-----------|-------|
| **Purpose** | Complex multi-step reasoning |
| **MCP Package** | `@modelcontextprotocol/server-sequentialthinking` |
| **Type** | stdio |
| **Evidence** | `DEDICATED_AGENTS_SETUP_GUIDE.md:131-135`, `192-194` |

### SQLite (Archived)
| Attribute | Value |
|-----------|-------|
| **Purpose** | Local database for ticker data |
| **Source** | `github.com/modelcontextprotocol/servers-archived` |
| **Status** | Archived but functional |
| **Evidence** | `DEDICATED_AGENTS_SETUP_GUIDE.md:137-141` |

---

## AI Model Providers

### Moonshot (Kimi)
| Attribute | Value |
|-----------|-------|
| **Purpose** | Primary LLM provider |
| **Base URL** | `https://api.moonshot.cn` |
| **Model** | `kimi-k2.5` (262K context) |
| **Environment Variable** | `KIMI_API_KEY` |
| **Evidence** | `DEDICATED_AGENTS_SETUP_GUIDE.md:307-315` |

### OpenAI
| Attribute | Value |
|-----------|-------|
| **Purpose** | Alternative LLM provider |
| **Model** | `gpt-4o` (128K context) |
| **Environment Variable** | `OPENAI_API_KEY` |
| **Evidence** | `DEDICATED_AGENTS_SETUP_GUIDE.md:317-321` |

---

## Platform Services

### OpenClaw Gateway
| Attribute | Value |
|-----------|-------|
| **Purpose** | Agent orchestration hub |
| **Port** | 8080 (default) |
| **Environment Variable** | `OPENCLAW_TOKEN` |
| **Evidence** | `DEDICATED_AGENTS_SETUP_GUIDE.md:299-305` |

### ClawHub
| Attribute | Value |
|-----------|-------|
| **Purpose** | Skill package registry |
| **CLI** | `clawhub` (npm global) |
| **Evidence** | `DEDICATED_AGENTS_SETUP_GUIDE.md:661-679` |

### mcporter
| Attribute | Value |
|-----------|-------|
| **Purpose** | MCP server daemon management |
| **CLI** | `mcporter` (npm global) |
| **Port** | 3001 (daemon) |
| **Evidence** | `DEDICATED_AGENTS_SETUP_GUIDE.md:146-166` |

---

## Environment Variables Summary

```bash
# OpenClaw
OPENCLAW_TOKEN=<token>

# AI Providers
KIMI_API_KEY=sk-<key>
OPENAI_API_KEY=sk-<key>

# Search & Data
BRAVE_API_KEY=BS-<key>
PERPLEXITY_API_KEY=<key>
ALPHA_VANTAGE_API_KEY=<key>
FINANCIAL_DATASETS_API_KEY=<key>

# MCP
MCP_MEMORY_PATH=~/.openclaw/mcp-memory.json
```

Evidence: `DEDICATED_AGENTS_SETUP_GUIDE.md:429-443`

---

## Integration Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    OPENCLAW GATEWAY                          │
│                    (Port 8080)                              │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌───────────────┐    ┌───────────────┐    ┌────────────┐  │
│  │ Agent Skills  │───▶│ MCP Daemon    │───▶│ External   │  │
│  │ (SKILL.md)    │    │ (mcporter)    │    │ APIs       │  │
│  └───────────────┘    └───────────────┘    └────────────┘  │
│                                                             │
│  MCP Servers:                                               │
│  ├── brave-search (HTTP)                                   │
│  ├── fetch (stdio)                                         │
│  ├── memory (stdio)                                        │
│  ├── filesystem (stdio)                                    │
│  ├── sequentialthinking (stdio)                            │
│  ├── alpha_vantage (stdio)                                 │
│  ├── perplexity (stdio)                                    │
│  └── financial_datasets (stdio)                            │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

Evidence: `DEDICATED_AGENTS_SETUP_GUIDE.md:25-75`
