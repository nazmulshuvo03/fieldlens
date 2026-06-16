# 02 — Architecture

## System overview (microservices)

Three deployables: the **mobile app**, the **Core API service**, and the **Diagnosis
service**. The two backend services never call each other synchronously — they're decoupled by
**RabbitMQ** with an event-driven request→result flow.

```mermaid
flowchart LR
  subgraph Phone["📱 Mobile (LAN)"]
    UI[Expo / RN app]
    SQL[(SQLite cache + outbox)]
    UI --- SQL
  end

  subgraph WSL["🖥️ WSL2 host (Docker Compose)"]
    subgraph API["fieldlens-api"]
      WEB[FastAPI web\n auth · reports · sync · jobs]
      RW[results-worker\n consumes diagnosis.result]
    end
    PG[(Postgres)]
    VOL[[Image storage volume]]
    MQ{{RabbitMQ}}
    subgraph DIAG["fieldlens-diagnosis"]
      DW[worker\n consumes diagnosis.request]
    end
    subgraph DMR["Docker Model Runner"]
      LLM[Gemma multimodal\n OpenAI-compatible API]
    end
    WEB --- PG
    RW --- PG
    WEB --- VOL
    DW --- VOL
    WEB -- publish diagnosis.request --> MQ
    MQ -- diagnosis.request --> DW
    DW -- publish diagnosis.result --> MQ
    MQ -- diagnosis.result --> RW
    DW -- OpenAI-compatible /chat/completions --> LLM
  end

  UI -- HTTPS/JSON + multipart --> WEB
```

- **Mobile** holds all UI, a SQLite cache, and an **outbox** for offline writes. It talks
  **only** to the Core API service — never to RabbitMQ, the Diagnosis service, or the LLM.
- **Core API service (`fieldlens-api`)** is the single public entry point and the only owner of
  Postgres + image storage. It runs two processes from one codebase:
  - `web` — FastAPI HTTP for the phone; on submit it stores the image, creates a job, and
    **publishes** a `diagnosis.request`.
  - `results-worker` — consumes `diagnosis.result` and writes the validated report to Postgres.
- **Diagnosis service (`fieldlens-diagnosis`)** is **stateless** (no DB). It consumes
  `diagnosis.request`, calls the local LLM, validates/repairs the JSON, and **publishes** a
  `diagnosis.result`. It can crash, restart, or scale without touching the API.
- **RabbitMQ** is the decoupling seam: durable queues, publisher confirms, manual acks, and a
  dead-letter queue make the pipeline at-least-once and self-healing. Full topology in
  [11-messaging.md](11-messaging.md).
- **LLM** runs in Docker Model Runner on the host (`172.22.208.1:12434`); only the Diagnosis
  service talks to it.

## Why this shape

| Constraint (from brief) | Architectural response |
|---|---|
| Cellular bandwidth | Compress on-device; backend stores once and reuses; no re-upload on retry |
| Battery | No on-device inference; thin client; minimal background polling |
| Network latency / long jobs | **Broker-decoupled async pipeline**: submit returns fast with `job_id`; phone polls |
| Offline scenarios | SQLite cache + outbox queue + reconnect sync |
| Heavy multipart payloads | FastAPI async multipart streaming; size/type guards in the API service |
| Secure proxy to AI | Only the Diagnosis service reaches the LLM; mobile is two hops removed |
| Isolate heavy AI work | Separate stateless service + queue → LLM load never blocks auth/CRUD/sync |
| Strict structured output | Pydantic-validated JSON + repair loop in the Diagnosis service |
| Don't crash on bad output / outages | Validation + fallback report; durable queues + DLQ; every layer fails soft |

## End-to-end data flow (happy path, online)

```mermaid
sequenceDiagram
  participant App as Expo app
  participant API as API web
  participant DB as Postgres
  participant MQ as RabbitMQ
  participant DG as Diagnosis worker
  participant LLM as Local Gemma
  participant RW as API results-worker

  App->>App: Capture + annotate + compress
  App->>API: POST /reports (multipart: image + metadata + client_uuid) [JWT]
  API->>API: Validate size/type; persist image to volume
  API->>DB: INSERT report(status=processing) + job(pending)
  API->>MQ: publish diagnosis.request { job_id, report_id, image_ref, domain, note, annotations }
  API-->>App: 201 { report_id, job_id, status: processing }
  App->>App: Show loading; cache report locally
  MQ->>DG: deliver diagnosis.request (prefetch=1, manual ack)
  DG->>LLM: chat/completions (image + structured prompt)
  LLM-->>DG: model output (text)
  DG->>DG: extract → Pydantic validate → (repair re-prompt if needed)
  DG->>MQ: publish diagnosis.result { job_id, status, report|error }
  DG->>MQ: ack diagnosis.request
  MQ->>RW: deliver diagnosis.result
  RW->>DB: UPDATE job=done, report.result=validated JSON (idempotent on job_id)
  RW->>MQ: ack diagnosis.result
  loop poll until done
    App->>API: GET /jobs/{job_id} [JWT]
    API-->>App: { status, result? }
  end
  App->>App: Render diagnostic report; update SQLite
```

## Failure & retry (why the broker matters)

```mermaid
sequenceDiagram
  participant MQ as RabbitMQ
  participant DG as Diagnosis worker
  Note over DG: crashes mid-job (no ack sent)
  MQ->>MQ: unacked msg re-queued (delivery still owed)
  MQ->>DG: redeliver on restart
  Note over DG: LLM persistently fails / poison message
  DG->>MQ: reject after max attempts
  MQ->>MQ: route to diagnosis.requests.dlq (dead letter)
  Note over MQ: op can inspect DLQ; job marked failed via a timeout/fallback result
```

Because requests are durable and acked only on success, a Diagnosis crash never loses a job;
because results are idempotent on `job_id`, a duplicate delivery never double-writes. Details
in [11-messaging.md](11-messaging.md).

## Offline → reconnect (mobile)

```mermaid
sequenceDiagram
  participant App as Expo app
  participant Q as SQLite outbox
  participant API as API web
  Note over App: No connectivity
  App->>Q: Enqueue report (status=queued, local image)
  App->>App: Show "pending upload" in history
  Note over App: Connectivity restored (NetInfo)
  loop drain queue oldest-first
    App->>API: POST /reports (multipart) [JWT]
    API-->>App: 201 { report_id, job_id }
    App->>Q: mark uploaded; begin job polling
  end
```

## Sync model (multi-device)

Pull-based, `updated_at`-watermarked, last-write-wins (single-user accounts → low conflict).
Owned entirely by the Core API service. Fields and conflict rules in
[06-data-model.md](06-data-model.md).

```mermaid
sequenceDiagram
  participant App as Device B
  participant API as API web
  App->>API: POST /sync/push { changes since last_synced_at } [JWT]
  API-->>App: { accepted, server_time }
  App->>API: GET /sync/pull?since=last_synced_at [JWT]
  API-->>App: { reports: [...changed...], server_time }
  App->>App: upsert into SQLite; set last_synced_at = server_time
```

## Network topology (local dev, WSL2)

```
┌─────────────────────────────────────────────────────────────────────┐
│ Windows host (LAN IP e.g. 192.168.x.y)                                │
│   Phone ── Wi-Fi LAN ──► 192.168.x.y:8000  (port-proxied to WSL)      │
│                              │                                        │
│   ┌──────────────────────────┼──────────────────────────────────┐    │
│   │ WSL2 (Docker Compose)     ▼                                   │    │
│   │   api-web :8000 ─┬─► Postgres :5432                           │    │
│   │                  ├─► RabbitMQ :5672 (mgmt UI :15672)          │    │
│   │   api-results ───┘        ▲                                   │    │
│   │   diagnosis-worker ───────┘   └─► 172.22.208.1:12434 (LLM,    │    │
│   │                                    Docker Model Runner)       │    │
│   └────────────────────────────────────────────────────────────────┘ │
└───────────────────────────────────────────────────────────────────────┘
```

Hops to get right (commands in [07-infrastructure.md](07-infrastructure.md)):
1. **Diagnosis → LLM:** `LOCAL_MODEL_BASE_URL=http://172.22.208.1:12434/engines/v1` (WSL→host
   gateway). Already provided.
2. **Services ↔ infra:** in-compose DNS (`db`, `rabbitmq`) — no setup.
3. **Phone → API:** phone hits the Windows LAN IP; WSL2 NAT means a `netsh portproxy` rule
   (or mirrored networking) forwards Windows `:8000` → WSL `:8000`.

## Architectural principles

- **Thin, dumb client / smart services.** The phone never holds secrets or model logic.
- **One owner per data store.** Only the API service touches Postgres/storage; Diagnosis is
  stateless. No shared-DB coupling between services (they share a *schema package*, not tables).
- **Decouple the slow path.** Heavy LLM work lives behind a durable queue; the API stays fast.
- **Idempotent, UUID/job-keyed writes.** Offline retries and at-least-once delivery never
  duplicate (`client_uuid` for reports, `job_id` for results).
- **Everything fails soft.** Each boundary (upload, publish, model call, parse, consume, sync)
  has a defined degraded state — never an unhandled crash.
- **Config over code for the model.** Model identity + endpoint are env-driven.
