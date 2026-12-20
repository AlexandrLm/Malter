<div align="center">

<h1>EvolveAI</h1>

### A Telegram companion whose relationship with you grows over time.

A conversational AI bot built on Google Gemini. It has long-term and emotional
memory, a 14-level relationship model that shapes its tone, voice replies and
image understanding. It runs as a set of production-style services.

![Python](https://img.shields.io/badge/Python-3.10-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.116-009688?style=flat-square&logo=fastapi&logoColor=white)
![aiogram](https://img.shields.io/badge/aiogram-3.21-26A5E4?style=flat-square&logo=telegram&logoColor=white)
![Gemini](https://img.shields.io/badge/LLM-Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-7.2-DC382D?style=flat-square&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker&logoColor=white)

[Features](#features) ·
[Relationships](#relationships-and-memory) ·
[Architecture](#architecture) ·
[Getting started](#getting-started) ·
[API](#api) ·
[Operations](#operations)

</div>

---

## Why

Most chatbots forget you between sessions and talk the same way to everyone.
EvolveAI keeps facts and emotional moments about each user. It tracks how close
the conversation has become, and adjusts its personality, its voice and even
when it writes to you.

## Features

<table>
<tr>
<td width="50%" valign="top">

**Relationships that evolve**<br>
14 levels, from a stranger through friendship and trust to romance. The
system prompt and the tone of voice change with each level.

</td>
<td width="50%" valign="top">

**Memory that lasts**<br>
The model saves and recalls facts about the user through function calls. A
separate emotional memory keeps strong feelings, rated by intensity, so the
bot can bring them up later.

</td>
</tr>
<tr>
<td valign="top">

**Voice replies**<br>
Gemini TTS turns a reply into a Telegram voice message. The delivery matches
the relationship: neutral, excited or a whisper.

</td>
<td valign="top">

**Sees and draws**<br>
Understands photos sent in the chat, and can generate an image when the
conversation calls for one.

</td>
</tr>
<tr>
<td valign="top">

**Writes first**<br>
Premium users get proactive messages. An hourly job decides when it's
natural to start a conversation, in the user's own time zone.

</td>
<td valign="top">

**Built to run in production**<br>
JWT auth, rate limiting, circuit breakers, encrypted personal data,
Prometheus metrics, health and readiness probes, and Alembic migrations.

</td>
</tr>
</table>

## Relationships and memory

```mermaid
flowchart LR
    M(["User message"]) --> B["Bot<br/>aiogram"]
    B -->|JWT| A["FastAPI"]
    A --> P["Build prompt<br/>level · facts · summary"]
    P --> G["Gemini"]
    G -->|function calls| F{"save_long_term_memory<br/>get_long_term_memories<br/>save_emotional_memory<br/>generate_image"}
    F --> DB[("PostgreSQL")]
    G --> R["Reply"]
    R -->|"[VOICE]"| T["Gemini TTS"]
    R --> B
    A -. background .-> S["Summarizer<br/>Gemma 3 27B"]
    S --> DB
```

- **Context stays short.** Recent messages go to the model as is: 5 for free
  users and 12 for premium. Older messages are condensed by a background
  summarizer, and the summary goes into the system prompt.
- **Facts are searchable.** Long-term memories are stored in PostgreSQL with
  full-text search, so the model gets back only the facts that match.
- **Relationship level.** It rises with the conversation and is defined in
  [`relationship_config.py`](server/relationship_config.py). Each level has its
  own prompt and behavior rules. Each level needs both points and days of
  conversation, from 1 day up to 21 for the last one. Levels 8 to 14 are
  premium only.

| | Free | Premium |
| :-- | :-- | :-- |
| Messages per day | 50 | unlimited |
| Recent messages in context | 5 | 12 |
| Relationship levels | 1–7 | all 14 |
| Voice replies | — | ✓ |
| Proactive messages | — | ✓ |

Premium is paid with Telegram invoices in rubles. An hourly job checks for
expired subscriptions.

## Architecture

```mermaid
flowchart TB
    TG(["Telegram"]) <--> BOT["bot<br/>aiogram 3"]
    BOT -->|"HTTP + JWT"| API["api<br/>FastAPI · Gunicorn + Uvicorn"]
    API --> DB[("db<br/>PostgreSQL 15")]
    API --> RD[("redis<br/>cache · rate limits")]
    API --> GM["Google Gemini<br/>text · vision · TTS"]
    MIG["migration<br/>Alembic"] --> DB
    SCH["APScheduler<br/>inside api"] --> DB
```

Docker Compose runs five services: `bot`, `api`, `db`, `redis` and a one-shot
`migration`.

- **Resilience.** Calls to Gemini and Redis go through circuit breakers. If
  Redis is down, the cache falls back to direct database reads.
- **Security.**
  - Sensitive profile fields are encrypted with Fernet.
  - SlowAPI limits each endpoint.
  - Admin endpoints require an admin JWT.
- **Scheduled jobs.**
  - Old messages are cleaned up nightly at 03:00.
  - Every hour the API checks for expired subscriptions and sends proactive
    messages.
  - Cache metrics and cache warm-up also run on a schedule.

### Project layout

| Path | What's inside |
| :-- | :-- |
| `bot/` | Telegram bot: commands, messages, payments, profile, API client, image processing |
| `main.py` | FastAPI app: auth, chat, profile, admin and analytics endpoints |
| `server/ai.py` | Prompt building, Gemini calls with function calling, image generation |
| `server/relationship_*.py` | Relationship levels and the logic that moves between them |
| `server/summarizer.py` | Background conversation summaries |
| `server/tts.py` | Voice messages with Gemini TTS |
| `server/scheduler.py` | Cleanup, subscriptions, cache and proactive message jobs |
| `server/models.py`, `database.py` | SQLAlchemy models and data access |
| `utils/` | Circuit breaker, cache, encryption, slow-query monitoring, retry policies |
| `alembic/` | Database migrations |
| `docs/` | Notes on analytics, backups, emotional memory, proactive messages and scaling |

## Getting started

**You need** Docker with Compose, a Telegram bot token from
[@BotFather](https://t.me/BotFather) and a Gemini API key from
[Google AI Studio](https://aistudio.google.com).

```bash
git clone https://github.com/AlexandrLm/Malter.git
cd Malter
cp .env.example .env     # fill in the values below
docker compose up -d
docker compose logs -f
```

These variables in `.env` are required:

| Variable | What it is |
| :-- | :-- |
| `TELEGRAM_BOT_TOKEN` | Token from @BotFather |
| `GOOGLE_API_KEY` | Gemini API key |
| `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB` | Database credentials |
| `JWT_SECRET` | `openssl rand -hex 32` |
| `ENCRYPTION_KEY` | `python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"` |

> [!IMPORTANT]
> Never commit `.env`. Generate a fresh `JWT_SECRET` and `ENCRYPTION_KEY` for
> every environment. If you lose `ENCRYPTION_KEY`, the encrypted profile data
> can't be read.

## API

Interactive docs are served at `http://localhost:8000/docs`.

| Method | Path | Purpose |
| :-- | :-- | :-- |
| `POST` | `/auth` | Issue a JWT for the bot (internal) |
| `POST` | `/chat` | Send a message and get a reply, with optional voice and image |
| `GET` | `/profile/{user_id}` | Read a profile |
| `POST` | `/profile` | Create or update a profile |
| `DELETE` | `/profile/{user_id}` | Delete a profile, its history, memories and summary |
| `GET` | `/profile/status/{user_id}` | Plan and today's message count |
| `POST` | `/activate_premium` | Activate a subscription after payment |
| `GET` | `/health` · `/ready` | Liveness, and readiness of the DB, Redis and Gemini |
| `GET` | `/metrics` | Prometheus metrics |

## Operations

- **Monitoring.** Prometheus exposes HTTP metrics and custom counters.
  Admin endpoints report slow queries, cache hit rates and the state of
  scheduled jobs.
- **Backups.** Use [`scripts/backup_database.sh`](scripts/backup_database.sh)
  and [`restore_database.sh`](scripts/restore_database.sh). The strategy is
  described in [`docs/BACKUP_STRATEGY.md`](docs/BACKUP_STRATEGY.md).
- **Deploying to a VPS.** See
  [`DEPLOYMENT_UBUNTU_VDS.md`](DEPLOYMENT_UBUNTU_VDS.md).

<div align="center">
<br>
<sub>Remembers what matters to you.</sub>
</div>
