# Mohamed Yassin Yahyaoui

**Python Backend, Anti-Bot Scraping & Data Pipeline Engineer** — *Sousse, Tunisia (`UTC+1` / CET)*

[![Portfolio & Services](https://img.shields.io/badge/Live_Portfolio_%26_Services-mohamedyassinyahyaoui.github.io-06b6d4?style=flat-square&logo=googlechrome&logoColor=white)](https://mohamedyassinyahyaoui.github.io/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Mohamed_Yassin_Yahyaoui-0077b5?style=flat-square&logo=linkedin)](https://linkedin.com/in/yassin-yahyaoui-331939389/)
[![Email](https://img.shields.io/badge/Email-yassinyahyaoui0000%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:yassinyahyaoui0000@gmail.com)
[![Credly Verified](https://img.shields.io/badge/WorldQuant_University-Data_Science_Verified-f59e0b?style=flat-square)](https://www.credly.com/badges/33947416-472b-48f2-8283-37c9d5d27cf5/linked_in_profile)

---

### Productized Freelance Pilots & Engineering Availability (`2–5 Days` • `UTC+1`)

I build resilient anti-bot web scrapers, scheduled ETL data pipelines, and hardened FastAPI backend services for founders, e-commerce operators, and agencies—with **100% source ownership**, **Docker + Pytest + Loom handoffs**, and **B2B invoicing in USD / EUR / GBP via Payoneer**.

- **Anti-Bot Web Scraping & Clean Data Pipeline (`2–4 Days`):** `curl_cffi` Chrome 120 TLS/JA3 fast-path + automatic Playwright Chromium fallback on HTTP 403, Pydantic v2 validation, DLQ replay, and clean CSV / JSON / DuckDB / PostgreSQL delivery.
- **FastAPI Auth, Caching & Rate-Limiting Hardening (`3–5 Days`):** Multi-tenant PostgreSQL 16 (`asyncpg`) SHA-256 API keys & HS256 JWTs, 2-tier L1/Redis 7 read-through caching, and atomic `INCRBY/EXPIRE` burst protection (`HTTP 429`).
- **Automated Competitor Monitoring & AI Digest (`3–5 Days`):** Scheduled multi-storefront price & stockout delta tracking (`ON CONFLICT DO UPDATE`) + `92.6%` context-pruned Gemini 2.5 Flash or deterministic OLAP summaries pushed to Slack, Email, or Webhook.

👉 **[Explore Services, Sanitized Sample Outputs & Request a Free 10-Row Sample](https://mohamedyassinyahyaoui.github.io/#services)**

---

### Flagship Systems & Verified Benchmarks

#### 1. [StreamPulse](https://github.com/MohamedYassinYahyaoui/Stream_pulse) — Distributed Real-Time Telemetry & Log Ingestion Engine
[![StreamPulse CI](https://github.com/MohamedYassinYahyaoui/Stream_pulse/actions/workflows/ci.yml/badge.svg)](https://github.com/MohamedYassinYahyaoui/Stream_pulse/actions/workflows/ci.yml)
- **Throughput:** **10,635.49 req/sec** across 50,000 events with full PostgreSQL/Redis Auth + Rate-Limiting (`13,075.79 req/sec` raw baseline across 100,000 events, `0%` error rate, 100 keep-alive sockets).
- **Stack:** FastAPI (4 ASGI workers), PostgreSQL 16 (Async SQLAlchemy 2.0), Redis 7, Redpanda (Kafka), AIOKafka, ClickHouse OLAP, Grafana.
- **Engineering Highlights:** SHA-256 API keys & HS256 JWT RBAC, 2-tier L1/Redis auth cache, atomic Redis pipeline rate-limiting, `10,000`-event / `1.0s` ClickHouse micro-batching via `asyncio.to_thread`, post-persistence manual offset commits (`enable_auto_commit=False`), `system_events_dlq` isolation, and **18 Pytest tests** (`15` unit/mock + `3` live-HTTP).
- 📹 **[Watch 90s Architecture & 100k Load-Test Walkthrough](https://www.loom.com/share/1cc9c2674e0b4a73b64ff7489858df0d)**

#### 2. [Automated Competitor Intelligence Engine](https://github.com/MohamedYassinYahyaoui/Automated-Competitor-Intelligence-Engine) — Async Anti-Bot ETL & Columnar OLAP
[![Daily Competitor Intelligence Pipeline](https://github.com/MohamedYassinYahyaoui/Automated-Competitor-Intelligence-Engine/actions/workflows/daily-scraper.yml/badge.svg)](https://github.com/MohamedYassinYahyaoui/Automated-Competitor-Intelligence-Engine/actions/workflows/daily-scraper.yml)
- **Performance:** **0.52s** (`0.517s` median, `2.7 MB RSS`) concurrent multi-brand scrape vs. Playwright's `5.93s` / `344.9 MB RSS` (**11.5x speedup** in `benchmarks/ingestion.json`).
- **Context Pruning:** **92.6% payload reduction** (`184,185 chars` → `13,635 chars` across 30 SKUs) prior to Gemini 2.5 Flash synthesis (with automatic deterministic DuckDB OLAP fallback).
- **Stack:** Python (`asyncio.gather`), `curl_cffi` (`impersonate="chrome120"`), Headless Playwright Chromium, DuckDB, Pydantic v2, FastAPI, GitHub Actions CI/CD.
- **Engineering Highlights:** Two-tier ingestion auto-escalating to Playwright on HTTP 403 Cloudflare challenges, Shopify JSON + Schema.org JSON-LD dual extraction, idempotent `ON CONFLICT(product_id) DO UPDATE` upserts, Dead-Letter Queue CLI replay (`scripts/replay_dlq.py`), and **7 Pytest tests**.
- 📹 **[Watch 90s Architecture & Live Pipeline Walkthrough](https://www.loom.com/share/bb6d64ce11834316989040e831c22e84)**

---

### Core Technical Stack
- **Languages & Validation:** Python 3.11+ (`asyncio`, `multiprocessing`, `ThreadPoolExecutor`), SQL, Pydantic v2, Bash / Shell
- **Backend, Security & Anti-Bot:** FastAPI, REST APIs, SHA-256 API Keys, HS256 JWT, RBAC, `curl_cffi` (TLS/JA3), Playwright Chromium, BeautifulSoup4, Schema.org JSON-LD
- **Databases, Caching & Streaming:** PostgreSQL 16 (Async SQLAlchemy 2.0, `asyncpg`), Redis 7 (Read-Through Cache, Atomic Rate Limiting), Redpanda / Apache Kafka, AIOKafka, ClickHouse OLAP (`MergeTree`), DuckDB, SQLite
- **Infrastructure & Testing:** Docker, Docker Compose, GitHub Actions CI/CD, Pytest (`25+` tests), Grafana, Google Gemini 2.5 Flash API, Linux
