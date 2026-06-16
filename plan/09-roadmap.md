# 09 — Roadmap, Milestones & Task Breakdown

Phased so there's a **working vertical slice early**, then breadth. Each phase has a clear
Definition of Done (DoD). Estimates are rough relative sizing, not commitments.

## Phase 0 — Foundations & spikes (de-risk first)

**Goal:** prove the risky bits and stand up scaffolding across the repos.

- [ ] Scaffold the 5 repos: `fieldlens-mobile`, `fieldlens-api`, `fieldlens-diagnosis`,
      `fieldlens-contracts`, `fieldlens-deploy` — each with `.gitignore` + `.env.example`.
- [ ] `fieldlens-contracts` v0: `Annotation`, `DiagnosticReport`, `DiagnosisRequest`,
      `DiagnosisResult`; installable by api + diagnosis.
- [ ] `fieldlens-deploy/docker-compose.yml` with Postgres + RabbitMQ + `api-web` +
      `api-results` + `diagnosis-worker`; `api-web` `/health` returns ok; RabbitMQ UI reachable.
- [ ] **Messaging spike:** publish a `diagnosis.request` from `api-web`, have
      `diagnosis-worker` consume it and publish a stub `diagnosis.result`, and `api-results`
      consume that. Confirms queues/DLQs/acks end to end with a fake LLM.
- [ ] **LLM spike (`make llm-check`)**: `GET …/models` lists the model; send one sample image
      and confirm multimodal support. **If text-only → swap `LOCAL_MODEL_NAME` and re-test.**
- [ ] **WSL2 networking spike**: phone reaches `http://<LAN_IP>:8000/health` (portproxy or
      mirrored mode confirmed).
- [ ] Expo app boots on the phone, hits `/health`.

**DoD:** an empty app on a real phone reaches `api-web`; a stubbed request flows
`api-web → RabbitMQ → diagnosis-worker → RabbitMQ → api-results`; and the Diagnosis service can
call the local model with a real image.

## Phase 1 — Auth + data layer

- [ ] SQLAlchemy models (users, reports, jobs) + initial Alembic migration.
- [ ] `/auth/register`, `/auth/login`, `/auth/refresh`, `/auth/me` with bcrypt + JWT.
- [ ] Mobile auth screens; SecureStore token storage; auth gate in router; auto-refresh client.

**DoD:** a user can register/login on the phone and stay logged in across restarts.

## Phase 2 — Capture → upload → store + publish (no real AI yet)

- [ ] Camera + library pick; annotation canvas (rect/arrow + labels) + note + domain selector.
- [ ] Client-side compression; Review screen shows original→compressed size.
- [ ] `api-web` `POST /reports` multipart: validation, canonical JPEG, storage volume, DB row,
      job row, **publish `diagnosis.request`**.
- [ ] `api-results` consumes a **stubbed** `diagnosis.result` and writes it back; `GET /jobs/{id}`.
- [ ] `GET /reports`, `GET /reports/{id}`, `GET /reports/{id}/image`.
- [ ] History list + report detail render the stored image + metadata; status transitions
      `processing → done` via the stubbed result.

**DoD:** a photographed, annotated image round-trips through the broker (with a stub diagnosis)
and shows as `done` in history on the phone with its image served back.

## Phase 3 — Real diagnosis service (LLM)

- [ ] `fieldlens-diagnosis`: `llm_client.py` (OpenAI-compatible multimodal call).
- [ ] Domain prompts + annotation burn-in (`annotate.py`); read image from shared volume.
- [ ] `diagnose.py` validate→repair→fallback loop producing a `DiagnosisResult`.
- [ ] Wire the worker: consume `diagnosis.request` → call LLM → publish real `diagnosis.result`;
      manual ack + delivery-limit/DLQ.
- [ ] Report detail polls and renders the real structured report.

**DoD:** submitting an image yields a clean, structured diagnostic report from the real local
model in the UI, and deliberately broken model output still produces a valid fallback report
(no crash, message acked, no queue blockage).

## Phase 4 — Offline & sync

- [ ] SQLite schema (reports/outbox/sync_state) + DAOs; offline-first writes.
- [ ] Sync engine: NetInfo-driven outbox drain; job polling resumes on reconnect.
- [ ] `/sync/push` + `/sync/pull`; upsert by `client_uuid`; soft-delete propagation.
- [ ] Status chips; "pending upload" UX; second-device sync verified.

**DoD:** create reports in airplane mode → they upload automatically on reconnect; a second
login shows the same reports.

## Phase 5 — Hardening & polish

- [ ] Error envelope + global handlers; UI error/empty/loading states everywhere.
- [ ] Upload size/type caps; per-user rate limit on submit; LLM timeouts; reconciler for stuck
      jobs; DLQ alarms verified.
- [ ] Health-domain disclaimer enforcement.
- [ ] Tests: api (auth, upload guards, sync upsert/LWW, idempotent result ingest); diagnosis
      (JSON repair fixtures, message in→out); mobile (compression, outbox state machine).
- [ ] Per-repo READMEs + `fieldlens-deploy` run guide; demo seed script; short demo storyboard.

**DoD:** the robustness checklist in [08-security.md](08-security.md) passes; a cold clone of
all repos + the deploy guide gets the stack running.

## Test plan (cross-cutting)

| Layer | What we test |
|---|---|
| API unit | password hashing/JWT, upload validation (size/type), sync upsert/LWW, idempotent `job_id` result ingest |
| Diagnosis unit | JSON extraction + Pydantic repair on dirty fixtures, fallback report shape |
| Messaging | request published → worker consumes → result published → results-worker persists (stubbed LLM); redelivery + DLQ on poison/timeout |
| Mobile | compression output bounds, outbox state transitions, polling backoff, offline→online drain |
| Manual / E2E | the 8 MVP acceptance steps in [README](README.md#mvp-definition-what-done-means-for-v1) on a real device |

## Definition of Done (project)

All 8 MVP acceptance criteria pass on a real phone over LAN; robustness checklist green;
`.env`-only model swap demonstrated; README reproducible from a clean clone.

## Phase 2+ backlog (explicitly deferred)

- Video capture + server-side keyframe extraction (ffmpeg) → multi-frame prompts.
- SSE/WebSocket live job status (replace polling) — easy since the API already consumes results.
- Scale Diagnosis to N workers / priority routing for high-urgency domains.
- PDF export / shareable report links.
- Cloud deployment (Render/Fly.io free tier) with a swappable hosted-LLM provider + an explicit
  API gateway in front of the services.
- Team/org accounts + roles; OAuth/social login.
- Fine-tuned/custom CV model for a narrow domain (PyTorch) as an alternative AI path.

## Open questions

1. **Model vision support** — you're verifying `docker.io/ai/gemma4:latest`. If text-only,
   pick a vision model; the only change is `LOCAL_MODEL_NAME`. *(Owner: you, Phase 0.)*
2. **WSL networking mode** — portproxy vs mirrored, depending on your Windows build.
   *(Resolved in Phase 0 spike.)*
3. **Annotation richness** — rect+arrow+label is the MVP set; freehand is optional. Confirm
   if you want freehand in v1.
4. **Domains shipped in v1** — plan assumes all three (field-service / agriculture / health
   pre-check). Drop any you don't want in the selector.
