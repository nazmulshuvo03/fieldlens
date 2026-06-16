# 06 — Data Model & Sync Protocol

> **Ownership:** Postgres is owned **solely by the Core API service** (`fieldlens-api`). The
> Diagnosis service is stateless and touches no tables — it only reads images from the shared
> volume and exchanges messages (see [11-messaging.md](11-messaging.md)). Job rows are created
> by `api-web` and updated by the `results-worker`.

## Postgres (server source of truth)

```mermaid
erDiagram
  USERS ||--o{ REPORTS : owns
  REPORTS ||--|| JOBS : has

  USERS {
    uuid id PK
    text email UK
    text password_hash
    timestamptz created_at
  }
  REPORTS {
    uuid id PK
    uuid user_id FK
    uuid client_uuid UK "idempotency key from device"
    text domain
    text note
    jsonb annotations
    double lat
    double lng
    text image_path
    text status "processing|done|failed"
    text severity "nullable; mirror of result.severity"
    jsonb result "DiagnosticReport JSON; null until done"
    int version
    timestamptz created_at
    timestamptz updated_at
    timestamptz deleted_at "soft delete; null = live"
  }
  JOBS {
    uuid id PK
    uuid report_id FK
    text status "pending|processing|done|failed"
    int attempts
    text model_name "set from DiagnosisResult"
    text error "nullable; from a failed result"
    text raw_output_ref "pointer to retained raw model text"
    timestamptz created_at
    timestamptz finished_at "set by results-worker"
  }
```

Notes:
- **`client_uuid` is unique per user** → upsert target for idempotent, at-least-once uploads.
- **`updated_at`** drives sync; bumped on every mutation (DB trigger or app-layer).
- **`deleted_at`** = soft delete so deletions propagate via pull sync.
- **`version`** increments on each change (supports future conflict detection; LWW for now).
- **`result`** stores the validated `DiagnosticReport` (defined in `fieldlens-contracts`, see
  [04-diagnosis-service.md](04-diagnosis-service.md)); written by the `results-worker` when it
  consumes a `diagnosis.result`. `severity` is denormalized for cheap list rendering/filtering.
- Indexes: `reports(user_id, updated_at)` for pull; `reports(user_id, client_uuid)` unique;
  `jobs(status)` for the reconciler.

Migrations managed by **Alembic**.

## Mobile SQLite (on-device cache + outbox)

```
reports                      -- mirror of server reports, offline-first
  id              TEXT PK    -- = client_uuid (stable across offline→online)
  server_id       TEXT       -- server uuid once known (nullable)
  domain          TEXT
  note            TEXT
  annotations     TEXT       -- JSON
  lat             REAL
  lng             REAL
  local_image_uri TEXT       -- compressed image in app file dir
  status          TEXT       -- queued|uploading|processing|done|failed
  severity        TEXT
  result          TEXT       -- DiagnosticReport JSON, nullable
  created_at      TEXT
  updated_at      TEXT
  deleted_at      TEXT

outbox                       -- pending operations to push
  id              TEXT PK
  op              TEXT       -- create_report | delete_report
  report_id       TEXT       -- FK to reports.id
  attempts        INTEGER
  last_error      TEXT
  created_at      TEXT

sync_state
  key             TEXT PK    -- e.g. 'last_synced_at'
  value           TEXT
```

Design choices:
- The local `id` **is** the `client_uuid` so a report keeps identity through offline→online.
- The compressed image lives on the device filesystem (path in `local_image_uri`), not as a
  blob in SQLite (keeps the DB small/fast).
- `outbox` makes writes durable and retryable; the sync engine drains it.

## Sync protocol

Single-user accounts, low concurrency → **last-write-wins on `updated_at`**, with soft deletes.

**Push** (`POST /sync/push`): device sends report deltas (creates/deletes) it hasn't confirmed.
Server upserts by `(user_id, client_uuid)`; returns accepted ids + server time. (Image bytes
go via the multipart `POST /reports`, not the JSON push — push handles metadata/deletes; the
outbox sequences both so an image upload precedes its metadata confirmation.)

**Pull** (`GET /sync/pull?since=<ts>`): server returns every report for the user with
`updated_at > since` (including soft-deleted ones, so deletions land). Device upserts into
SQLite; deletes where `deleted_at` set; advances `last_synced_at` to the returned `server_time`.

**Conflict rule:** if both sides changed a report, the higher `updated_at` wins
(server clock authoritative via the `server_time` returned on push). Because reports are
effectively append-only (created once, result filled by the server, occasionally deleted),
real conflicts are rare. `version` is stored to enable stricter conflict handling later
without a schema change.

**Job results & sync:** the AI result is produced by the Diagnosis service, persisted by the
API's `results-worker`, and flows to other devices purely through pull sync — devices don't
need to have been online when the job ran. Within the server, the result reaches Postgres only
once per `job_id` (idempotent upsert), even under at-least-once message delivery.

## Data lifecycle

```mermaid
flowchart LR
  C[Create on device\nstatus=queued] --> U[Upload multipart\nstatus=uploading]
  U --> P[Diagnosis service runs\nstatus=processing]
  P --> D[results-worker stores\nstatus=done]
  C -. user deletes .-> X[soft delete\ndeleted_at set] --> S[propagates via pull]
```

## Why not a CRDT / realtime DB?

The brief mentions real-time sync; for a single-user-per-account MVP, REST pull with
`updated_at` watermarks delivers correct multi-device convergence at zero cost and far less
complexity. Realtime (SSE/WebSocket push of changes) is a clean, additive Phase-2 upgrade and
is noted in the [roadmap](09-roadmap.md).
