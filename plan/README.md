# FieldLens — Project Plan (Index)

> Intelligent Field Service / Remote Diagnostic mobile app.
> Capture → annotate → AI multimodal diagnosis → structured report → offline-capable sync.

This folder is the complete design for FieldLens **before any code is written**. Read the
docs in order, or jump to what you need. Nothing here is implemented yet — this is the
blueprint we agree on first.

## The one-paragraph summary

A field technician (or grower, or remote-health worker) opens the FieldLens app, photographs
a real-world problem, draws annotations and a short note on the image, and submits it. The
React Native / Expo app compresses the image, attaches GPS + metadata, and either uploads it
immediately or queues it locally when offline. A **Core API service** (FastAPI) stores the
image, creates a **diagnostic job**, and publishes a request onto **RabbitMQ**. A separate,
stateless **Diagnosis service** consumes that request, proxies the image to a **local
multimodal LLM** (Gemma via Docker Model Runner, OpenAI-compatible API), forces **strict,
Pydantic-validated JSON** out of it, and publishes the result back. The API persists it as a
clean diagnostic report — observations, likely causes, severity, step-by-step actions, tools,
follow-ups, confidence — which the mobile app polls for, renders, caches in SQLite, and syncs
across the user's devices over REST.

## Confirmed decisions (from the planning Q&A)

| Decision | Choice | Why |
|---|---|---|
| Repos | **Separate repos; backend split into microservices** | Mobile, API, and Diagnosis evolve/deploy independently |
| Backend topology | **2 services: Core API + Diagnosis**, decoupled via a broker | Isolate the heavy/slow AI work from fast CRUD/auth/sync |
| Message broker | **RabbitMQ** (FastStream / aio-pika), event-driven request→result | Robust, durable, free; true decoupling (no sync HTTP between services) |
| Deployment | **Local dev only** (Docker on WSL2; phone over LAN) | Matches the local LLM at `172.22.208.1`; zero cost |
| LLM | **Local, OpenAI-compatible, model-swappable via `.env`** | `docker.io/ai/gemma4:latest` default; change one env var to swap models |
| Auth & sync | **Self-hosted JWT + Postgres, REST sync** | Fully free, no third party, works offline |
| Media | **Still images only (MVP)** | Cleanest path to a working end-to-end demo |
| Cost | **$0 — everything is free / open-source** | See [10-tech-stack.md](10-tech-stack.md); no paid services |

## Repository layout (separate repos)

| Repo | Role | Owns |
|---|---|---|
| **`fieldlens-mobile`** | Expo / React Native app | UI, SQLite cache, offline outbox |
| **`fieldlens-api`** | Core API service (FastAPI). Two run-modes: `web` (mobile-facing HTTP) + `results-worker` (consumes diagnosis results) | **Postgres**, image storage, auth, jobs, sync |
| **`fieldlens-diagnosis`** | Diagnosis microservice — consumes requests, calls the LLM, validates/repairs JSON, publishes results | *Stateless* (no DB) |
| **`fieldlens-contracts`** | Shared Pydantic schemas: message envelopes + `DiagnosticReport` | The cross-service contract (prevents drift) |
| **`fieldlens-deploy`** | Orchestration: `docker-compose`, RabbitMQ + Postgres, `.env` templates, run scripts — **and this `plan/` folder** | Local dev environment |

> The two backend services share the `DiagnosticReport` and message schemas via the
> `fieldlens-contracts` package (pip-installable from a local path or git), so neither side can
> drift. Rationale and the messaging topology are in [11-messaging.md](11-messaging.md).

## Document map

| # | Doc | What it covers |
|---|---|---|
| 00 | [README.md](README.md) | This index + repo layout + MVP definition + success criteria |
| 01 | [01-product-scope.md](01-product-scope.md) | Personas, user stories, MVP feature list, out-of-scope |
| 02 | [02-architecture.md](02-architecture.md) | Multi-service diagram, data flow, sequence diagrams, WSL2 topology |
| 03 | [03-api-service.md](03-api-service.md) | Core API service: structure, endpoints, schemas, auth, job orchestration |
| 04 | [04-diagnosis-service.md](04-diagnosis-service.md) | Diagnosis microservice: consumer, LLM call, structured-JSON + repair loop |
| 05 | [05-mobile.md](05-mobile.md) | Expo app structure, screens, camera/annotation, compression, offline queue |
| 06 | [06-data-model.md](06-data-model.md) | Postgres schema, mobile SQLite schema, sync protocol & conflict rules |
| 07 | [07-infrastructure.md](07-infrastructure.md) | docker-compose, env vars, WSL2 networking, image storage, run scripts |
| 08 | [08-security.md](08-security.md) | JWT, password hashing, upload safety, broker/service trust, validation |
| 09 | [09-roadmap.md](09-roadmap.md) | Phased milestones, task breakdown, definition of done |
| 10 | [10-tech-stack.md](10-tech-stack.md) | Full dependency list, versions, free/OSS confirmation, alternatives |
| 11 | [11-messaging.md](11-messaging.md) | RabbitMQ topology, message schemas, reliability (acks, DLQ, idempotency) |

## MVP definition (what "done" means for v1)

A v1 is **done** when, on the local network, a user can:

1. Register and log in (JWT-secured).
2. Capture a photo with the device camera and annotate it (boxes/arrows + text note + domain).
3. Submit a diagnostic request that compresses the image client-side and uploads it (with GPS).
4. See a graceful loading state while the Diagnosis service runs the LLM job.
5. Receive a structured diagnostic report rendered cleanly in the UI.
6. View a history list of past reports, cached offline.
7. Create reports **while offline**, which auto-submit on reconnect.
8. Log in on a second device and see the same reports (REST sync).

## Success criteria / "showcase" goals (from the brief)

These are the engineering points the project must visibly demonstrate:

- **Bandwidth discipline:** aggressive client-side image compression before upload.
- **Latency / long-job handling:** async, broker-decoupled job pipeline + graceful loading UX.
- **Offline resilience:** local SQLite cache + outbox queue + auto-sync.
- **Async backend & microservices:** efficient async multipart handling; the slow LLM work is
  isolated in its own service behind RabbitMQ, so it can never block the API.
- **Structured AI output:** strict Pydantic-validated JSON, with a repair loop for bad output.
- **Robustness:** never crash on malformed model output, oversized uploads, network loss, or a
  down service — durable queues + dead-lettering make the pipeline self-healing.

## Open questions still tracked

See the bottom of [09-roadmap.md](09-roadmap.md#open-questions) for the live list. The only
hard external dependency is whether the chosen local model accepts image input — you're
verifying that, and the AI layer is built to swap models via `.env` regardless.
