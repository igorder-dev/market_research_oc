# 🚀 Quick Start Guide
## Speculative Growth Investment Research Agent

---

## TL;DR

| Platform | What You Get | Setup Time |
|----------|--------------|------------|
| **Perplexity** | Single-agent manual research | 2 minutes |
| **OpenClaw** | 8-agent automated pipeline | 15 minutes |

---

## Option 1: Perplexity (Быстрый старт)

### Step 1: Открой Perplexity
Перейди на [perplexity.ai](https://perplexity.ai)

### Step 2: Выбери режим
Нажми на selector и выбери **"Deep Research"**

### Step 3: Вставь промпт
Скопируй полный системный промпт из файла `speculative-growth-agent-prompts.md` (секция "Perplexity Single-Agent Prompt")

### Step 4: Запусти исследование
Введи запрос:
```
Проведи исследование рынка US для поиска недооцененных акций 
с потенциалом роста 20-50% на горизонте 3-6 месяцев.
```

### Готово! 
Perplexity проведёт исследование за 3-5 минут и вернёт отчёт.

---

## Option 2: OpenClaw (Полная автоматизация)

### Prerequisites

```bash
# 1. Установи OpenClaw (если ещё не установлен)
# Следуй инструкциям на https://openclaw.ai

# 2. Установи ClawHub CLI
npm install -g clawhub

# 3. Проверь установку
clawhub --version
```

### Step 1: Создай структуру папок

```bash
mkdir -p ~/.openclaw/skills/investment-orchestrator
mkdir -p ~/.openclaw/skills/tech-ai-researcher
mkdir -p ~/.openclaw/skills/healthcare-researcher
mkdir -p ~/.openclaw/skills/energy-researcher
mkdir -p ~/.openclaw/skills/fintech-researcher
mkdir -p ~/.openclaw/skills/consumer-researcher
mkdir -p ~/.openclaw/skills/industrial-researcher
mkdir -p ~/.openclaw/skills/report-compiler
```

### Step 2: Скопируй skill файлы

```bash
# Из архива openclaw-skills/:
cp investment-orchestrator/SKILL.md ~/.openclaw/skills/investment-orchestrator/
cp report-compiler/SKILL.md ~/.openclaw/skills/report-compiler/

# Для каждого industry researcher:
# Используй industry-researcher-template/SKILL.md как шаблон
# Замени переменные для каждой отрасли
```

### Step 3: Настрой MCP серверы

Создай/отредактируй `~/.openclaw/config.json`:

```json
{
  "mcpServers": {
    "alpha-vantage": {
      "command": "npx",
      "args": ["-y", "@anthropic/mcp-alpha-vantage"],
      "env": {
        "ALPHA_VANTAGE_API_KEY": "YOUR_KEY_HERE"
      }
    },
    "perplexity": {
      "command": "npx",
      "args": ["-y", "@perplexity-ai/mcp-server"],
      "env": {
        "PERPLEXITY_API_KEY": "YOUR_KEY_HERE"
      }
    },
    "financial-datasets": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://mcp.financialdatasets.ai/api"],
      "headers": {
        "X-API-KEY": "YOUR_KEY_HERE"
      }
    }
  }
}
```

### Step 4: Установи environment variables

```bash
# Добавь в ~/.bashrc или ~/.zshrc:
export ALPHA_VANTAGE_API_KEY="your_alpha_vantage_key"
export PERPLEXITY_API_KEY="your_perplexity_key"
export FINANCIAL_DATASETS_API_KEY="your_fd_key"

# Перезагрузи shell
source ~/.bashrc
```

### Step 5: Запусти OpenClaw

```bash
# Запусти OpenClaw
openclaw

# В чате введи:
> Запусти полное исследование рынка US для спекулятивных инвестиций
```

### Step 6: Получи отчёт

OpenClaw:
1. Запустит Orchestrator
2. Распределит задачи между 6 агентами
3. Каждый агент проведёт исследование своей отрасли
4. Report Compiler соберёт HTML-отчёт
5. Конвертирует в Word

Отчёт появится в `~/.openclaw/outputs/`

---

## API Keys: Где получить

| Service | URL | Pricing |
|---------|-----|---------|
| **Alpha Vantage** | [alphavantage.co/support/#api-key](https://www.alphavantage.co/support/#api-key) | Free: 25 req/day, Premium: $50/mo |
| **Perplexity** | [perplexity.ai/settings/api](https://www.perplexity.ai/settings/api) | Pro subscription ~$20/mo |
| **Financial Datasets** | [financialdatasets.ai](https://financialdatasets.ai) | Free tier available |
| **Finviz Elite** (optional) | [elite.finviz.com](https://elite.finviz.com) | ~$40/mo |

---

## Примеры запросов

### Базовый запрос
```
Проведи исследование рынка US
```

### С указанием секторов
```
Исследуй только Technology и Healthcare секторы на рынке US
```

### С кастомными параметрами
```
Найди недооцененные акции с потенциалом роста 30%+ 
на горизонте 4 месяца, минимальный confidence 85%
```

### Другой рынок
```
Проведи исследование рынка EU, фокус на Clean Energy
```

---

## Troubleshooting

### Проблема: "API key not found"
```bash
# Проверь, что переменные установлены:
echo $ALPHA_VANTAGE_API_KEY
echo $PERPLEXITY_API_KEY

# Если пусто, установи заново
export ALPHA_VANTAGE_API_KEY="your_key"
```

### Проблема: "MCP server not responding"
```bash
# Проверь, что npx работает:
npx -y @perplexity-ai/mcp-server --version

# Переустанови если нужно:
npm cache clean --force
npm install -g npx
```

### Проблема: "Agent timeout"
- Увеличь timeout в config (default: 300s)
- Проверь интернет-соединение
- Уменьши количество параллельных агентов

### Проблема: "Low confidence scores"
- Рынок может быть перегрет — это нормально
- Попробуй расширить market cap range
- Включи penny stocks (осторожно!)

---

## Support

- **OpenClaw Discord**: [discord.gg/openclaw](https://discord.gg/openclaw)
- **GitHub Issues**: Создай issue в репозитории

---

## File Checklist

```
✅ speculative-growth-agent-prompts.md  — Полная документация
✅ openclaw-skills/
   ├── investment-orchestrator/SKILL.md
   ├── industry-researcher-template/SKILL.md
   └── report-compiler/SKILL.md
✅ quick-start-guide.md                  — Этот файл
```

**Good luck with your investments! 📈**
