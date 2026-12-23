<div align="center">

# 🤖 AI Job Market Intelligence Bot

**End-to-end data + LLM pipeline that tracks the AI/Data job market every day.**<br>
Scraping · LLM extraction · dbt on Postgres · LangGraph orchestration · RAG agent on Telegram.

![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-orchestration-1C3C3C?logo=langchain&logoColor=white)
![Claude](https://img.shields.io/badge/Anthropic-Claude-D97757?logo=anthropic&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-Llama%203.3%2070B-F55036)
![dbt](https://img.shields.io/badge/dbt-transform-FF694B?logo=dbt&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Neon-4169E1?logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-semantic%20cache-DC382D?logo=redis&logoColor=white)
![Langfuse](https://img.shields.io/badge/Langfuse-observability-0A0A0A)
![Telegram](https://img.shields.io/badge/Telegram-bot-26A5E4?logo=telegram&logoColor=white)

<img src="assets/telegram_agent.jpg" alt="Conversational agent answering questions about the job market on Telegram" width="560" />

</div>

## What it does

- 📡 **Scrapes job offers daily** from RemoteOK, WeWorkRemotely and Google Jobs (SerpApi).
- 🧠 **Extracts structured data with an LLM**: skills, salaries and technologies from each offer.
- 🗄️ **Models the data with dbt** on PostgreSQL: raw → staging → marts (skills in demand, salaries by skill and by market).
- 📊 **Sends a daily Telegram summary** with top skills and best-paid skills, for the Spanish and the international market.
- 💬 **Answers questions in natural language** through a Telegram agent with SQL tools and hybrid RAG search.

## Architecture

```mermaid
flowchart TB
    GA[GitHub Actions<br/>daily schedule] --> S[Scrapers<br/>RemoteOK · WeWorkRemotely · Google Jobs]
    S --> G[Groq · Llama 3.3 70B<br/>skills, salaries, technologies]
    G --> P[(PostgreSQL · Neon<br/>offers · skills · salaries)]
    P --> D[dbt<br/>raw → staging → marts]
    D --> T[Daily Telegram summary]
    D --> A[Conversational agent<br/>Claude · tool calling · RAG]
    A -.-> L[Langfuse<br/>cost · latency · evals]
```

## LangGraph pipeline

The daily run is a LangGraph state machine with conditional edges, so it decides what to do instead of always running every step:

```mermaid
flowchart TD
    START([Start]) --> SC[scraper]
    SC --> N{new offers?}
    N -- no --> END([End])
    N -- yes --> E{enough offers?<br/>more than 10}
    E -- no --> AL[Telegram alert] --> AN
    E -- yes --> AN[analyze offer with LLM]
    AN --> Q{quality ok?}
    Q -- no --> X[discard]
    Q -- yes --> F{LLM failed?}
    F -- "yes, under 3 errors" --> AN
    F -- "yes, 3 errors" --> SF[save as failed]
    F -- no --> SV[save offer]
    SV --> SAME{same offers as yesterday?}
    SAME -- yes --> END
    SAME -- no --> DBT[run dbt] --> TG[send Telegram summary] --> END
```

## Conversational agent

The Telegram bot routes each question to the right tool:

- **SQL tools** for skills demand, salary data and top platforms.
- **Hybrid RAG search** over real job descriptions: ChromaDB embeddings (sentence-transformers) combined with BM25 keyword search.

### Guardrails and reliability

- **Input guardrail**: a domain classifier rejects off-topic questions.
- **Hallucination check**: answers are verified against the data they were built from.
- **Semantic cache in Redis**: similar questions reuse answers across restarts (24 h TTL).
- **Observability with Langfuse**: cost, latency and evaluations per request.

## Screenshots

*The bot answers in Spanish.*

| Daily summary | Agent answering a question |
|---|---|
| <img src="assets/telegram_summary.jpg" width="300" /> | <img src="assets/telegram_agent2.jpg" width="420" /> |

## Tech stack

<p>
  <img src="https://skillicons.dev/icons?i=python,postgres,redis,docker,githubactions" alt="Python, PostgreSQL, Redis, Docker, GitHub Actions" />
</p>

| Layer | Technology |
|---|---|
| Orchestration | LangGraph, GitHub Actions |
| LLM extraction | Groq (Llama 3.3 70B) |
| Agent | Anthropic Claude, tool calling |
| Data | PostgreSQL (Neon), dbt |
| Retrieval | ChromaDB, sentence-transformers, BM25 |
| Cache | Redis |
| Observability | Langfuse |
| Delivery | Telegram Bot API, Docker |

## Status

The daily schedule is **paused**. The pipeline and the agent run locally with the steps below.

## Setup

```bash
git clone https://github.com/alfredo-bb/ai-job-market-intelligence-bot
cd ai-job-market-intelligence-bot
pip install -r requirements.txt
cp .env.example .env         # add your API keys
python main.py               # run the pipeline
python bot/telegram_bot.py   # start the agent
```
