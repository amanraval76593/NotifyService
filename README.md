# NotifyService

> A backend notification delivery system built around queue-driven processing, tenant-aware throttling, retry handling, and persistent delivery state.

NotifyService is not an ecommerce clone or a UI-heavy demo. It is a compact systems project that focuses on a real backend problem: how to accept notification requests quickly, process them asynchronously, protect downstream providers with rate limits, and preserve enough state to debug delivery outcomes.

The project models the kind of infrastructure used behind product alerts, account activity emails, operational notifications, and multi-tenant SaaS messaging.

## Why This Project Stands Out

- API and worker are separated so request intake is not blocked by notification delivery.
- BullMQ and Redis are used for durable background processing, retries, exponential backoff, and worker concurrency.
- PostgreSQL stores notification intent, channel-level delivery status, payloads, attempts, and failed jobs.
- Redis Lua scripting implements atomic token-bucket rate limiting across multiple scopes.
- Zod validates incoming payloads before they enter the queueing pipeline.
- The schema is designed around channels and priorities, making it easier to extend beyond email.

## Core Idea

NotifyService receives a notification request, records it in PostgreSQL, creates channel-specific delivery rows, and enqueues work for asynchronous processing.

The worker consumes queued jobs, checks rate limits, updates delivery state, retries failed jobs, and moves exhausted failures into a dead-letter style table for later inspection.

```text
Client
  |
  v
Express API
  |
  |-- Validate request with Zod
  |-- Store notification + channel rows in PostgreSQL
  |-- Enqueue channel job in BullMQ
  v
Redis Queue
  |
  v
Worker
  |
  |-- Apply Redis Lua token-bucket rate limits
  |-- Process delivery attempt
  |-- Update status: Processing, Success, Retrying, Failed
  |-- Persist final failures for debugging/replay
```

## Tech Stack

| Area | Technology | Why it is used |
| --- | --- | --- |
| Runtime | Node.js | Event-driven backend runtime for API and workers |
| Language | TypeScript | Type safety across request DTOs, services, repositories, and worker payloads |
| API | Express 5 | Lightweight HTTP layer for notification intake |
| Validation | Zod | Runtime validation for channel-specific payloads |
| Queue | BullMQ | Job queue, retries, backoff, concurrency, and worker orchestration |
| Cache / Broker | Redis 7 | Queue backend and token-bucket rate-limit storage |
| Database | PostgreSQL 16 | Persistent notification state, delivery attempts, and failure records |
| SQL Features | UUIDs, JSONB, ENUMs, FK constraints | Strong data modeling for multi-channel notification workflows |
| Rate Limiting | Redis Lua script | Atomic multi-bucket checks and token deduction |
| Local Infra | Docker Compose | Reproducible Postgres and Redis setup |

## Features

- `POST /notification/notify` endpoint for notification initialization.
- Channel-aware request validation.
- Email channel queueing with priority support.
- Notification lifecycle tracking:
  - `Queued`
  - `Processing`
  - `Success`
  - `Retrying`
  - `Failed`
- Retry handling with exponential backoff.
- Failed notification persistence for observability and future replay flows.
- Multi-scope rate limiting:
  - Global channel limit
  - Tenant-level limit
  - Priority-level limit
  - User fatigue limit
- High-priority notifications can bypass user-fatigue throttling.
- Dockerized Redis and PostgreSQL dependencies.

## API Example

```http
POST /notification/notify
Content-Type: application/json
```

```json
{
  "userId": "68f13360-dbcc-439d-b5af-4f9538b7ef31",
  "tenantId": "68f13360-dbcc-439d-b5af-4f9538b7ef31",
  "eventType": "PASSWORD_RESET_REQUESTED",
  "channels": [
    {
      "type": "Email",
      "notifyPriority": "HIGH",
      "payload": {
        "to": "user@example.com",
        "subject": "Reset your password",
        "body": "Use the secure reset link to continue."
      }
    }
  ]
}
```

## Data Model

The PostgreSQL schema is intentionally small but production-minded:

- `notifications` stores the parent notification intent.
- `notifications_channels` stores each channel delivery unit, payload, priority, status, and attempt count.
- `failed_notifications_channels` stores exhausted failures with error details.

The schema uses `pgcrypto` for UUID generation, `JSONB` for channel payloads, and PostgreSQL enums for consistent status, channel, and priority values.

## Rate Limiting Design

The worker uses a Redis-backed token bucket implemented in Lua so multiple bucket checks are performed atomically.

For a single notification, the worker can evaluate:

- Whether the channel has global capacity.
- Whether the tenant has remaining quota.
- Whether the selected priority lane has capacity.
- Whether the user should receive another notification right now.

This is the part of the project that moves it beyond CRUD. The system protects downstream providers and users while still allowing high-priority traffic to move through.

## Project Structure

```text
app/
  api/
    src/
      controller/       HTTP controllers
      service/          Notification orchestration
      repository/       PostgreSQL access
      queues/           BullMQ producers
      middleware/       Validation and error handling
      db_config/        Postgres, Redis, SQL init
      types/            DTO and enum definitions

  worker/
    src/
      processors/       Job processors
      queues/           BullMQ workers
      rateLimiter/      Redis Lua token-bucket implementation
      repository/       Worker-side persistence operations
      config/           Runtime configuration
```

## Getting Started

### 1. Install dependencies

```bash
npm install
```

### 2. Create `.env`

```bash
cp .env.example .env
```

Update `.env` with your local PostgreSQL and Redis credentials before starting the services.

### 3. Start infrastructure

```bash
docker compose up -d
```

PostgreSQL will run on `5433`, Redis will run on `6380`, and the SQL init script will create the required schema.

### 4. Run API and worker

```bash
npm run dev
```

Or run them separately:

```bash
npm run dev:api
npm run dev:worker
```

### 5. Build TypeScript

```bash
npm run build:api
npm run build:worker
```

## Current Implementation Notes

- The email queue and worker flow are implemented.
- SMS request validation exists as an extension point, but SMS processing is not wired into a worker yet.
- The `sendEmail` function is currently a placeholder, which makes it easy to plug in SES, SendGrid, Resend, Nodemailer, or another provider.
- Failed email processing is intentionally persisted so retry exhaustion is visible instead of disappearing into logs.

## What This Demonstrates

This repository highlights backend engineering skills that are useful in real product teams:

- Designing asynchronous workflows instead of coupling everything to HTTP request latency.
- Modeling delivery state in a relational database.
- Using Redis beyond simple caching.
- Implementing atomic rate limiting with Lua.
- Handling retries, backoff, and failure persistence.
- Structuring a TypeScript backend into API, service, repository, queue, and worker layers.
- Thinking about multi-tenant systems, user fatigue, and operational reliability.

## Future Improvements

- Add a real email provider adapter.
- Add SMS and push workers using the same channel abstraction.
- Add an admin endpoint for retrying failed notifications.
- Add tests for validation, repository behavior, and token-bucket edge cases.
- Add queue metrics and observability dashboards.
- Add idempotency keys to make repeated client requests safer.
