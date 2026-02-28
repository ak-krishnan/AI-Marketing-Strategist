# 📊 Marketing Strategy Creator

An AI crew that develops comprehensive marketing strategies. Agents analyze markets, research competitors, identify target audiences, and create detailed marketing campaign plans.

## ✨ Features

- Market analysis and research
- Competitor analysis
- Target audience identification
- Campaign strategy development
- YAML-based configuration
- Agent training support

## 📋 Prerequisites

- **Python** 3.10 or higher (recommended: 3.10–3.12)
- **UV** package manager ([install guide](https://docs.astral.sh/uv/getting-started/installation/)) — or use `pip`
- API keys as listed below

## 🚀 Installation

1. **Clone or download** this project:
   ```bash
   git clone <repo-url>
   cd marketing_strategy
   ```

2. **Create environment file**:
   ```bash
   cp .env.example .env
   ```

3. **Set your API keys** in the `.env` file (see Configuration below)

4. **Install dependencies**:
   ```bash
   uv sync
   ```

## ⚙️ Configuration

Create a `.env` file with the following variables:

| Variable | Description |
|----------|-------------|
| `OPENAI_API_KEY` | Your OpenAI API key (https://platform.openai.com/api-keys) |
| `SERPER_API_KEY` | Google Serper API key for search (optional) |

## ▶️ Usage

Run the project:
```bash
uv run python -m marketing_strategy.main
```

## 📁 Project Structure

```
marketing_strategy/
├── .env.example          # Environment variables template
├── pyproject.toml        # Dependencies and project config
├── README.md             # This file
└── src/
    └── marketing_strategy/
        ├── __init__.py
        ├── main.py       # Entry point
        ├── crew.py       # Crew definition
        └── config/
            ├── agents.yaml  # Agent configurations
            └── tasks.yaml   # Task configurations
```

## 🔍 How It Works

1. **Market Research**: Agents research market conditions and trends
2. **Competitor Analysis**: Detailed analysis of competing products/services
3. **Audience Targeting**: Target audience personas are defined
4. **Strategy Creation**: A comprehensive marketing strategy is developed
5. **Output**: Detailed marketing campaign plan

## 🤖 Model

This project uses **GPT-4o** by default. You can modify the model in the configuration files.

## 🛠️ Troubleshooting

| Issue | Solution |
|-------|----------|
| `ModuleNotFoundError` | Run `uv sync` to install dependencies |
| API key errors | Check your `.env` file has valid API keys |
| Rate limiting | Add delays or switch to a different model |
| Python version error | Use Python 3.10–3.12 |
| `uv` not found | Install UV: `curl -LsSf https://astral.sh/uv/install.sh \| sh` |

## 📄 License

This project is released under the MIT License.

---

*Built with [CrewAI](https://github.com/crewAIInc/crewAI) — Platform for Multi AI Agents Systems*
