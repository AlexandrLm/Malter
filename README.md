# 🤖 EvolveAI - Conversational AI Telegram Bot

> A conversational AI bot with an evolving relationship system, long-term memory and a premium subscription

[![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.116+-green.svg)](https://fastapi.tiangolo.com/)
[![Docker](https://img.shields.io/badge/Docker-Ready-blue.svg)](https://www.docker.com/)

---

## 📋 Contents

- [About](#-about)
- [Architecture](#-architecture)
- [Features](#-features)
- [Tech stack](#-tech-stack)
- [Quick start](#-quick-start)
- [Configuration](#-configuration)
- [API documentation](#-api-documentation)
- [Security](#-security)
- [Scalability](#-scalability)
- [Monitoring and analytics](#-monitoring-and-analytics)
- [Development](#-development)
- [Troubleshooting](#-troubleshooting)

---

## 🎯 About

**EvolveAI** is a production-oriented conversational AI system built on Google Gemini that gives users a personalized conversation experience through a Telegram bot.

### Key features:

- 🧠 **Evolving relationships** - relationship levels from "Stranger" to "Intimate"
- 💾 **Long-term memory** - stores and categorizes facts about the user
- 🔊 **Voice messages** - realistic voice replies (TTS)
- 💳 **Premium subscription** - monetization with extended features
- 📊 **Analytics** - detailed usage and user behavior statistics
- 🔐 **Security** - data encryption, JWT authentication, rate limiting
- 📈 **Horizontal scaling** - ready for high load

---

## 🏗 Architecture

The project uses a microservice architecture with Docker:

```
┌─────────────────────────────────────────────────────┐
│                   TELEGRAM BOT                       │
│          (aiogram + async processing)                │
└──────────────────┬──────────────────────────────────┘
                   │ JWT Auth + HTTP
                   ▼
┌─────────────────────────────────────────────────────┐
│              FASTAPI REST API                        │
│   (Gunicorn + Uvicorn Workers + Middleware)         │
│                                                      │
│  ┌──────────────┬──────────────┬─────────────────┐ │
│  │  Chat        │  Analytics   │  Admin          │ │
│  │  Endpoints   │  Endpoints   │  Endpoints      │ │
│  └──────────────┴──────────────┴─────────────────┘ │
└──────────┬───────────────┬──────────────────────────┘
           │               │
           ▼               ▼
┌──────────────────┐  ┌──────────────────┐
│   PostgreSQL     │  │   Redis Cache    │
│   (Primary DB)   │  │  (Circuit Breaker)│
└──────────────────┘  └──────────────────┘
           │
           ▼
┌──────────────────────────────────────┐
│         Google Gemini AI              │
│  (Text Generation + TTS + Vision)    │
└──────────────────────────────────────┘
```

### Main components:

#### 1. **Bot Service** (`bot/`)
- Telegram bot built on aiogram 3.x
- Asynchronous message processing
- Payment API integration
- Command and callback handlers

#### 2. **API Service** (`main.py` + `server/`)
- FastAPI REST API with OpenAPI documentation
- JWT authentication
- Rate limiting (SlowAPI)
- Prometheus metrics
- Health checks (liveness/readiness)

#### 3. **Database Layer** (`server/database.py` + `server/models.py`)
- PostgreSQL with asyncpg
- SQLAlchemy ORM
- Alembic migrations
- Encryption of sensitive data

#### 4. **AI Engine** (`server/ai.py`)
- Google Gemini integration
- Context management
- Image analysis support
- Circuit breaker pattern

#### 5. **Utils** (`utils/`)
- **Circuit Breaker** - protection against cascading failures
- **Cache** - Redis caching with fallback
- **Encryption** - data encryption (Fernet)
- **DB Monitoring** - slow query tracking

---

## ✨ Features

### For users:

| Feature | Free | Premium |
|---------|------|---------|
| Text messages | 50/day | Unlimited |
| Conversation history | 10 messages | Full |
| Voice replies | ❌ | ✅ |
| Image analysis | ❌ | ✅ |
| Long-term memory | Basic | Extended |
| Priority processing | ❌ | ✅ |

### Relationship system:

1. **Stranger** (0-99 points) - first meeting
2. **Acquaintance** (100-299) - getting to know each other
3. **Friend** (300-599) - trusting conversation
4. **Close friend** (600-999) - deep connection
5. **Intimate** (1000+) - maximum closeness

### AI capabilities:

- 🧩 **Contextual conversation** - takes 10+ previous messages into account
- 📝 **Summarization** - automatic conversation summaries
- 🎭 **Adaptive personality** - tone changes with the relationship level
- 🖼️ **Multimodality** - image and text analysis
- 🗣️ **TTS generation** - realistic voice messages
- 🧠 **Fact memory** - stores and recalls information about the user

---

## 🛠 Tech stack

### Backend:
- **Python 3.11+** - main language
- **FastAPI 0.116** - REST API framework
- **aiogram 3.21** - Telegram bot framework
- **SQLAlchemy 2.0** - ORM
- **asyncpg** - asynchronous PostgreSQL driver
- **Alembic** - database migrations

### AI & ML:
- **Google Gemini API** - LLM for text generation
- **Gemini Vision** - image analysis
- **Gemini TTS** - text-to-speech

### Infrastructure:
- **PostgreSQL 15.7** - primary database
- **Redis 7.2** - caching and circuit breaker
- **Docker & Docker Compose** - containerization
- **Gunicorn + Uvicorn** - ASGI server

### Monitoring & observability:
- **Prometheus** - metrics
- **starlette-prometheus** - FastAPI middleware
- **Custom DB monitoring** - slow query tracking
- **Health checks** - liveness/readiness probes

### Security:
- **python-jose** - JWT tokens
- **passlib + bcrypt** - password hashing
- **cryptography** - data encryption (Fernet)
- **SlowAPI** - rate limiting

---

## 🚀 Quick start

### Requirements:

- Docker 20.10+
- Docker Compose 2.0+
- Git

### Installation:

```bash
# 1. Clone the repository
git clone https://github.com/AlexandrLm/Malter.git
cd Malter

# 2. Create the .env file
cp .env.example .env

# 3. Set the environment variables (REQUIRED!)
nano .env  # edit the file

# Minimum required variables:
# - TELEGRAM_BOT_TOKEN (from @BotFather)
# - GOOGLE_API_KEY (from Google AI Studio)
# - POSTGRES_PASSWORD (a secure password)
# - JWT_SECRET (generate with: openssl rand -hex 32)
# - ENCRYPTION_KEY (generate with: python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())")

# 4. Start all services
docker-compose up -d

# 5. Check the status
docker-compose ps
docker-compose logs -f
```

### Health checks:

```bash
# API health check
curl http://localhost:8000/health

# Readiness check (checks all dependencies)
curl http://localhost:8000/ready

# API documentation
open http://localhost:8000/docs

# Prometheus metrics
curl http://localhost:8000/metrics
```

---

## ⚙️ Configuration

### Environment variables (.env):

#### Required:

```env
# Telegram
TELEGRAM_BOT_TOKEN="1234567890:ABCdefGHIjklMNOpqrsTUVwxyz"

# Google AI
GOOGLE_API_KEY="AIza..."

# Database
POSTGRES_USER=myuser
POSTGRES_PASSWORD=super_secure_password_here
POSTGRES_DB=malterdb
DB_HOST=db

# Security (CRITICAL!)
JWT_SECRET=your-super-secret-jwt-key-min-32-chars
ENCRYPTION_KEY=your-fernet-encryption-key-here
```

#### Optional:

```env
# Redis
REDIS_HOST=redis
REDIS_PORT=6379
REDIS_DB=0
CACHE_TTL_SECONDS=600

# Payments (optional)
PAYMENT_PROVIDER_TOKEN="your_payment_token"

# Logging
LOG_LEVEL=INFO

# HTTPX
HTTPX_TIMEOUT=180
HTTPX_CONNECT_TIMEOUT=10

# AI Settings
MAX_AI_ITERATIONS=3
AI_THINKING_BUDGET=0
MAX_IMAGE_SIZE_MB=10
```

### Docker Compose setup:

The project uses 5 services:

1. **api** - FastAPI REST API (4 Gunicorn workers)
2. **bot** - Telegram bot (aiogram)
3. **db** - PostgreSQL 15.7
4. **redis** - Redis 7.2
5. **migration** - Alembic migrations (runs once)

```bash
# Logs of a specific service
docker-compose logs -f api
docker-compose logs -f bot

# Restart a service
docker-compose restart api

# Scale API workers
docker-compose up -d --scale api=2

# Stop all services
docker-compose down

# Stop and remove volumes (DANGER: deletes all data!)
docker-compose down -v
```

---

## 📡 API documentation

### Authentication:

All endpoints require a JWT token in the header:

```bash
Authorization: Bearer <jwt_token>
```

Getting a token:

```bash
POST /auth
Content-Type: application/json

{
  "user_id": 123456789
}

# Response:
{
  "access_token": "eyJ...",
  "token_type": "bearer"
}
```

### Main endpoints:

#### Chat:

```bash
# Send a message
POST /chat
Authorization: Bearer <token>
Content-Type: application/json

{
  "message": "Hi!",
  "timestamp": "2025-10-05T12:00:00Z",
  "image_data": null  # or a base64 string
}

# Response:
{
  "response_text": "Hi! How are you?",
  "voice_message": null,  # or base64 audio
  "image_base64": null
}
```

#### Profile:

```bash
# Get a profile
GET /profile/{user_id}

# Update a profile
POST /profile
{
  "user_id": 123,
  "data": {
    "name": "Ivan",
    "gender": "male"
  }
}

# Delete a profile
DELETE /profile/{user_id}

# Subscription status
GET /profile/status/{user_id}
```

#### Admin endpoints (require JWT + admin rights):

```bash
# DB metrics
GET /admin/db_metrics
Authorization: Bearer <admin_token>

# Cache statistics
GET /admin/cache_stats

# Scheduler status
GET /admin/scheduler_status

# Analytics
GET /admin/analytics/overview
GET /admin/analytics/users
GET /admin/analytics/messages?days=7
GET /admin/analytics/revenue
GET /admin/analytics/features
GET /admin/analytics/cohort?days=30
GET /admin/analytics/funnel
GET /admin/analytics/activity
GET /admin/analytics/tools?days=7
```

### Swagger UI:

Full interactive API documentation is available at:

```
http://localhost:8000/docs
```

---

## 🔐 Security

### Implemented protections:

#### 1. Authentication & authorization:
- ✅ JWT tokens with a short TTL (1 hour)
- ✅ HMAC-SHA256 token signatures
- ✅ JWT_SECRET strength validation (at least 32 characters)
- ✅ Bearer token scheme

#### 2. Data encryption:
- ✅ Encryption of sensitive data (Fernet)
- ✅ Password hashing (bcrypt)
- ✅ Secure storage of user names

#### 3. Rate limiting:
```python
# Example limits:
- /auth: 10/minute
- /chat: 10/minute
- /profile: 20/minute
- /admin/*: 10/minute
- /admin/cleanup_chat_history: 1/hour
```

#### 4. Input validation:
- ✅ Pydantic schemas for all input data
- ✅ Sanitization (bleach) to prevent XSS
- ✅ Image size validation (max 10 MB)
- ✅ SQL injection protection (SQLAlchemy ORM)

#### 5. Infrastructure security:
- ✅ Docker isolation of services
- ✅ Health checks (liveness/readiness)
- ✅ Graceful shutdown (SIGTERM handling)
- ✅ Secrets in environment variables

### Production security checklist:

```bash
# 1. Generate secure keys
openssl rand -hex 32  # JWT_SECRET
python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"  # ENCRYPTION_KEY

# 2. Set up HTTPS (through a reverse proxy: nginx/traefik)
# 3. Set up firewall rules
# 4. Restrict access to /admin/* endpoints
# 5. Set up logging and monitoring
# 6. Regular database backups
# 7. Dependency audit (pip-audit, safety)
```

---

## 📈 Scalability

### The current architecture supports:

#### 1. **Horizontal API scaling:**
```bash
# Increase the number of API containers
docker-compose up -d --scale api=4

# Gunicorn already uses 4 worker processes
```

#### 2. **Connection pooling:**
- PostgreSQL: asyncpg with a connection pool
- Redis: connection pool (max 50 connections)

#### 3. **Caching strategy:**
- Redis caching for frequently requested data
- TTL: 600 seconds (configurable)
- Graceful degradation when Redis is unavailable

#### 4. **Circuit breaker pattern:**
```python
# Gemini API circuit breaker:
- Failure threshold: 5 errors
- Timeout: 60 seconds
- Half-open: 1 trial request

# Redis circuit breaker:
- Failure threshold: 3 errors
- Timeout: 30 seconds
```

#### 5. **Database optimization:**
- Indexes on key fields (user_id, timestamp)
- Automatic cleanup of old data (scheduler)
- Slow query monitoring (queries over 1 s are logged)

#### 6. **Async everywhere:**
- Fully asynchronous processing (asyncio)
- Non-blocking I/O
- Concurrent request handling

### Recommendations for high load:

```bash
# 1. Load balancer (nginx/HAProxy)
# 2. Read replicas for PostgreSQL
# 3. Redis Cluster for the cache
# 4. CDN for static files
# 5. Message queue (RabbitMQ/Kafka) for background jobs
# 6. Kubernetes for orchestration
```

More details: [CHANGELOG_SCALABILITY.md](./docs/CHANGELOG_SCALABILITY.md)

---

## 📊 Monitoring and analytics

### Prometheus metrics:

The `/metrics` endpoint exposes:

```
# Custom metrics:
chat_requests_total - total number of chat requests
chat_requests_duration_seconds - request processing time
ai_response_duration_seconds - AI response generation time
tts_generation_duration_seconds - voice generation time
voice_messages_generated_total - number of voice messages

# Standard HTTP metrics (starlette-prometheus):
http_requests_total
http_request_duration_seconds
http_requests_in_progress
```

### DB monitoring:

```bash
# DB metrics endpoint
GET /admin/db_metrics

# Response:
{
  "total_queries": 1543,
  "slow_queries": 3,
  "average_query_time": "0.023s",
  "slow_query_percent": "0.19%",
  "queries": [
    {
      "query": "SELECT * FROM...",
      "duration": "1.234s",
      "timestamp": "2025-10-05 12:00:00"
    }
  ]
}
```

### Scheduler tasks:

Automatic background jobs (APScheduler):

1. **Old message cleanup** - daily at 3:00 UTC
2. **Subscription checks** - every hour
3. **Cache metrics** - every 5 minutes
4. **Cache warm-up** - at startup

```bash
# Scheduler status
GET /admin/scheduler_status

# Response:
{
  "running": true,
  "jobs": [
    {
      "id": "cleanup_messages",
      "next_run": "2025-10-06 03:00:00",
      "status": "scheduled"
    }
  ]
}
```

### Analytics dashboard:

A full set of analytics endpoints:

- **Overview** - overall statistics (DAU, MAU, premium)
- **Users** - distribution by level and subscription
- **Messages** - usage patterns
- **Revenue** - MRR, ARR, churn rate
- **Features** - feature usage
- **Cohort** - retention analysis
- **Funnel** - conversion between levels
- **Activity** - patterns over time
- **Tools** - AI tool usage

More details: [ANALYTICS_GUIDE.md](./docs/ANALYTICS_GUIDE.md)

---

## 💻 Development

### Local development:

```bash
# 1. Create a virtual environment
python -m venv .venv
source .venv/bin/activate  # Linux/Mac
.venv\Scripts\activate     # Windows

# 2. Install dependencies
pip install -r requirements.txt

# 3. Start PostgreSQL and Redis locally
docker-compose up db redis -d

# 4. Apply migrations
alembic upgrade head

# 5. Run the API locally
uvicorn main:app --reload --port 8000

# 6. Run the bot locally (in another terminal)
python -m bot
```

### Creating a new migration:

```bash
# 1. Change server/models.py

# 2. Create the migration
alembic revision --autogenerate -m "Add new column"

# 3. Review the generated migration
cat alembic/versions/<hash>_add_new_column.py

# 4. Apply the migration
alembic upgrade head

# 5. Roll back the migration (if needed)
alembic downgrade -1
```

### Project structure:

```
Malter/
├── alembic/                # Database migrations
│   └── versions/
├── bot/                    # Telegram bot
│   ├── handlers/           # Message handlers
│   ├── services/           # Business logic
│   └── utils/              # Bot utilities
├── server/                 # FastAPI application
│   ├── ai.py               # Gemini integration
│   ├── database.py         # Database operations
│   ├── models.py           # SQLAlchemy models
│   ├── schemas.py          # Pydantic schemas
│   ├── analytics.py        # Analytics queries
│   ├── scheduler.py        # Background tasks
│   ├── tts.py              # Text-to-speech
│   └── relationship_config.py  # Level configuration
├── utils/                  # Shared utilities
│   ├── cache.py            # Redis caching
│   ├── circuit_breaker.py  # Circuit breaker
│   ├── db_monitoring.py    # DB metrics
│   └── encryption.py       # Data encryption
├── prompts/                # AI prompts
├── scripts/                # Utility scripts
├── docs/                   # Guides
├── main.py                 # FastAPI app entry point
├── config.py               # Configuration
├── docker-compose.yml      # Docker orchestration
├── requirements.txt        # Python dependencies
└── .env.example            # Environment template
```

### Code style:

```bash
# Formatting
black .

# Linting
pylint server/ bot/ utils/

# Type checking
mypy server/ bot/ utils/
```

---

## 🐛 Troubleshooting

### Common problems:

#### 1. **Migration error: "Encryption module not available"**

```bash
# Problem: the migration container cannot see the utils module
# Fix: check PYTHONPATH in Dockerfile.migration

# Workaround:
docker-compose exec migration python -c "import sys; print(sys.path)"
```

#### 2. **Redis connection refused**

```bash
# Check Redis status
docker-compose ps redis
docker-compose logs redis

# Restart Redis
docker-compose restart redis

# Check that it is reachable
docker-compose exec api ping redis
```

#### 3. **JWT validation failed**

```bash
# Check JWT_SECRET in .env
# Make sure it is at least 32 characters long

# Generate a new key:
openssl rand -hex 32
```

#### 4. **Gemini API errors**

```bash
# Check the circuit breaker status
curl http://localhost:8000/ready

# The response shows the state:
{
  "gemini": {
    "status": "healthy",
    "circuit_breaker": {
      "state": "CLOSED",
      "failure_count": 0
    }
  }
}

# If "state" is "OPEN", wait 60 seconds for automatic recovery
```

#### 5. **Slow database queries**

```bash
# Check the metrics
curl http://localhost:8000/admin/db_metrics

# If there are many slow queries:
# 1. Check the indexes
# 2. Run the cleanup of old data
POST http://localhost:8000/admin/cleanup_chat_history
```

#### 6. **The bot does not respond**

```bash
# 1. Check the bot logs
docker-compose logs -f bot

# 2. Check the API status
curl http://localhost:8000/health

# 3. Check the token
echo $TELEGRAM_BOT_TOKEN

# 4. Restart the bot
docker-compose restart bot
```

### Logs and debugging:

```bash
# All logs
docker-compose logs -f

# Errors only
docker-compose logs --tail=100 | grep ERROR

# Filter by service
docker-compose logs -f api bot

# Save logs to a file
docker-compose logs > logs_$(date +%Y%m%d_%H%M%S).txt
```

### Performance profiling:

```bash
# Resource monitoring
docker stats

# API metrics
curl http://localhost:8000/metrics | grep http_request_duration

# DB metrics
curl http://localhost:8000/admin/db_metrics

# Cache stats
curl http://localhost:8000/admin/cache_stats
```

---

## 📚 More documentation

- [ANALYTICS_GUIDE.md](./docs/ANALYTICS_GUIDE.md) - analytics guide
- [BACKUP_STRATEGY.md](./docs/BACKUP_STRATEGY.md) - backup strategy
- [EMOTIONAL_MEMORY.md](./docs/EMOTIONAL_MEMORY.md) - emotional memory
- [PROACTIVE_MESSAGES.md](./docs/PROACTIVE_MESSAGES.md) - proactive messages
- [CHANGELOG_SCALABILITY.md](./docs/CHANGELOG_SCALABILITY.md) - scalability changes
- [DEPLOYMENT_UBUNTU_VDS.md](./DEPLOYMENT_UBUNTU_VDS.md) - deployment on an Ubuntu VDS

---

## 👥 Author

- **Alex** - *Initial work*

---

## 🙏 Acknowledgments

- [Google Gemini](https://ai.google.dev/) - AI model
- [FastAPI](https://fastapi.tiangolo.com/) - web framework
- [aiogram](https://docs.aiogram.dev/) - Telegram bot framework
- [SQLAlchemy](https://www.sqlalchemy.org/) - ORM

---

## 📞 Contacts

Telegram bot: [@AlterMaria_bot](https://t.me/AlterMaria_bot)

Project link: [https://github.com/AlexandrLm/Malter](https://github.com/AlexandrLm/Malter)

---

<div align="center">
  <strong>Made with ❤️ using Python and Google Gemini AI</strong>
</div>
