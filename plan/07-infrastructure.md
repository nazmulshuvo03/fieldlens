# 07 — Infrastructure & Local Dev

Everything runs **locally on the WSL2 box**. No cloud, no cost. The orchestration lives in the
**`fieldlens-deploy`** repo, which pulls the two backend service images (built from their own
repos) and stands up the supporting infra.

Moving parts:

1. **Docker Compose** (`fieldlens-deploy`) — Postgres + RabbitMQ + `api-web` + `api-results` +
   `diagnosis-worker` (+ optional pgAdmin).
2. **Docker Model Runner** — the LLM, already running on the host at `172.22.208.1:12434`.
3. **Expo dev server** — runs on the host; the phone connects over LAN.

## Repo ↔ container mapping

| Repo | Container(s) | Command (run-mode) |
|---|---|---|
| `fieldlens-api` | `api-web` | `uvicorn app.main:app` |
| `fieldlens-api` | `api-results` | `faststream run app.consumer:app` (consumes `diagnosis.result`) |
| `fieldlens-diagnosis` | `diagnosis-worker` | `faststream run app.consumer:app` (consumes `diagnosis.request`) |
| — | `db` | `postgres:16` |
| — | `rabbitmq` | `rabbitmq:3-management` |
| `fieldlens-mobile` | *(not containerized)* | `npx expo start` on the host |

`fieldlens-contracts` isn't a container — it's a Python package the api/diagnosis images install
(from a local path or git ref) at build time.

## docker-compose (proposed, in `fieldlens-deploy`)

```yaml
# docker-compose.yml (sketch)
services:
  db:
    image: postgres:16
    environment:
      POSTGRES_USER: fieldlens
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: fieldlens
    volumes: [pgdata:/var/lib/postgresql/data]
    ports: ["5432:5432"]

  rabbitmq:
    image: rabbitmq:3-management
    environment:
      RABBITMQ_DEFAULT_USER: fieldlens
      RABBITMQ_DEFAULT_PASS: ${RABBITMQ_PASSWORD}
    ports: ["5672:5672", "15672:15672"]   # amqp + management UI
    volumes: [rabbitdata:/var/lib/rabbitmq]

  api-web:
    build: ../fieldlens-api
    command: uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
    env_file: ./env/api.env
    depends_on: [db, rabbitmq]
    ports: ["8000:8000"]
    volumes:
      - ../fieldlens-api:/app          # dev hot-reload
      - media:/data/storage            # shared image storage

  api-results:
    build: ../fieldlens-api
    command: faststream run app.consumer:app
    env_file: ./env/api.env
    depends_on: [db, rabbitmq]
    volumes:
      - ../fieldlens-api:/app
      - media:/data/storage

  diagnosis-worker:
    build: ../fieldlens-diagnosis
    command: faststream run app.consumer:app
    env_file: ./env/diagnosis.env
    depends_on: [rabbitmq]
    extra_hosts:
      - "host.docker.internal:host-gateway"   # reach Docker Model Runner on the host
    volumes:
      - ../fieldlens-diagnosis:/app
      - media:/data/storage:ro                 # read-only: it only reads images

volumes:
  pgdata:
  rabbitdata:
  media:
```

Notes:
- In-compose DNS gives services stable hostnames: `db`, `rabbitmq`. No IP juggling.
- The **`diagnosis-worker`** reaches the model at
  `LOCAL_MODEL_BASE_URL=http://172.22.208.1:12434/engines/v1` (WSL→host gateway);
  `host.docker.internal:12434` is wired as a portable fallback.
- The **`media`** volume is shared (api read/write, diagnosis read-only) so a request can carry
  an `image_ref` path instead of bytes (see [11-messaging.md](11-messaging.md#what-goes-in-a-message)).
- **Optional** off-by-default add-on: `pgadmin` (DB UI). Free.

## Environment files

Per-service env, never committed; templated by `.env.example` in each repo:

- `env/api.env` — `DATABASE_URL`, `RABBITMQ_URL`, `JWT_SECRET`, `STORAGE_DIR`,
  `MAX_UPLOAD_BYTES`, `JOB_PROCESSING_TIMEOUT_S`.
- `env/diagnosis.env` — `RABBITMQ_URL`, `STORAGE_DIR`, and the **AI vars**
  (`LOCAL_MODEL_BASE_URL`, `LOCAL_MODEL_NAME`, `LLM_TIMEOUT_S`, `LLM_MAX_REPAIR_RETRIES`). The
  AI vars are the *only* thing you touch to swap models.
- `fieldlens-mobile`: `EXPO_PUBLIC_API_URL=http://<WINDOWS_LAN_IP>:8000` via `app.config.ts`.

Real `.env` files are gitignored (see [08-security.md](08-security.md)).

## The networking hops (WSL2 specifics)

### Hop 1 — Diagnosis → LLM ✅ usually free
Inside WSL/containers, `172.22.208.1` is the host gateway where Docker Model Runner listens.
Verify: `curl http://172.22.208.1:12434/engines/v1/models`. If that IP ever changes,
`host.docker.internal:12434` is the portable alternative.

### Hop 2 — Services ↔ Postgres/RabbitMQ ✅ free
Compose DNS: `db:5432`, `rabbitmq:5672`. Nothing to configure.

### Hop 3 — Phone → `api-web` ⚠️ needs one setup step
WSL2 uses NAT, so `:8000` on WSL isn't automatically reachable at the Windows LAN IP the phone
sees. Two options:

**Option A — port proxy (all WSL2 versions).** Admin PowerShell on Windows:
```powershell
netsh interface portproxy add v4tov4 listenport=8000 listenaddress=0.0.0.0 `
  connectport=8000 connectaddress=$(wsl hostname -I).Trim()
New-NetFirewallRule -DisplayName "FieldLens 8000" -Direction Inbound `
  -LocalPort 8000 -Protocol TCP -Action Allow
```
Then the phone uses `http://<WINDOWS_LAN_IP>:8000`.

**Option B — WSL mirrored networking** (newer Windows). In `%UserProfile%\.wslconfig`:
```ini
[wsl2]
networkingMode=mirrored
```
With mirrored mode, `:8000` is reachable on the LAN IP directly (no portproxy).

> Phone and PC must share the same Wi-Fi/LAN. Uvicorn binds `0.0.0.0` via the compose mapping.
> Only `api-web` is exposed to the LAN — RabbitMQ, the workers, and Postgres stay internal.

## Running it (developer workflow)

A `Makefile` / `scripts/` in `fieldlens-deploy` wraps the common commands:
```
make up         # docker compose up -d (db, rabbitmq, api-web, api-results, diagnosis-worker)
make migrate    # alembic upgrade head (against api-web)
make logs       # tail all service logs
make seed       # optional: create a demo user
make mobile     # cd ../fieldlens-mobile && npx expo start
make down       # stop stack
make llm-check  # curl the model /models endpoint + a tiny image probe
make mq         # open RabbitMQ management UI (http://localhost:15672)
```

Startup order: `make up` → `make migrate` → `make llm-check` → `make mobile`, scan the QR with
Expo Go (or a dev build), ensuring `EXPO_PUBLIC_API_URL` points at the reachable `api-web`.

## Dockerfiles (backend services) — outline

- `python:3.12-slim` base; install deps (incl. `fieldlens-contracts`) from `pyproject.toml`.
- Non-root user; copy app.
- `api-web`: `uvicorn … --reload` (dev); healthcheck hits `/health`.
- `api-results` / `diagnosis-worker`: `faststream run …`; healthcheck via FastStream liveness.

## What is intentionally NOT here

No reverse proxy/gateway, TLS, CDN, autoscaling, managed DB, or clustered RabbitMQ — all of
that is the deferred cloud-production path. The design keeps clean seams (env-driven config,
stateless Diagnosis service, broker-decoupled services) so a later cloud move is mechanical,
not a rewrite. See [09-roadmap.md](09-roadmap.md).
