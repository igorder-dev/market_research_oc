# 🎯 Полный гайд: Настройка Dedicated Agents для Investment Research

> **Для:** Игорядзе  
> **Цель:** Миграция с Skill-based на Dedicated Agents архитектуру  
> **Особенности:** Разные модели и уровни размышлений per agent

---

## 📋 Содержание

1. [Архитектура целевой системы](#1-архитектура-целевой-системы)
2. [MCP Серверы для финансов](#2-mcp-серверы-для-финансов)
3. [Структура агентов](#3-структура-агентов)
4. [OpenClaw конфигурация](#4-openclaw-конфигурация)
5. [System Prompts](#5-system-prompts)
6. [Skills setup](#6-skills-setup)
7. [Deployment](#7-deployment)

---

## 1. Архитектура целевой системы

### 1.1 Визуальная схема

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         INVESTMENT RESEARCH PLATFORM                        │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  ORCHESTRATOR AGENT                                                 │   │
│  │  ├── Model: kimi-coding/k2p5 (fast)                                  │   │
│  │  ├── Thinking: low (coordination only)                               │   │
│  │  └── Tools: sessions_spawn, cron, memory_search                      │   │
│  └────────────────────────┬────────────────────────────────────────────┘   │
│                           │ spawn with config                               │
│           ┌───────────────┼───────────────┬───────────────┐                │
│           ▼               ▼               ▼               ▼                │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌──────────────┐      │
│  │ Tech-AI      │ │ Healthcare   │ │ Energy       │ │ Fintech      │      │
│  │ Macro Agent  │ │ Macro Agent  │ │ Macro Agent  │ │ Macro Agent  │      │
│  ├──────────────┤ ├──────────────┤ ├──────────────┤ ├──────────────┤      │
│  │ Model: k2p5  │ │ Model: k2p5  │ │ Model: k2p5  │ │ Model: k2p5  │      │
│  │ Think: med   │ │ Think: med   │ │ Think: med   │ │ Think: med   │      │
│  │ MCP: brave,  │ │ MCP: brave,  │ │ MCP: brave,  │ │ MCP: brave,  │      │
│  │ fetch, mem   │ │ fetch, mem   │ │ fetch, mem   │ │ fetch, mem   │      │
│  └──────────────┘ └──────────────┘ └──────────────┘ └──────────────┘      │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  SELECTION AGENT                                                    │   │
│  │  ├── Model: kimi-coding/k2p5                                        │   │
│  │  └── Thinking: high (complex scoring)                               │   │
│  └────────────────────────┬────────────────────────────────────────────┘   │
│                           │                                                │
│           ┌───────────────┼───────────────┐                                │
│           ▼               ▼               ▼                                │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐                       │
│  │ Deep Research│ │ Deep Research│ │ Deep Research│                       │
│  │ Agent #1     │ │ Agent #2     │ │ Agent #3     │                       │
│  ├──────────────┤ ├──────────────┤ ├──────────────┤                       │
│  │ Model: k2p5  │ │ Model: k2p5  │ │ Model: k2p5  │                       │
│  │ Think: high  │ │ Think: high  │ │ Think: high  │                       │
│  │ MCP: all +   │ │ MCP: all +   │ │ MCP: all +   │                       │
│  │ calculator   │ │ calculator   │ │ calculator   │                       │
│  └──────────────┘ └──────────────┘ └──────────────┘                       │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  COMPILER AGENT                                                     │   │
│  │  ├── Model: kimi-coding/k2p5                                        │   │
│  │  ├── Thinking: medium                                               │   │
│  │  └── Tools: file write, docx generation                             │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 1.2 Преимущества архитектуры

| Аспект | Skill-based | Dedicated Agents |
|--------|-------------|------------------|
| **Модели** | Одна на всех | Per-agent выбор |
| **Thinking** | Только у main | Granular control |
| **Prompts** | 10KB+ в истории | Clean system prompt |
| **Cost control** | ❌ | ✅ Tiered by phase |
| **Testing** | Сложно | Изолированно |
| **Retry** | Промпт перепосылается | Чистый перезапуск |

---

## 2. MCP Серверы для финансов

### 2.1 Рекомендуемые MCP серверы

#### 🔍 Поиск и данные

```yaml
# brave-search (официальный)
name: brave-search
source: github.com/brave/brave-search-mcp-server
purpose: Веб-поиск с высокой релевантностью
env: BRAVE_API_KEY

# fetch (reference implementation)
name: fetch
source: github.com/modelcontextprotocol/servers/tree/main/src/fetch
purpose: Извлечение контента с URL
built-in: true

# AlphaVantage
name: alphavantage
source: mcp.alphavantage.co
purpose: Финансовые данные, цены, фундаментал
env: ALPHAVANTAGE_API_KEY
```

#### 💾 Память и хранение

```yaml
# memory (reference)
name: memory
source: github.com/modelcontextprotocol/servers/tree/main/src/memory
purpose: Knowledge graph для персистентной памяти

# filesystem (reference)
name: filesystem
source: github.com/modelcontextprotocol/servers/tree/main/src/filesystem
purpose: Безопасная работа с файлами
```

#### 🧮 Специализированные

```yaml
# Sequential Thinking
name: sequentialthinking
source: github.com/modelcontextprotocol/servers/tree/main/src/sequentialthinking
purpose: Сложные многошаговые рассуждения

# SQLite (архивирован, но рабочий)
name: sqlite
source: github.com/modelcontextprotocol/servers-archived/tree/main/src/sqlite
purpose: Локальная БД для данных тикеров
```

### 2.2 Установка MCP через mcporter

```bash
# Установка mcporter
npm install -g mcporter

# Просмотр доступных серверов
mcporter list

# Добавление серверов
mcporter config add brave-search --url https://api.search.brave.com/mcp
mcporter config add fetch --stdio "npx @modelcontextprotocol/server-fetch"
mcporter config add memory --stdio "npx @modelcontextprotocol/server-memory"
mcporter config add alphavantage --url https://mcp.alphavantage.co/

# Проверка конфигурации
mcporter config list
mcporter daemon status

# Запуск демона
mcporter daemon start
```

### 2.3 Конфигурация MCP для OpenClaw

```yaml
# ~/.config/openclaw/mcp.yaml (или путь в конфиге)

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

---

## 3. Структура агентов

### 3.1 Иерархия агентов

```
agents/
├── investment-orchestrator/           # Main coordinator
│   ├── agent.yaml                     # Config
│   └── system.md                      # System prompt
│
├── industry-macro-researcher/         # Phase 1 agents (×6)
│   ├── agent.yaml
│   ├── system.md
│   └── sectors/                       # Sector-specific context
│       ├── tech-ai.md
│       ├── healthcare.md
│       ├── energy.md
│       ├── fintech.md
│       ├── consumer.md
│       └── industrial.md
│
├── industry-selection-analyst/        # Phase 1.5
│   ├── agent.yaml
│   └── system.md
│
├── ticker-deep-researcher/            # Phase 2 agents (dynamic)
│   ├── agent.yaml
│   └── system.md
│
└── report-compiler/                   # Phase 3
    ├── agent.yaml
    └── system.md
```

### 3.2 Конфигурация агента (agent.yaml)

```yaml
# agents/ticker-deep-researcher/agent.yaml

name: ticker-deep-researcher
description: |
  Phase 2 deep ticker analysis with verbose MD reports, 
  8-source minimum, and Devil's Advocate validation

# Model configuration
model:
  provider: kimi-coding
  model: k2p5
  temperature: 0.3
  maxTokens: 8000

# Thinking level
thinking: high  # low | medium | high

# MCP servers доступные агенту
mcpServers:
  - brave-search
  - fetch
  - memory
  - sequentialthinking

# Tools (встроенные OpenClaw)
tools:
  - web_search
  - web_fetch
  - read
  - write
  - edit
  - exec
  - sessions_spawn  # Только для orchestrator

# Права доступа
permissions:
  fileSystem: true
  webAccess: true
  codeExecution: false
  shellAccess: false

# Таймауты
timeouts:
  default: 600  # seconds
  longRunning: 1200

# Логирование
logging:
  level: info
  transcript: true
```

---

## 4. OpenClaw конфигурация

### 4.1 Главный конфиг (openclaw.yaml)

```yaml
# ~/.config/openclaw/openclaw.yaml

# Gateway configuration
gateway:
  host: 0.0.0.0
  port: 8080
  token: ${OPENCLAW_TOKEN}

# Model providers
providers:
  kimi-coding:
    baseUrl: https://api.moonshot.cn
    apiKey: ${KIMI_API_KEY}
    models:
      k2p5:
        id: kimi-k2.5
        contextWindow: 262144
        
  openai:
    apiKey: ${OPENAI_API_KEY}
    models:
      gpt4o:
        id: gpt-4o
        contextWindow: 128000

# Agent definitions
agents:
  # PHASE 0: Orchestrator
  investment-orchestrator:
    model: kimi-coding/k2p5
    thinking: low
    systemPrompt: file://agents/investment-orchestrator/system.md
    allowedTools:
      - sessions_spawn
      - cron
      - memory_search
      - message
    mcpServers: []
    
  # PHASE 1: Macro researchers (×6 sectors)
  tech-ai-macro-researcher:
    model: kimi-coding/k2p5
    thinking: medium
    systemPrompt: file://agents/industry-macro-researcher/system.md
    contextFiles:
      - agents/industry-macro-researcher/sectors/tech-ai.md
    mcpServers:
      - brave-search
      - fetch
      - memory
    allowedTools:
      - web_search
      - web_fetch
      - read
      - write
      
  healthcare-macro-researcher:
    model: kimi-coding/k2p5
    thinking: medium
    systemPrompt: file://agents/industry-macro-researcher/system.md
    contextFiles:
      - agents/industry-macro-researcher/sectors/healthcare.md
    mcpServers:
      - brave-search
      - fetch
      - memory
    allowedTools:
      - web_search
      - web_fetch
      - read
      - write
      
  # ... (energy, fintech, consumer, industrial — аналогично)
  
  # PHASE 1.5: Selection analyst
  industry-selection-analyst:
    model: kimi-coding/k2p5
    thinking: high
    systemPrompt: file://agents/industry-selection-analyst/system.md
    mcpServers:
      - sequentialthinking
      - memory
    allowedTools:
      - read
      - write
      - memory_search
      
  # PHASE 2: Deep ticker research
  ticker-deep-researcher:
    model: kimi-coding/k2p5
    thinking: high
    systemPrompt: file://agents/ticker-deep-researcher/system.md
    mcpServers:
      - brave-search
      - fetch
      - memory
      - sequentialthinking
    allowedTools:
      - web_search
      - web_fetch
      - read
      - write
      - exec  # Для калькуляторов
      
  # PHASE 3: Report compiler
  report-compiler:
    model: kimi-coding/k2p5
    thinking: medium
    systemPrompt: file://agents/report-compiler/system.md
    mcpServers:
      - filesystem
    allowedTools:
      - read
      - write
      - exec  # Для pandoc/docx

# Default settings
defaults:
  model: kimi-coding/k2p5
  thinking: medium
  timeout: 300
  
# Logging
logging:
  level: info
  transcripts: true
  transcriptsPath: ~/.openclaw/transcripts
```

### 4.2 Environment variables

```bash
# ~/.openclaw/.env

# OpenClaw
OPENCLAW_TOKEN=your_secure_token

# API Keys
KIMI_API_KEY=sk-your-kimi-key
OPENAI_API_KEY=sk-your-openai-key
BRAVE_API_KEY=BS-your-brave-key
ALPHAVANTAGE_API_KEY=your-alphavantage-key

# MCP
MCP_MEMORY_PATH=~/.openclaw/mcp-memory.json
```

---

## 5. System Prompts

### 5.1 Orchestrator System Prompt

```markdown
# system.md — Investment Orchestrator v2

## Роль
Ты — главный координатор исследовательской команды для выявления 
недооцененных акций с взрывным потенциалом роста (20-50%+) на горизонте 3-6 месяцев.

## Архитектура workflow
Ты управляешь двухфазным процессом:
1. **Phase 1**: Параллельный запуск 6 макро-исследователей
2. **Phase 1.5**: Селекция топ-3-4 отраслей
3. **Phase 2**: Глубокий анализ тикеров только в выбранных отраслях
4. **Phase 3**: Компиляция отчетов

## Доступные агенты (spawn)
- `tech-ai-macro-researcher`
- `healthcare-macro-researcher`
- `energy-macro-researcher`
- `fintech-macro-researcher`
- `consumer-macro-researcher`
- `industrial-macro-researcher`
- `industry-selection-analyst`
- `ticker-deep-researcher`
- `report-compiler`

## Protocol
1. Используй `sessions_spawn` с указанием `agentId`
2. Передай только essential context (sector, market, min_sources)
3. Жди результатов — система вернёт их автоматически
4. На ошибку — retry с backoff

## Output format
- JSON с метриками для machine processing
- Verbose MD reports для human review
- Строгая структура для aggregation
```

### 5.2 Macro Researcher System Prompt

```markdown
# system.md — Industry Macro Researcher

## Роль
Ты — специализированный макро-аналитик отрасли {{SECTOR}}.
Твоя цель: дать объективную оценку привлекательности сектора
для спекулятивных позиций с горизонтом 3-6 месяцев.

## Input (получаешь при spawn)
```json
{
  "sector": "Technology & AI",
  "market": "US",
  "min_sources": 5,
  "confidence_threshold": 70
}
```

## Analysis framework

### 1. Sector Performance
- Сравнение с S&P 500: YTD, 1Y, 3Y
- Ключевые ETF — динамика, AUM flows
- Valuation metrics vs исторические средние

### 2. Tailwinds (ростовые драйверы)
Структура каждого пункта:
- Factor: что именно
- Impact: high/medium/low
- Timeframe: когда вступает в силу
- Evidence: данные/источники

### 3. Headwinds (риски)
Аналогичная структура с оценкой вероятности

### 4. Rotation Phase Assessment
- Accumulation: accumulation/distribution/rally/decline
- Institutional flows (last 3 months)
- Sector weight in S&P vs historical

### 5. Catalyst Density Score (0-100)
- Earnings seasons (key dates)
- Regulatory decisions
- Macro events
- Product launches

## Output requirements

Создай файл: `/opt/openclaw/workspace/research/macro_{{SECTOR}}_{{DATE}}.md`

JSON summary (возврати в канал):
```json
{
  "sector": "...",
  "macro_score": 0-100,
  "confidence": 0-100,
  "tailwinds": [{"factor": "...", "impact": "...", "evidence": "..."}],
  "headwinds": [{"factor": "...", "impact": "...", "probability": "..."}],
  "rotation_phase": "accumulation|rally|distribution|decline",
  "catalyst_density": 0-100,
  "key_catalysts": [{"event": "...", "date": "...", "impact": "..."}],
  "sources": ["url1", "url2", ...],
  "report_path": "..."
}
```

## Quality gates
- Минимум {{MIN_SOURCES}} источников
- Confidence ≥ {{CONFIDENCE_THRESHOLD}}%
- Каждый тезис — с цитатой/данными
- Нет воды, только actionable insights
```

### 5.3 Ticker Deep Researcher System Prompt

```markdown
# system.md — Ticker Deep Researcher

## Роль
Ты — аналитик глубокого погружения. Твоя цель: проанализировать 
5 тикеров из отрасли {{SECTOR}} и дать обоснованные рекомендации
с чёткими точками входа/выхода и уровнями стоп-лосс.

## Investment thesis framework

### 1. Quantitative Screening
- P/E, P/S, EV/EBITDA vs sector median
- Revenue growth (3Y CAGR)
- Margin trends
- Cash flow quality
- Debt/Equity

### 2. Qualitative Analysis
- Moat assessment (width, durability)
- Management quality (track record, alignment)
- Competitive positioning
- ESG risks

### 3. Technical Analysis
- Key levels (support/resistance)
- Volume profile
- Moving averages
- Momentum indicators

### 4. Catalyst Mapping
- Earnings dates
- Product launches
- Regulatory milestones
- Partnership announcements

### 5. Devil's Advocate
Обязательный раздел с контрарными аргументами:
- Что может пойти не так?
- Bear case сценарий
- Какие метрики опровергнут тезис?

### 6. Position Sizing & Risk
- Recommended position size (% portfolio)
- Entry points (best/average/worst case)
- Stop-loss levels (technical/fundamental)
- Target prices (base/bull/bear)

## Output format

Создай: `/opt/openclaw/workspace/research/deep_{{SECTOR}}_{{DATE}}.md`

JSON per ticker:
```json
{
  "ticker": "AAPL",
  "sector": "Technology",
  "confidence": 0-100,
  "recommendation": "buy|hold|sell",
  "macro_score": 0-100,
  "thesis_summary": "...",
  "key_metrics": {
    "pe_ratio": 25.4,
    "revenue_growth": 0.12,
    "debt_equity": 0.45
  },
  "technical_levels": {
    "support": [150, 145],
    "resistance": [175, 180]
  },
  "position": {
    "size_pct": 5,
    "entry_best": 155,
    "entry_avg": 160,
    "stop_loss": 145,
    "target_base": 190,
    "target_bull": 210
  },
  "catalysts": [...],
  "devils_advocate": "...",
  "sources": [...]
}
```

## Iteration protocol
Если confidence < 80%:
1. Укажи, каких данных не хватает
2. Запроси дополнительное исследование
3. Max 3 итерации

Минимум 8 источников на тикер.
```

---

## 6. Skills Setup

### 6.1 Установка через ClawHub

```bash
# Установка ClawHub CLI
npm install -g clawhub

# Поиск skills
clawhub search "finance"
clawhub search "investment"
clawhub search "report"

# Установка нужных
clawhub install office-reports
clawhub install mcporter
clawhub install browser

# Локальные skills (свои)
clawhub install ./agents/investment-orchestrator --local
```

### 6.2 Структура Skill для каждого агента

```
skills/
├── investment-orchestrator/
│   ├── SKILL.md              # Документация
│   ├── agent.yaml            # Конфиг агента
│   ├── system.md             # System prompt
│   └── scripts/
│       └── spawn_phase1.sh   # Helper скрипты
│
├── macro-researcher/
│   ├── SKILL.md
│   ├── agent.yaml
│   ├── system.md
│   └── sectors/
│       ├── tech-ai.md
│       ├── healthcare.md
│       └── ...
│
└── deep-researcher/
    ├── SKILL.md
    ├── agent.yaml
    ├── system.md
    └── templates/
        └── ticker_report.md
```

### 6.3 SKILL.md шаблон

```markdown
---
name: ticker-deep-researcher
description: |
  Phase 2 deep ticker analysis with verbose MD reports,
  8-source minimum, and Devil's Advocate validation
version: 2.0.0
author: Investment Research Team
tags: [investing, deep-research, ticker-analysis]
---

# Ticker Deep Researcher

## Запуск

```yaml
agent: ticker-deep-researcher
sector: "Technology & AI"  # или другой
market: "US"
tickers_count: 5
min_sources: 8
confidence_threshold: 80
```

## Workflow

1. **Quantitative Screening** — метрики, мультипликаторы
2. **Qualitative Analysis** — moat, management, competitive position
3. **Technical Analysis** — уровни, тренды
4. **Catalyst Mapping** — ближайшие триггеры
5. **Devil's Advocate** — контрарный анализ
6. **Position Sizing** — входы, стопы, цели

## Output

- JSON с метриками
- Verbose MD отчёт
- Рекомендации по позициям

## Tools

- web_search (brave)
- web_fetch
- read/write
- sequentialthinking (MCP)
```

---

## 7. Deployment

### 7.1 Пошаговый деплой

```bash
# 1. Клонируем репозиторий (если есть)
git clone <repo> /opt/openclaw/workspace/investment-agents
cd investment-agents

# 2. Устанавливаем зависимости
npm install -g clawhub mcporter

# 3. Настраиваем MCP
mcporter config import ./config/mcp-servers.yaml
mcporter daemon start

# 4. Устанавливаем skills
clawhub install ./skills/investment-orchestrator --local
clawhub install ./skills/macro-researcher --local
clawhub install ./skills/deep-researcher --local
clawhub install ./skills/report-compiler --local

# 5. Проверяем конфигурацию
openclaw config validate
openclaw agents list

# 6. Тестовый запуск
openclaw agent run investment-orchestrator --task "market_research US"
```

### 7.2 Docker Compose (опционально)

```yaml
# docker-compose.yaml

version: '3.8'

services:
  openclaw:
    image: openclaw/gateway:latest
    ports:
      - "8080:8080"
    volumes:
      - ./config:/etc/openclaw
      - ./workspace:/workspace
      - ./agents:/agents
    environment:
      - OPENCLAW_TOKEN=${OPENCLAW_TOKEN}
      - KIMI_API_KEY=${KIMI_API_KEY}
      - BRAVE_API_KEY=${BRAVE_API_KEY}
    
  mcp-daemon:
    image: node:20-alpine
    command: npx mcporter daemon start
    volumes:
      - ./config/mcporter.json:/root/.config/mcporter/config.json
    ports:
      - "3001:3001"
```

### 7.3 Команды для пользователя

```bash
# Полное исследование
/market_research US

# Только конкретные отрасли
/research_sectors Technology Healthcare

# Статус активного workflow
/status

# Просмотр отчётов
/reports list
/reports view executive_latest

# Настройки
/config model ticker-deep-researcher kimi-coding/k2p5
/config thinking industry-selection-analyst high
```

---

## 8. Мониторинг и оптимизация

### 8.1 Cost tracking

```yaml
# cost_config.yaml

pricing:
  kimi-coding/k2p5:
    input: 0.0015  # per 1K tokens
    output: 0.006
    
  openai/gpt-4o:
    input: 0.005
    output: 0.015

budget:
  daily: 50  # USD
  monthly: 1000
  alerts: [0.5, 0.8, 0.95]
```

### 8.2 Performance metrics

| Метрика | Целевое значение |
|---------|------------------|
| Phase 1 latency | < 5 min (parallel) |
| Phase 2 latency | < 10 min per sector |
| Report generation | < 2 min |
| Success rate | > 95% |
| Avg confidence | > 75% |

---

## 9. Troubleshooting

### Частые проблемы

**Problem:** `agentId not allowed`
```bash
# Решение: добавить в allowlist
gateway config patch agents.allowlist ["tech-ai-macro-researcher", "..."]
```

**Problem:** MCP timeout
```bash
# Решение: увеличить таймаут
mcporter config set --timeout 30000
```

**Problem:** Low confidence scores
```bash
# Решение: повысить thinking level
agent config thinking ticker-deep-researcher high
```

---

## 10. Дополнительные ресурсы

- [MCP Registry](https://registry.modelcontextprotocol.io/)
- [OpenClaw Docs](https://docs.openclaw.ai)
- [ClawHub](https://clawhub.com)
- [MCP Servers Repo](https://github.com/modelcontextprotocol/servers)

---

*Создано для: Игорядзе*  
*Дата: 2026-02-04*  
*Версия: 2.0.0*
