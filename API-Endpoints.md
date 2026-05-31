# API Endpoints

Full reference for every HTTP endpoint SarmaLink-AI exposes.

All endpoints require Supabase authentication via session cookie unless noted otherwise.

---

## `POST /api/ai-chat`

The main chat endpoint. Streams AI responses via Server-Sent Events.

### Request

```http
POST /api/ai-chat
Content-Type: application/json
Cookie: sb-access-token=...
```

Body:

```json
{
  "message": "What's the weather in London?",
  "model": "auto",
  "history": [
    { "role": "user", "content": "Hello" },
    { "role": "assistant", "content": "Hi there!" }
  ],
  "sessionId": "optional-uuid-to-save-to",
  "customInstructions": "optional user preferences",
  "tone": "professional",
  "image": "optional base64 data URL for vision"
}
```

Fields:

| Field | Type | Required | Notes |
|---|---|---|---|
| `message` | string | No | User input. Empty only if `image` or `files` provided |
| `model` | `ModelId` | No | `auto`, `smart`, `reasoner`, `live`, `fast`, `coder`, `vision`. Default: `smart` |
| `history` | array | No | Prior turns for context. Capped at last 50 |
| `sessionId` | uuid | No | If provided, save messages to this session |
| `customInstructions` | string | No | Per-user system prompt additions |
| `tone` | `'professional' \| 'formal' \| 'friendly' \| 'concise'` | No | Tone modifier |
| `image` | string | No | Base64 data URL — auto-routes to Vision |
| `files` | array | No | Uploaded file contents for analysis |

### Response

`200 OK` with `Content-Type: text/event-stream`.

Server-Sent Events with typed payloads:

```
data: {"type":"token","text":"It's "}
data: {"type":"token","text":"currently "}
data: {"type":"thinking","text":"The user wants weather..."}
data: {"type":"auto_routed","to":"live","label":"Live 🔴"}
data: {"type":"sources","sources":[{"title":"Met Office","uri":"https://..."}]}
data: {"type":"usage","promptTokens":2000,"completionTokens":87,"cachedTokens":1800,"cacheHit":true,"backend":"Anthropic Opus 4.7"}
data: {"type":"backend","label":"Gemini 2.5 Flash + Google Search"}
data: {"type":"image","url":"https://..."}
data: {"type":"done","usage":42,"model":"live","tokensOut":87}
```

Event types are defined as a typed union in `lib/streaming/events.ts`, with a serialiser and a validating parser. Clients should ignore any event whose `type` they do not recognise so the protocol can grow without breaking them.

| Type | Description |
|---|---|
| `token` | Visible response text chunk |
| `thinking` | Internal reasoning (separate event so UI can show in collapsed panel) |
| `auto_routed` | Sent when auto mode picked a specific model |
| `sources` | Grounding sources for a Live-mode answer |
| `usage` | Token and prompt-cache accounting, emitted just before `backend` |
| `backend` | Human-readable label of which provider served this response |
| `image` | URL of a generated image (injected into content at end) |
| `done` | Final event with usage/model info |
| `error` | Recoverable error surfaced to the client |

### Errors

- `401 Unauthorized` — no valid session
- `403 Forbidden` — daily quota exhausted for this mode
- `429 Too Many Requests` — all failover providers exhausted
- `500 Internal Server Error` — unexpected failure

Error body:

```json
{ "error": "Daily limit reached for Smart mode" }
```

---

## `GET /api/ai-quota`

Returns the authenticated user's remaining quota for each mode today.

### Request

```http
GET /api/ai-quota
Cookie: sb-access-token=...
```

### Response

```json
{
  "auto": { "used": 42, "limit": 2000, "remaining": 1958 },
  "smart": { "used": 12, "limit": 1000, "remaining": 988 },
  "reasoner": { "used": 3, "limit": 500, "remaining": 497 },
  "live": { "used": 17, "limit": 1000, "remaining": 983 },
  "fast": { "used": 89, "limit": 5000, "remaining": 4911 },
  "coder": { "used": 0, "limit": 800, "remaining": 800 },
  "vision": { "used": 5, "limit": 500, "remaining": 495 }
}
```

---

## `POST /api/images/generate`

Generate an image from a text prompt using FLUX.2 klein.

### Request

```http
POST /api/images/generate
Content-Type: application/json
Cookie: sb-access-token=...
```

Body:

```json
{
  "prompt": "a minimalist logo for a coffee shop",
  "variant": "klein-9b"
}
```

Fields:

| Field | Type | Required | Notes |
|---|---|---|---|
| `prompt` | string | Yes | Image description |
| `variant` | `'klein-9b' \| 'klein-4b'` | No | Model variant. Default: `klein-9b` |

### Response

```json
{
  "ok": true,
  "url": "https://your-account.r2.cloudflarestorage.com/...?X-Amz-...",
  "expiresIn": 604800
}
```

R2 signed URL, valid for 7 days. Save the URL client-side if you need to display after that.

### Errors

- `503 Service Unavailable` — no Cloudflare accounts configured
- `429 Too Many Requests` — all CF accounts exhausted for the day

---

## `POST /api/images/edit`

Edit an existing image with instruction-following AI (FLUX.2 klein).

### Request

```http
POST /api/images/edit
Content-Type: application/json
Cookie: sb-access-token=...
```

Body:

```json
{
  "prompt": "change the background to sunset",
  "image": "base64-data-url",
  "variant": "klein-9b"
}
```

Fields:

| Field | Type | Required | Notes |
|---|---|---|---|
| `prompt` | string | Yes | Edit instruction |
| `image` | string | Yes | Base64 data URL of the source image |
| `variant` | `'klein-9b' \| 'klein-4b'` | No | Default: `klein-9b` |

### Response

Same as `/api/images/generate` — returns an R2 signed URL to the edited image.

### Errors

Same as generate.

---

## `POST /api/attachments/upload`

Upload a file (PDF, Excel, Word, image) for the AI to analyze.

### Request

```http
POST /api/attachments/upload
Content-Type: multipart/form-data
Cookie: sb-access-token=...
```

Form data:

| Field | Type | Required | Notes |
|---|---|---|---|
| `file` | File | Yes | The file to upload. Max 15 MB |
| `sessionId` | string | No | Associate with an existing chat session |

Accepted MIME types:
- `application/pdf`
- `application/vnd.openxmlformats-officedocument.spreadsheetml.sheet` (XLSX)
- `application/vnd.openxmlformats-officedocument.wordprocessingml.document` (DOCX)
- `application/vnd.ms-excel` (XLS)
- `application/msword` (DOC)
- `image/*`

### Response

```json
{
  "ok": true,
  "filename": "report.pdf",
  "size": 1048576,
  "text": "Extracted text content, capped at 15K chars. [TRUNCATED — 48,291 chars dropped]",
  "key": "user-uuid/uploads/timestamp-report.pdf"
}
```

Fields:

- `text` — extracted text ready to inject into the chat context
- `key` — R2 object key if the file was persisted

### Errors

- `413 Payload Too Large` — file exceeds 15 MB
- `415 Unsupported Media Type` — MIME type not allowed

---

## `GET /api/admin/health`

Observability endpoint. Returns per-provider success rates and dead-model detection.

Full docs: [[Observability and Health]]

### Request

```http
GET /api/admin/health
Cookie: sb-access-token=...
```

### Response

See [[Observability and Health]] for the full schema.

### Access control

Requires authenticated session. Admin check via `ADMIN_USER_IDS` or `ADMIN_EMAILS` env vars — if unset the endpoint only requires auth. Add either in production.

Response schema (as of v1.1.0) includes `fallbackUsage` per mode with `stepWinners`, `stepDepthHistogram` (`step1` / `step2to3` / `step4plus`), and `failureRate`. As of v1.3.0 it also includes a `cost` block with `totalEstimatedUsd`, a `paidTurns`/`freeTurns` split, and a per-model `byModel` breakdown. Cached prompt tokens are billed at the cached rate. See [[Observability and Health]] for field meanings.

---

## `GET` / `POST /api/v1/mcp` — MCP tool-call passthrough (v1.3.0+)

Pass tool calls through to a Model Context Protocol server over JSON-RPC 2.0.

### `GET /api/v1/mcp?plugin=<id>`

Calls `tools/list` on the configured MCP server and returns the tools it exposes. The `plugin` query parameter defaults to `mcp-server-toolkit`.

### `POST /api/v1/mcp`

```json
{ "plugin": "mcp-server-toolkit", "tool": "search", "args": { "q": "hello" } }
```

Calls `tools/call` with the given tool name and arguments, returning the structured result. The upstream bearer token is read from the plugin's configured env var (for example `PLUGIN_MCP_SERVER_TOKEN`); no secret is accepted from the caller. The server must be registered with an `mcp` intent and have `PLUGIN_MCP_SERVER_URL` set, otherwise the endpoint returns `503`.

---

## `POST /api/v1/chat/completions` — OpenAI-compatible proxy (v1.1.0+)

Drop-in replacement for `api.openai.com/v1/chat/completions`. Lets third-party tools (Cursor, VS Code AI plugins, AnythingLLM, any OpenAI SDK) use your SarmaLink deployment as their OpenAI backend.

**Opt-in only** — the route returns 404 unless `ENABLE_OPENAI_PROXY=true` is set.

### Auth

```
Authorization: Bearer <any-non-empty-token>
```

The proxy accepts any non-empty bearer. Protect the endpoint behind a firewall or reverse-proxy layer before enabling it in production.

### Request

```http
POST /api/v1/chat/completions
Authorization: Bearer any-token
Content-Type: application/json
```

Body (standard OpenAI chat-completions shape):

```json
{
  "model": "gpt-4o",
  "messages": [
    { "role": "user", "content": "Hello" }
  ],
  "stream": true,
  "max_tokens": 512,
  "temperature": 0.7
}
```

### Model mapping

The `model` field is mapped heuristically to a SarmaLink mode — you don't need to know SarmaLink's internal model names:

| Contains substring | Routes to mode |
|---|---|
| `code`, `coder`, `codestral` | Coder |
| `reason`, `o1`, `o3`, `think` | Reasoner |
| `vision`, `pixtral`, `scout` | Vision |
| `flash`, `fast`, `mini`, `8b` | Fast |
| anything else (`gpt-4o`, `claude-*`, etc.) | Smart |

### Response — streaming

`Content-Type: text/event-stream` with standard OpenAI chunks:

```
data: {"id":"chatcmpl-xxx","object":"chat.completion.chunk","created":1713600000,"model":"gpt-4o","choices":[{"index":0,"delta":{"content":"Hi"},"finish_reason":null}]}

data: {"id":"chatcmpl-xxx","object":"chat.completion.chunk","created":1713600000,"model":"gpt-4o","choices":[{"index":0,"delta":{"content":" there"},"finish_reason":null}]}

data: {"id":"chatcmpl-xxx","object":"chat.completion.chunk","created":1713600000,"model":"gpt-4o","choices":[{"index":0,"delta":{},"finish_reason":"stop"}]}

data: [DONE]
```

SarmaLink-native `thinking` and `backend` events are filtered out so standard OpenAI clients see only visible tokens.

### Response — non-streaming (`stream: false`)

Returns a single JSON body matching OpenAI spec:

```json
{
  "id": "chatcmpl-xxx",
  "object": "chat.completion",
  "created": 1713600000,
  "model": "gpt-4o",
  "choices": [
    { "index": 0, "message": { "role": "assistant", "content": "Hi there" }, "finish_reason": "stop" }
  ],
  "usage": { "prompt_tokens": 0, "completion_tokens": 12, "total_tokens": 12 }
}
```

Prompt-token counting is out of scope for v1.1.0 — `prompt_tokens` is always 0.

### Errors

- `404 Not Found` — `ENABLE_OPENAI_PROXY` is not `"true"`
- `401 Unauthorized` — Authorization header missing or bearer empty
- `503 Service Unavailable` — all providers exhausted. Body follows OpenAI error shape:

  ```json
  { "error": { "message": "All providers exhausted", "type": "service_unavailable", "code": "provider_exhausted" } }
  ```

### Curl example

```bash
curl https://your-deploy.vercel.app/api/v1/chat/completions \
  -H "Authorization: Bearer any-token" \
  -H "Content-Type: application/json" \
  -d '{"model":"gpt-4o","messages":[{"role":"user","content":"hi"}],"stream":true}'
```

### Use cases

- Point Cursor at your deploy as a custom OpenAI endpoint — get zero-cost frontier AI inside your editor
- Configure AnythingLLM with the proxy URL and any bearer — instant local-first RAG stack
- Drop-in replacement in any `openai` Python/JS SDK by changing `base_url`

---

## `POST /api/v1/manus/webhook`

Webhook receiver for Manus task completion callbacks. Verifies the `x-manus-signature` header (HMAC-SHA256, hex) against the raw request body keyed with `MANUS_WEBHOOK_SECRET`, then upserts the result into `manus_tasks` via the Supabase admin client.

Runs on the Node runtime (`runtime = 'nodejs'`) — needs `crypto`.

### Request

```http
POST /api/v1/manus/webhook
Content-Type: application/json
x-manus-signature: <hex HMAC-SHA256 of raw body>
```

Body (Manus payload — fields beyond these pass through into `output` / `artifacts`):

```json
{
  "id": "manus-task-abc123",
  "status": "completed",
  "output": { "result": "..." },
  "artifacts": [{ "url": "...", "name": "..." }]
}
```

### Response

```json
{ "received": true, "id": "manus-task-abc123" }
```

### Errors

- `401 Unauthorized` — signature missing or invalid (only enforced when `MANUS_WEBHOOK_SECRET` is set; unset = accept all, dev only).
- `400 Bad Request` — body is not JSON or `id` is missing.
- `500 Internal Server Error` — Supabase write failed.

### Notes

- Idempotent: repeat webhooks for the same `id` overwrite `status` / `output` / `artifacts`. `received_at` is preserved on first insert; `updated_at` advances on every upsert.
- No bearer auth — Manus authenticates by HMAC. Make sure `MANUS_WEBHOOK_SECRET` is set in production.

---

## `GET /api/v1/manus/tasks/:id`

Retrieve a persisted Manus task by id. Reads from `manus_tasks`.

### Request

```http
GET /api/v1/manus/tasks/manus-task-abc123
```

### Response

```json
{
  "id": "manus-task-abc123",
  "status": "completed",
  "output": { "result": "..." },
  "artifacts": [{ "url": "...", "name": "..." }],
  "received_at": "2026-05-04T10:14:22Z",
  "updated_at": "2026-05-04T10:14:22Z"
}
```

### Errors

- `400 Bad Request` — `id` segment missing.
- `404 Not Found` — task hasn't been received yet (still running, or webhook not configured).
- `500 Internal Server Error` — Supabase read failed.

### Notes

- No auth on the endpoint itself. Manus task ids are not enumerable; if you need session-bound auth wrap this route behind your own check.
- See [[Manus Integration]] for the full sequence and fork setup.

---

## `POST /api/v1/manus`

Create a Manus autonomous task. Dispatches to the Manus API, registers the webhook URL, and returns the task id immediately.

### Request

```json
{ "prompt": "Research five recent papers on diffusion guidance and summarise." }
```

### Response

```json
{ "id": "manus-task-abc123" }
```

Poll completion via `GET /api/v1/manus/tasks/:id` once the webhook has landed (preferred), or `GET /api/v1/manus?id=...` for live status from the Manus API.

---

## `GET /api/v1/plugins`

List every registered plugin from `lib/plugins/index.ts` with its enabled status (driven by whether its endpoint env var is set).

### Response

```json
{
  "plugins": [
    {
      "id": "voice-agent-starter",
      "repo": "https://github.com/sarmakska/voice-agent-starter",
      "purpose": "Real-time voice agent loop. WebRTC + STT/LLM/TTS pipeline.",
      "intents": ["voice"],
      "enabled": false
    }
  ]
}
```

The `/docs` page renders the same data as a styled view with the Manus referral CTA.

---

## `POST /api/v1/plugins/invoke`

Proxy a request to a registered plugin by id. Used internally by the auto-router (see [[Plugin Auto-Routing]]); also callable directly for tools that want explicit dispatch.

### Request

```json
{
  "id": "rag-over-pdf",
  "method": "POST",
  "body": { "prompt": "What does the doc say about retention?" }
}
```

### Response

Plugin response, passed through verbatim. Errors include `404` (unknown id), `412` (plugin disabled — endpoint env var unset), or the plugin's own non-2xx wrapped in `{ ok: false, status, error }`.

---

## Server-Sent Events — implementation notes

The chat endpoint streams responses as SSE. Sample JavaScript client:

```ts
const response = await fetch('/api/ai-chat', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ message: 'Hello', model: 'smart' }),
})

const reader = response.body!.getReader()
const decoder = new TextDecoder()

while (true) {
    const { done, value } = await reader.read()
    if (done) break

    const chunk = decoder.decode(value)
    for (const line of chunk.split('\n')) {
        if (!line.startsWith('data: ')) continue
        const event = JSON.parse(line.slice(6))

        switch (event.type) {
            case 'token':
                process.stdout.write(event.text)
                break
            case 'thinking':
                console.log('[thinking]', event.text)
                break
            case 'backend':
                console.log('Answered by:', event.label)
                break
            case 'done':
                console.log('Finished. Tokens:', event.tokensOut)
                break
        }
    }
}
```

---

## OpenAPI spec

There isn't one yet. If you'd find one useful, [open an issue](https://github.com/sarmakska/sarmalink-ai/issues) and we'll generate one.

---

## See also

- [[Architecture Overview]]
- [[How Failover Works]]
- [[Rate Limits and Quotas]]
- [[Security and Prompt Injection]]
