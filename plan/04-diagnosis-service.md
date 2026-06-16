# 04 — Diagnosis Service (`fieldlens-diagnosis`)

The technical core, isolated as its own **stateless microservice**. It owns no database. Its
entire job: consume a `diagnosis.request` from RabbitMQ, turn the image into **strict,
Pydantic-validated diagnostic JSON** using a **local multimodal LLM**, and publish a
`diagnosis.result`. Because it's separate and stateless, it can crash, restart, be scaled to N
workers, or have its model swapped — none of which touches the Core API.

Design goal: **swap the model by editing `.env`, never the code.**

## Service shape

```mermaid
flowchart LR
  MQ{{RabbitMQ}} -- diagnosis.request --> C[consumer\n FastStream, prefetch=1]
  C --> S[storage: read image_ref]
  S --> P[build prompt + burn-in annotations]
  P --> L[LLM client\n OpenAI-compatible]
  L --> V[extract → Pydantic validate → repair loop]
  V --> R[DiagnosisResult]
  R -- publish diagnosis.result --> MQ
  L -. /chat/completions .-> DMR[(Docker Model Runner\n Gemma)]
```

```
fieldlens-diagnosis/
├─ app/
│  ├─ consumer.py            # FastStream app; subscribes diagnosis.request
│  ├─ config.py              # LLM + broker settings
│  ├─ llm_client.py          # OpenAI-compatible multimodal client
│  ├─ prompts.py             # domain-aware system/user prompts
│  ├─ diagnose.py            # orchestration: prompt → call → validate → repair → result
│  ├─ annotate.py            # burn annotation boxes/arrows onto the image (Pillow)
│  └─ storage.py             # read image from shared volume (or fetch by internal URL)
├─ tests/                    # dirty-output fixtures → valid report or clean fallback
├─ pyproject.toml            # depends on fieldlens-contracts
├─ Dockerfile
└─ .env.example
```

It imports `DiagnosisRequest`, `DiagnosisResult`, and `DiagnosticReport` from
**`fieldlens-contracts`** — the same package the API uses.

## Endpoint & model (from your environment)

```
LOCAL_MODEL_BASE_URL=http://172.22.208.1:12434/engines/v1
LOCAL_MODEL_NAME=docker.io/ai/gemma4:latest
```

Docker Model Runner exposes an OpenAI-compatible surface at `…/engines/v1`, so we use the
standard `openai` Python SDK with `base_url` overridden. If the chosen model can't take images,
pull a vision-capable model and change `LOCAL_MODEL_NAME` — **no other change**.

> Phase-0 reality check (not now): `GET {BASE_URL}/models` to confirm the model is loaded, and
> one tiny image round-trip to confirm multimodal support. If text-only, swap the model name.
> The pipeline below is identical either way.

## Consumer (message in → message out)

```python
# app/consumer.py  (sketch — not final code)
@broker.subscriber("diagnosis.requests")        # durable, prefetch=1, manual ack
@broker.publisher("diagnosis.result")           # routing key for results
async def handle(req: DiagnosisRequest) -> DiagnosisResult:
    image_b64 = await storage.read_b64(req.image_ref)        # from shared volume
    image_b64 = annotate.burn_in(image_b64, req.annotations) # boxes/arrows on the image
    report = await diagnose(image_b64, req.domain, req.note, req.annotations)
    return DiagnosisResult(job_id=req.job_id, report_id=req.report_id,
                           status="done", report=report, model_name=settings.LOCAL_MODEL_NAME)
    # on unrecoverable failure → status="failed", report=safe_fallback(), error=...
```

`prefetch=1` so one heavy job runs at a time (matches a single local model); ack only after a
result is published (at-least-once). Reliability/DLQ details in
[11-messaging.md](11-messaging.md).

## LLM client (OpenAI-compatible, multimodal)

```python
# app/llm_client.py  (sketch)
from openai import AsyncOpenAI
client = AsyncOpenAI(base_url=settings.LOCAL_MODEL_BASE_URL, api_key="not-needed-local")

async def call(image_b64: str, system_prompt: str, user_prompt: str) -> str:
    resp = await client.chat.completions.create(
        model=settings.LOCAL_MODEL_NAME,
        messages=[
            {"role": "system", "content": system_prompt},
            {"role": "user", "content": [
                {"type": "text", "text": user_prompt},
                {"type": "image_url",
                 "image_url": {"url": f"data:image/jpeg;base64,{image_b64}"}},
            ]},
        ],
        temperature=0.2,
        timeout=settings.LLM_TIMEOUT_S,
        # response_format={"type": "json_object"}  # only if the server honors it
    )
    return resp.choices[0].message.content
```

- Image sent as a **base64 data URI** in an `image_url` block — the OpenAI-vision shape DMR
  accepts.
- `api_key` is a dummy; the local server doesn't auth.
- Low `temperature` for deterministic, structured answers.
- `response_format=json_object` is **attempted, not relied upon** — correctness comes from
  validation + repair, not from trusting the server to honor a schema.

## The strict output contract (in `fieldlens-contracts`)

```python
class Likelihood(str, Enum): high="high"; medium="medium"; low="low"
class Severity(str, Enum):
    info="info"; low="low"; medium="medium"; high="high"; critical="critical"

class Cause(BaseModel):
    name: str
    likelihood: Likelihood
    rationale: str

class ActionStep(BaseModel):
    order: int
    instruction: str
    caution: str | None = None

class DiagnosticReport(BaseModel):
    title: str
    summary: str
    observations: list[str]            # what the model sees in the image
    likely_causes: list[Cause]
    severity: Severity
    recommended_actions: list[ActionStep]
    required_tools: list[str] = []
    follow_up_questions: list[str] = []
    confidence: float = Field(ge=0.0, le=1.0)
    disclaimer: str                    # always present; mandatory for health domain
```

Shared by the Diagnosis service (produces + validates it) and the API (`ReportOut.result`).
The mobile UI renders straight off these fields.

## Prompt design

**System prompt** (domain-parameterized): role + strict-JSON requirement + domain framing.

```
You are FieldLens, an expert {DOMAIN_ROLE}. You analyze a single annotated photograph of a
real-world issue and produce a structured diagnostic report.

Rules:
- Respond with ONE JSON object ONLY. No prose, no markdown fences, no commentary.
- The JSON MUST match this schema exactly: {SCHEMA_JSON}
- Base observations strictly on what is visible. If unsure, lower `confidence` and add
  `follow_up_questions`. Never fabricate certainty.
- `disclaimer` is required. For health_precheck it MUST state this is not medical advice and
  to seek a professional.
```

`{DOMAIN_ROLE}`: `field_service` → "field-service / equipment repair technician";
`agriculture` → "agronomist / plant pathologist"; `health_precheck` → "first-line health
triage assistant (NOT a doctor)".

**User prompt:** the user's `note`, the selected domain, the annotation labels (so the model
knows what the boxes/arrows point at), and an instruction to attend to the annotated regions.
The annotated image is the attached `image_url`.

> Annotations are **burned onto** the image server-side (boxes/arrows drawn into the JPEG via
> Pillow) *and* passed as text labels — belt and suspenders so the model literally sees them.

## Structured-output enforcement: validate → repair → fallback

Local models sometimes wrap JSON in prose, add trailing commas, or miss fields. Handled
deterministically:

```mermaid
flowchart TD
  A[Call model] --> B[Extract JSON\n strip fences, grab outermost braces]
  B --> C{Pydantic validate}
  C -- ok --> D[DiagnosticReport]
  C -- fail --> E{repair retries left?}
  E -- yes --> F[Re-prompt: 'Your last output was invalid:\n<errors>. Return ONLY valid JSON\n matching the schema.'] --> B
  E -- no --> G[Safe fallback report\n confidence=0.0, status=failed]
  G --> D
```

- **Extraction** is forgiving: strip ```` ```json ```` fences, parse the outermost `{ … }`.
- **Validation** is strict Pydantic — the source of truth.
- **Repair** re-prompts once (`LLM_MAX_REPAIR_RETRIES`) with the exact Pydantic errors fed
  back; fixes the vast majority of local-model slips.
- **Fallback**: if still invalid, publish a *valid* `DiagnosisResult` with `status="failed"`,
  a `DiagnosticReport` whose `summary` explains no structured result was possible,
  `confidence=0.0`, and the raw output retained in `error`/`raw_output_ref`. **The UI always
  receives a well-formed report** — the "never crash on bad model output" guarantee.

## Timeouts, retries, resource safety

- Per-call timeout `LLM_TIMEOUT_S` (default 120 s) — local inference is slow.
- `prefetch=1` serializes load so concurrent submissions don't thrash the model.
- Images already downscaled by the API (long edge ~1024–1280 px) → smaller prompts, faster
  inference.
- All raw model output is retained for debugging (via the result message / API), never shown
  raw to users.

## Config (`app/config.py`)

```
RABBITMQ_URL=amqp://fieldlens:...@rabbitmq:5672/
STORAGE_DIR=/data/storage                # shared volume, read-only mount
LOCAL_MODEL_BASE_URL=http://172.22.208.1:12434/engines/v1
LOCAL_MODEL_NAME=docker.io/ai/gemma4:latest
LLM_TIMEOUT_S=120
LLM_MAX_REPAIR_RETRIES=1
```

## Model-swap procedure (the payoff)

1. `docker model pull <new-model>` (or however DMR loads it).
2. Set `LOCAL_MODEL_NAME=<new-model>` in the Diagnosis service `.env`.
3. Restart only the `diagnosis` container.

No code change, and the API/mobile are untouched. If a future model reliably supports
JSON-schema/function-calling, we can opt into `response_format`/tools as an *optimization*
while keeping the repair loop as the safety net.

## Testing the Diagnosis service

- **Unit:** JSON extraction + validation against dirty-output fixtures (fenced, prose-wrapped,
  trailing commas, missing fields) → each yields a valid report or a clean fallback.
- **Contract:** a recorded/mock model response asserts `DiagnosticReport` parses; message
  envelopes validated against `fieldlens-contracts`.
- **Messaging:** publish a `diagnosis.request` to a test queue, assert a well-formed
  `diagnosis.result` comes out (with a stubbed LLM).
- **Smoke (manual, Phase 0):** real call to the local endpoint with a sample image.
