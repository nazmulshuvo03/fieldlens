# 08 — Security & Robustness

Scope-appropriate for a **local-dev** build, but designed so nothing here blocks a later
cloud move. The brief's hard requirement is *robustness* — never crashing on bad input — which
is treated as a security property too.

## Authentication

- **Email + password**, hashed with **bcrypt** (`passlib`). Never store plaintext; never log
  passwords.
- **JWT** access tokens (short TTL, e.g. 30 min) + **refresh** tokens (longer, e.g. 30 days),
  signed `HS256` with a `JWT_SECRET` generated per environment and kept out of git.
- Tokens stored on-device in **expo-secure-store** (Keychain/Keystore), never in plain
  AsyncStorage.
- `/auth/refresh` issues new access tokens; the mobile API client auto-refreshes on `401` then
  retries once.
- Every data route depends on an auth dependency that resolves the current user; all queries
  are **scoped to `user_id`** — a user can only ever read/write their own reports (verified in
  the route, not just by obscurity).

## Upload safety

- **Size cap** enforced while streaming (`MAX_UPLOAD_BYTES`, default 8 MB) → `413` before
  buffering the whole file.
- **Type validation by magic bytes** (Pillow), not the client-supplied content-type → reject
  non-image with `415`.
- **Re-encode** every upload to a canonical JPEG server-side; strip EXIF (except orientation).
  This neutralizes malformed/polyglot images and metadata leakage (incl. GPS embedded in EXIF —
  we keep only the lat/lng the user explicitly consented to send).
- Stored under a per-user path; served only through an **auth-checked** route
  (`GET /reports/{id}/image`) — no public/static directory listing of user images.

## Input validation

- All request bodies are **Pydantic** models; lengths bounded (`note` ≤ 2000 chars, annotation
  counts capped) to prevent abuse.
- The **AI output** is validated by Pydantic before it ever reaches the DB or client — a
  malformed model response can never inject unexpected fields into a report (see the repair/
  fallback loop in [04-diagnosis-service.md](04-diagnosis-service.md)).
- **Inter-service messages** are themselves Pydantic-validated on consume (via the shared
  `fieldlens-contracts` schemas), so a malformed message is rejected to the DLQ rather than
  crashing a worker.
- Raw model output is stored for debugging but **never rendered raw** in the UI (prevents
  prompt-echoed content from being treated as trusted markup).

## Service trust boundary

- **Only `api-web` is exposed to the LAN.** Postgres, RabbitMQ, the `api-results` worker, and
  the `diagnosis-worker` stay on the internal Compose network — the phone can't reach them.
- The mobile app is the only authenticated caller; the two backend services trust each other
  **within** that network and authenticate to RabbitMQ with `RABBITMQ_URL` credentials (not the
  default guest user). The RabbitMQ management UI (`:15672`) is bound to localhost only.
- The Diagnosis service is **stateless and capability-narrow**: it has no DB credentials and a
  **read-only** mount of the image volume, so a compromise there can't mutate user data.

## Secrets handling

- `JWT_SECRET`, `POSTGRES_PASSWORD`, `RABBITMQ_PASSWORD`, and any future keys live only in
  per-service `.env` files that are **gitignored**. Each repo ships a committed `.env.example`
  documenting names with placeholder values.
- The local LLM endpoint needs no key. The `openai` client uses a dummy `api_key`.
- A `.gitignore` covering `.env`, `*.db`, `storage/`, build artifacts, and Expo caches is part
  of Phase 0 in every repo.

## Transport

- Local dev runs over **HTTP on the LAN** (no public exposure). Acceptable for a same-network
  dev/demo setup. The cloud-production path (deferred) would add TLS via a reverse proxy and
  TLS for AMQP — config changes, not code changes.

## Abuse / resource protection

- **Per-user rate limiting** on the expensive `POST /reports` route (e.g. SlowAPI / a simple
  in-memory limiter) so one client can't flood the pipeline. Tunable; off by default in dev if
  it gets in the way.
- The **broker + `prefetch=1`** serialize LLM calls so concurrent submissions can't exhaust
  model memory; excess requests safely buffer in the durable queue instead of overloading.
- Per-call **timeouts** and a **delivery limit → DLQ** prevent a hung model or poison message
  from pinning a worker forever (see [11-messaging.md](11-messaging.md)).

## Health-domain safety

- `health_precheck` reports **must** carry a disclaimer ("informational pre-check, not medical
  advice, consult a professional"). Enforced in the prompt *and* re-asserted server-side if the
  model omits it. The UI shows it prominently.

## Failure-as-a-feature (robustness checklist)

| Failure | Defined behavior |
|---|---|
| Oversized / non-image upload | `413` / `415` with error envelope; client shows a clear message |
| Model returns junk | Repair retry → safe fallback report; job `failed`; UI still renders a report |
| Model/endpoint down | Message redelivered then dead-lettered; reconciler marks job `failed`; user can retry; app stays usable offline |
| Diagnosis worker crashes mid-job | Unacked request redelivered on restart; no job lost |
| API briefly down when result is ready | Result waits durably in `diagnosis.results`; consumed on recovery |
| Duplicate message delivery | results-worker upserts by `job_id`; no double-write |
| Network drop mid-upload | Outbox keeps the item `queued`; auto-retry on reconnect; no data loss |
| Token expired | Silent refresh + retry; only logs out if refresh also fails |
| App killed mid-flow | SQLite + outbox are durable; state restored on relaunch |

Every one of these is exercised in the test plan in [09-roadmap.md](09-roadmap.md).
