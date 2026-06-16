# 11 — Messaging (RabbitMQ) & Service Contracts

RabbitMQ is the seam that decouples the **Core API service** from the **Diagnosis service**.
The flow is event-driven request→result: neither service ever calls the other over HTTP, so
the slow LLM work can never block the API, and either side can restart independently.

- **Broker:** RabbitMQ (free/OSS), `rabbitmq:3-management` image (management UI on `:15672`).
- **Client:** **FastStream** (async, Pydantic-validated messages, FastAPI-friendly) — built on
  **aio-pika** for RabbitMQ, so we get robust plumbing with minimal boilerplate.

## Topology

```mermaid
flowchart LR
  APIw[API web] -- publish\n routing: diagnosis.request --> X{{exchange: fieldlens\n type: topic}}
  X -- diagnosis.request --> Q1[(queue: diagnosis.requests\n durable, quorum)]
  Q1 --> DG[Diagnosis worker\n prefetch=1, manual ack]
  DG -- publish\n routing: diagnosis.result --> X
  X -- diagnosis.result --> Q2[(queue: diagnosis.results\n durable, quorum)]
  Q2 --> RW[API results-worker\n idempotent on job_id]
  Q1 -. dead-letter .-> DLQ1[(diagnosis.requests.dlq)]
  Q2 -. dead-letter .-> DLQ2[(diagnosis.results.dlq)]
```

| Object | Name | Notes |
|---|---|---|
| Exchange | `fieldlens` | `topic` type; both routing keys flow through it |
| Queue | `diagnosis.requests` | durable/quorum; bound to `diagnosis.request`; consumed by Diagnosis |
| Queue | `diagnosis.results` | durable/quorum; bound to `diagnosis.result`; consumed by API results-worker |
| DLQ | `diagnosis.requests.dlq` | poison/exhausted-retry requests land here for inspection |
| DLQ | `diagnosis.results.dlq` | poison results (e.g., unknown `job_id`) land here |

- **Durable + persistent** messages (`delivery_mode=2`) and **quorum queues** so nothing is
  lost across a broker restart.
- **Publisher confirms** on both publishers so the API knows a request was safely enqueued
  before returning `201` (and the Diagnosis worker knows a result was enqueued before acking
  the request).
- **`prefetch=1`** on the Diagnosis worker: one heavy LLM job at a time (tunable for >1 worker).

## Message schemas (`fieldlens-contracts`)

Both services import these — one source of truth, no drift. Versioned with a `schema_version`
field so future changes are detectable.

```python
class DiagnosisRequest(BaseModel):
    schema_version: int = 1
    job_id: UUID
    report_id: UUID
    user_id: UUID
    domain: Literal["field_service", "agriculture", "health_precheck"]
    note: str
    annotations: list[Annotation]
    image_ref: str            # path on the shared volume (NOT the bytes)
    attempt: int = 1

class DiagnosisResult(BaseModel):
    schema_version: int = 1
    job_id: UUID
    report_id: UUID
    status: Literal["done", "failed"]
    report: DiagnosticReport | None   # present when done (and on fallback)
    error: str | None = None
    model_name: str
    raw_output_ref: str | None = None # pointer to retained raw model text, for debugging
```

`Annotation` and `DiagnosticReport` also live in `fieldlens-contracts` (shared with the API's
HTTP DTOs and the mobile types mirror them).

## What goes in a message

**References, not blobs.** The image stays on the shared storage volume; the request carries
`image_ref` (a path). RabbitMQ is a control-plane for small JSON messages, not a file store —
putting multi-MB base64 on the broker would bloat memory and hurt throughput.

> Local-dev choice: both services mount the same `media` volume, so `image_ref` is a path.
> **Distributed alternative** (documented for a future multi-host deploy): the Diagnosis
> service fetches the image from an internal, signed API URL instead of a shared mount — only
> `storage.py` changes.

## Reliability & failure handling

| Scenario | Behavior |
|---|---|
| Diagnosis worker crashes mid-job | Request was never acked → RabbitMQ redelivers on restart. No loss. |
| LLM returns junk | Repair loop → safe fallback `DiagnosisResult(status=failed)` still published. Request acked. |
| LLM endpoint down / timeout | Worker raises; message redelivered up to a delivery limit, then dead-lettered. |
| Poison message (unparseable) | Rejected → DLQ; never blocks the queue. Alarmed via the management UI. |
| Result for unknown `job_id` | results-worker logs + dead-letters it; no crash. |
| Duplicate delivery (at-least-once) | results-worker **upserts by `job_id`**; second write is a no-op. |
| Job stuck in `processing` | API **reconciler** marks it `failed` past `JOB_PROCESSING_TIMEOUT_S` and may re-publish. The UI never spins forever. |

**Retry policy:** quorum-queue `delivery-limit` (e.g. 3) bounds redeliveries; exhausted
messages dead-letter. The `attempt` field lets a re-published request carry its count.

**Idempotency keys:** `job_id` end to end. The request is created once per job; the result is
written once per `job_id`. This is what makes at-least-once delivery safe.

## Why event-driven results (not an HTTP callback)

The Diagnosis service publishing to `diagnosis.results` (rather than calling an API endpoint
back) keeps it **fully decoupled and stateless**: it needs no knowledge of the API's address,
auth, or availability. The API consumes results on its own schedule, and the broker buffers if
the API is briefly down. This is the cleaner microservice boundary and a better showcase of the
broker's value.

## Local broker setup

RabbitMQ runs as a Compose service with the management UI; queues/exchanges/DLQs are declared
**on startup by the services themselves** (FastStream declares them idempotently) — no manual
console steps. Credentials come from `.env` (`RABBITMQ_URL`), never committed. See
[07-infrastructure.md](07-infrastructure.md) and [08-security.md](08-security.md).

## Scale-up path (documented, not built)

- Run **N Diagnosis workers** for more throughput (raise `prefetch` / add replicas) — the
  queue load-balances automatically.
- Add a **priority** or per-domain routing key if some diagnoses must jump the queue.
- Swap the shared volume for internal signed-URL fetches to run services on different hosts.

None of these change the message contracts, so they're additive.
