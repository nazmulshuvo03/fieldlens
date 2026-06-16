# 10 — Tech Stack & Cost Audit

**Bottom line: every component is free / open-source. Projected cost = $0.** No paid SaaS, no
cloud bill (local-only), no model API fees (local model). The table flags the *only* places a
cost could appear and confirms we avoid them.

## Backend — Core API service (`fieldlens-api`)

| Tool | Purpose | License | Cost |
|---|---|---|---|
| Python 3.12 | Language | PSF | Free |
| FastAPI | Web framework | MIT | Free |
| Uvicorn | ASGI server | BSD | Free |
| FastStream | RabbitMQ publish + results consumer (async, Pydantic) | Apache-2.0 | Free |
| aio-pika | Async RabbitMQ client (under FastStream) | Apache-2.0 | Free |
| Pydantic v2 / pydantic-settings | Validation, config | MIT | Free |
| SQLAlchemy 2.0 (async) | ORM | MIT | Free |
| asyncpg | Postgres driver | Apache-2.0 | Free |
| Alembic | Migrations | MIT | Free |
| PyJWT | JWT | MIT | Free |
| passlib[bcrypt] | Password hashing | BSD | Free |
| python-multipart | Multipart parsing | Apache-2.0 | Free |
| Pillow | Image validation/processing | HPND (BSD-like) | Free |
| httpx | Async HTTP / test client | BSD | Free |
| pytest, pytest-asyncio | Testing | MIT | Free |
| APScheduler *(or asyncio loop)* | Stuck-job reconciler | MIT | Free |

## Backend — Diagnosis service (`fieldlens-diagnosis`)

| Tool | Purpose | License | Cost |
|---|---|---|---|
| Python 3.12 + FastStream + aio-pika | Stateless consumer/publisher | PSF/Apache-2.0 | Free |
| openai (SDK) | OpenAI-compatible client → local model | Apache-2.0 | Free (no calls leave the machine) |
| Pillow | Annotation burn-in + image read | HPND | Free |
| Pydantic v2 | Validate model output + messages | MIT | Free |
| pytest | Testing | MIT | Free |

## Shared (`fieldlens-contracts`)

| Tool | Purpose | License | Cost |
|---|---|---|---|
| Pydantic v2 | Shared message + `DiagnosticReport` schemas | MIT | Free |

## Mobile

| Tool | Purpose | License | Cost |
|---|---|---|---|
| Expo (managed) | RN toolchain/runtime | MIT | Free |
| React Native | Mobile framework | MIT | Free |
| TypeScript | Language | Apache-2.0 | Free |
| Expo Router | Navigation | MIT | Free |
| expo-camera | Camera | MIT | Free |
| expo-image-picker | Library pick | MIT | Free |
| expo-image-manipulator | Compression/resize | MIT | Free |
| expo-location | GPS | MIT | Free |
| expo-sqlite | Offline DB | MIT | Free |
| expo-secure-store | Token storage | MIT | Free |
| @tanstack/react-query | Server state/polling | MIT | Free |
| zustand | Local state | MIT | Free |
| @react-native-community/netinfo | Connectivity events | MIT | Free |
| react-native-svg (+ gesture-handler) | Annotation drawing | MIT | Free |

> **Expo note (no cost for our path):** Expo Go and local dev builds are free. EAS Build/Submit
> (Expo's cloud build service) has paid tiers, but we **don't need it** for local dev — local
> builds and Expo Go cover everything. Flagged here per your "tell me about non-free tech" ask.

## Infrastructure / AI

| Tool | Purpose | License | Cost |
|---|---|---|---|
| Docker + Compose | Containerization | Apache-2.0 (engine) | Free |
| Postgres 16 | Database | PostgreSQL License | Free |
| RabbitMQ 3 (management) | Message broker between services | MPL-2.0 | Free |
| Docker Model Runner | Serves the local LLM | Docker | Free (local) |
| Gemma (or swapped model) | Multimodal LLM | Gemma terms / model-specific | Free weights, runs locally |
| MinIO *(optional, off)* | S3-compatible storage | AGPL-3.0 | Free |
| pgAdmin *(optional, off)* | DB UI | PostgreSQL License | Free |

## Cost-risk callouts (and how we avoid each)

| Potential cost | Where it'd come from | Our choice |
|---|---|---|
| Hosted LLM API (GPT-4o/Claude) | Brief lists these as options | **Avoided** — local model via Docker Model Runner |
| Cloud hosting (AWS/Render/Fly) | Brief lists these | **Avoided** — local-only dev (deferred to a later optional phase) |
| Managed auth (Clerk/Supabase) | Brief lists these | **Avoided** — self-hosted JWT + Postgres |
| Object storage (S3) | Image storage | **Avoided** — local Docker volume (MinIO optional, still free) |
| Expo EAS cloud builds | Mobile build/distribution | **Avoided** — Expo Go + local dev builds |

If at any point you *want* one of the paid/managed options (e.g., Clerk for nicer auth UX, or
cloud deploy for a public demo), it's an additive swap behind the existing seams — and I'll
flag the cost before we adopt it.

## Versioning approach

Exact pinned versions are chosen at scaffold time (Phase 0) and locked via `pyproject.toml` /
`package.json` + lockfiles, so the build is reproducible from a clean clone.
