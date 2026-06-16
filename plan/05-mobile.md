# 05 — Mobile App (React Native + Expo)

## Stack

- **Expo (managed)** + **React Native** + **TypeScript**.
- **Expo Router** — file-based navigation.
- **expo-camera** — capture; **expo-image-picker** — library pick.
- **expo-image-manipulator** — client-side resize/compress.
- **expo-location** — GPS (permission-gated, optional).
- **expo-sqlite** — offline cache + outbox queue.
- **expo-secure-store** — JWT storage (Keychain/Keystore).
- **@tanstack/react-query** — server state, caching, polling.
- **zustand** — light local/UI state (auth session, sync status).
- **@react-native-community/netinfo** — connectivity events for the sync engine.
- Annotation drawing — **react-native-svg** (+ gesture handler) over a captured-image canvas.

All free / OSS — see [10-tech-stack.md](10-tech-stack.md).

## App structure (proposed)

```
mobile/
├─ app/                         # Expo Router routes
│  ├─ _layout.tsx               # providers: QueryClient, auth gate, sync engine
│  ├─ (auth)/login.tsx
│  ├─ (auth)/register.tsx
│  └─ (app)/
│     ├─ index.tsx              # Reports history list
│     ├─ capture.tsx            # Camera
│     ├─ annotate.tsx           # Annotation canvas + note + domain
│     ├─ review.tsx             # Confirm + submit (shows compression result)
│     └─ report/[id].tsx        # Diagnostic report detail (+ job polling)
├─ src/
│  ├─ api/                      # typed client (fetch wrapper, auth header, refresh)
│  ├─ db/                       # SQLite schema, migrations, DAOs
│  ├─ sync/                     # outbox queue + reconnect sync engine
│  ├─ store/                    # zustand stores
│  ├─ features/                 # camera, annotation, reports, auth components
│  ├─ lib/                      # image compression, permissions, formatting
│  └─ types/                    # shared TS types (mirror fieldlens-contracts / API schemas)
├─ app.json / app.config.ts
└─ package.json
```

## Screen-by-screen

| Screen | Responsibility |
|---|---|
| **Login / Register** | Email+password; on success store tokens in SecureStore, set session in zustand |
| **History (index)** | List of reports from SQLite (offline-first); pull-to-refresh triggers sync; each row shows status chip: `queued` / `processing` / `done` / `failed` |
| **Capture** | `expo-camera` preview, shutter, flip; or "pick from library"; hands the photo URI to Annotate |
| **Annotate** | Show image; draw rect/arrow via SVG + gestures; add labels; free-text note; domain selector |
| **Review** | Show compressed size vs original (bandwidth story made visible); confirm GPS attach; Submit |
| **Report detail** | If `processing`, poll job and show graceful loading skeleton; render `DiagnosticReport` sections; offline → render from cache |

## Client-side image compression (bandwidth story)

Before any upload, in `src/lib/image.ts`:

1. Read captured image.
2. **Resize** so the long edge ≤ ~1280 px (`expo-image-manipulator`).
3. **Re-encode JPEG** at quality ~0.6–0.7.
4. Target output ≤ ~500 KB–1 MB; if still large, step quality down once.
5. Burn-in of annotations can happen client-side for preview, but the **authoritative**
   annotated render is done server-side (so the exact bytes the model sees are controlled).
   The client sends: compressed image + annotation vector data (normalized coords) + note.

The Review screen displays "original X MB → uploading Y KB" to make the optimization visible
(also a nice portfolio detail).

## Offline outbox queue + sync engine

`src/sync/` implements **offline-first writes**:

- Every new report is written to SQLite **first** with a `client_uuid` and `status='queued'`,
  and its compressed image saved to the app's file dir. The UI reflects it immediately.
- An **outbox** table records pending operations (create report, delete report).
- A **sync engine** (subscribed to NetInfo + app-foreground events) drains the outbox oldest-
  first when online: uploads each report (multipart), then begins job polling for it.
- **Pull**: on app open / pull-to-refresh / after push, call `/sync/pull?since=last_synced_at`
  and upsert results into SQLite.
- **At-least-once safety**: server upserts on `client_uuid`, so a retried upload never
  duplicates.

```mermaid
stateDiagram-v2
  [*] --> queued: create offline/online
  queued --> uploading: online & outbox drain
  uploading --> processing: server accepted (job created)
  uploading --> queued: network error (retry later)
  processing --> done: job polled = done
  processing --> failed: job polled = failed
  failed --> processing: user retries
```

## Long-loading UX (latency story)

- Submit returns instantly (job pattern); user is taken to the report detail in a **skeleton/
  loading** state, free to navigate away.
- Job polling via React Query with backoff (e.g., 2 s → 4 s → 8 s, capped), auto-stops on
  `done`/`failed`. Polling pauses when offline and resumes on reconnect.
- History shows live status chips so a slow job is never a "frozen" screen.
- Hard timeout in UI (e.g., if `processing` > N minutes) surfaces a "still working / retry"
  affordance rather than spinning forever.

## State management split

- **zustand**: auth session, connectivity flag, global sync status badge.
- **React Query**: server reads (reports list, report detail, job status) with SQLite-backed
  offline persistence so the cache survives restarts.
- **SQLite**: the durable source of truth on-device (see schema in
  [06-data-model.md](06-data-model.md)).

## Permissions & resilience

- Camera, media library, and location permissions each requested at point-of-use with a
  graceful denied-state (location is fully optional; capture degrades to library pick if
  camera denied).
- Every network action assumes failure is normal: no spinners without a timeout, no
  unhandled promise rejections, all writes durable locally first.

## Network base URL config

The app talks **only** to the Core API service (`api-web`) — never to RabbitMQ or the Diagnosis
service. It reads that base URL from Expo config (`app.config.ts` / `extra`), e.g.
`EXPO_PUBLIC_API_URL=http://192.168.x.y:8000`. This is the **Windows LAN IP** with the
port-proxy in place — see [07-infrastructure.md](07-infrastructure.md). Documented as the one
value a developer sets per machine/network.
