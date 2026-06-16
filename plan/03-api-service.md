# 03 — Core API Service (`fieldlens-api`)

The single public entry point and the **only owner** of Postgres + image storage. It handles
auth, reports, sync, and job orchestration — but it does **not** run the LLM. Heavy diagnosis
work is published to RabbitMQ and handled by the separate Diagnosis service
([04-diagnosis-service.md](04-diagnosis-service.md)).

## Two run-modes, one codebase

| Process | Role |
|---|---|
| **`web`** | FastAPI/Uvicorn HTTP server for the mobile app. On submit: validate + store image, create job, **publish** `diagnosis.request`. |
| **`results-worker`** | FastStream consumer of `diagnosis.result`; writes the validated report to Postgres and flips job status. Idempotent on `job_id`. |

Both run from the same repo (shared models, DB session, settings) but as separate containers,
so the HTTP path and the result-ingestion path scale and fail independently. Messaging details
(queues, acks, DLQ) live in [11-messaging.md](11-messaging.md).

## Stack

- **FastAPI** (async) + **Uvicorn** (ASGI).
- **FastStream** (RabbitMQ, on aio-pika) for publish + the results consumer.
- **Pydantic v2** for request/response schemas; **`fieldlens-contracts`** for the shared
  message + `DiagnosticReport` schemas.
- **SQLAlchemy 2.0 (async)** + **asyncpg** + **Alembic**.
- **PyJWT** + **passlib[bcrypt]** for auth.
- **python-multipart** + **Pillow** for upload handling/validation.
- **pytest** + **httpx**/**pytest-asyncio** for tests.

All free / OSS — see [10-tech-stack.md](10-tech-stack.md).

## Project structure (proposed)

```
fieldlens-api/
├─ app/
│  ├─ main.py                # FastAPI app factory (web entrypoint)
│  ├─ consumer.py            # FastStream app (results-worker entrypoint)
│  ├─ config.py              # Settings (pydantic-settings), reads .env
│  ├─ db/{session.py,base.py}
│  ├─ models/{user.py,report.py,job.py}
│  ├─ schemas/{auth.py,report.py,job.py,sync.py}   # HTTP DTOs
│  ├─ api/
│  │  ├─ deps.py             # auth + db-session dependencies
│  │  └─ routes/{auth.py,reports.py,jobs.py,sync.py,health.py}
│  ├─ services/
│  │  ├─ auth_service.py     # hashing, token issue/verify
│  │  ├─ storage.py          # image save/read on the volume
│  │  ├─ jobs.py             # job lifecycle (create, status, mark done/failed)
│  │  └─ publisher.py        # publish diagnosis.request
│  ├─ messaging/
│  │  ├─ broker.py           # RabbitMQ broker config (exchanges/queues)
│  │  └─ results.py          # consume diagnosis.result → persist (idempotent)
│  └─ core/{security.py,errors.py}
├─ alembic/
├─ tests/
├─ pyproject.toml            # depends on fieldlens-contracts
├─ Dockerfile
└─ .env.example
```

`DiagnosticReport`, `DiagnosisRequest`, and `DiagnosisResult` are **imported from
`fieldlens-contracts`**, not redefined here — the API and Diagnosis services share one source
of truth so they cannot drift.

## Async job pipeline (the latency story)

Submitting a diagnosis must return **fast**; the LLM call can take many seconds. The broker
makes this clean:

1. `POST /reports` validates + stores the image, creates `report(status=processing)` +
   `job(pending)`, **publishes** `diagnosis.request`, and returns `{ report_id, job_id }`
   immediately.
2. The **Diagnosis service** consumes the request, runs the LLM, publishes `diagnosis.result`.
3. The **`results-worker`** consumes the result, writes it to Postgres (`job=done|failed`).
4. The phone **polls** `GET /jobs/{job_id}` until terminal.

A small **reconciler** (periodic task in `web` lifespan, or a sweeper) marks jobs `failed` if
they sit in `processing` past a deadline (e.g., Diagnosis down / message dead-lettered) and can
re-publish — so a stuck job never spins forever. See
[11-messaging.md](11-messaging.md#failure-handling).

> Polling is chosen over WebSocket/SSE for MVP simplicity; SSE for live job status is a clean
> Phase-2 enhancement (the API already consumes results centrally, so pushing them is easy).

## API surface (v1)

All non-auth routes require `Authorization: Bearer <jwt>`.

### Auth
| Method | Path | Body | Returns |
|---|---|---|---|
| POST | `/auth/register` | `{ email, password }` | `{ access_token, refresh_token, user }` |
| POST | `/auth/login` | `{ email, password }` | `{ access_token, refresh_token, user }` |
| POST | `/auth/refresh` | `{ refresh_token }` | `{ access_token }` |
| GET | `/auth/me` | — | `{ user }` |

### Reports
| Method | Path | Body | Returns |
|---|---|---|---|
| POST | `/reports` | multipart: `image` file + `metadata` JSON (`client_uuid`, `domain`, `note`, `annotations`, `lat`, `lng`) | `201 { report_id, job_id, status }` |
| GET | `/reports` | query: `since?`, `limit?`, `cursor?` | `{ reports: [...], next_cursor }` |
| GET | `/reports/{id}` | — | `{ report }` |
| DELETE | `/reports/{id}` | — | `204` (soft delete) |
| GET | `/reports/{id}/image` | — | image bytes (auth-checked) |

### Jobs
| Method | Path | Returns |
|---|---|---|
| GET | `/jobs/{job_id}` | `{ status, attempts, error?, result? }` |

### Sync
| Method | Path | Body | Returns |
|---|---|---|---|
| POST | `/sync/push` | `{ changes: [report deltas], last_synced_at }` | `{ accepted: [ids], conflicts: [], server_time }` |
| GET | `/sync/pull` | query: `since` | `{ reports: [...changed since...], server_time }` |

### Health
| Method | Path | Returns |
|---|---|---|
| GET | `/health` | `{ status: "ok" }` (liveness) |
| GET | `/health/ready` | checks DB + RabbitMQ reachability |

OpenAPI docs auto-served at `/docs` and `/redoc`.

## Key HTTP schemas (sketch)

```python
# schemas/report.py
class Annotation(BaseModel):
    kind: Literal["rect", "arrow", "freehand"]
    points: list[tuple[float, float]]   # normalized 0..1 coords
    label: str | None = None

class ReportCreateMeta(BaseModel):
    client_uuid: UUID
    domain: Literal["field_service", "agriculture", "health_precheck"]
    note: str = Field(max_length=2000)
    annotations: list[Annotation] = []
    lat: float | None = None
    lng: float | None = None

class ReportOut(BaseModel):
    id: UUID
    domain: str
    note: str
    status: Literal["processing", "done", "failed"]
    severity: str | None
    result: DiagnosticReport | None      # from fieldlens-contracts
    image_url: str
    created_at: datetime
    updated_at: datetime
```

## Upload handling (multipart, async, safe)

- Accept `multipart/form-data` with one `image` part + one `metadata` (JSON string) part.
- **Stream** the file; enforce a **max size** (`MAX_UPLOAD_BYTES`, e.g. 8 MB) with a streaming
  guard → reject early with `413`.
- **Validate content type** by sniffing magic bytes with Pillow (accept JPEG/PNG/WebP) →
  `415` otherwise.
- **Re-encode** to a canonical JPEG (strip EXIF except orientation), downscale long edge to
  ~1024–1280 px so the Diagnosis service gets a lean image.
- Store under `storage/<user_id>/<report_id>.jpg` on the shared volume; persist only the path.
  The `diagnosis.request` carries this **path reference** (`image_ref`), not the bytes — large
  blobs don't belong on the broker (see [11-messaging.md](11-messaging.md#what-goes-in-a-message)).

## Error model

Single error envelope so the client renders uniformly and never crashes:

```json
{ "error": { "code": "string", "message": "human readable", "details": {} } }
```

Global handlers map: validation → `422`, auth → `401/403`, not found → `404`, oversized →
`413`, unsupported media → `415`. LLM/diagnosis failures don't fail the HTTP request — the
`POST /reports` still returns `201`; failure surfaces later via job status (set by the
results-worker or the reconciler). No unhandled 500s reach the user without the envelope.

## Config (`app/config.py`, via `pydantic-settings`)

```
DATABASE_URL=postgresql+asyncpg://fieldlens:...@db:5432/fieldlens
RABBITMQ_URL=amqp://fieldlens:...@rabbitmq:5672/
JWT_SECRET=...                 # generated; never committed
JWT_ALG=HS256
ACCESS_TOKEN_TTL_MIN=30
REFRESH_TOKEN_TTL_DAYS=30
STORAGE_DIR=/data/storage
MAX_UPLOAD_BYTES=8388608
JOB_PROCESSING_TIMEOUT_S=300   # reconciler marks stuck jobs failed past this
```

Note: the **LLM env vars live in the Diagnosis service**, not here — the API never talks to the
model. See [04-diagnosis-service.md](04-diagnosis-service.md) and
[08-security.md](08-security.md) for secret handling.
