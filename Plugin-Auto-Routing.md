# Plugin Auto-Routing

Intent-based pre-LLM dispatch. When enabled, the first user message is scanned for keyword patterns. If a pattern matches and the target plugin is configured, the plugin handles the request and its reply is returned as a synthetic assistant message — the LLM is never called for that turn.

The point: keep specialised work (voice loops, evals, RAG, OCR, durable workflows) on the project that's actually built for it, instead of paying LLM tokens for something a sibling repo already does better.

> **Source:** [`lib/services/plugin-autorouter.ts`](https://github.com/sarmakska/Sarmalink-ai/blob/main/lib/services/plugin-autorouter.ts)

---

## When the router fires

It fires before any provider failover step, on the user message of the current turn. Three gates must all open:

1. `process.env.ENABLE_PLUGIN_AUTOROUTE === 'true'` — off by default.
2. The message matches one of the regex rules below.
3. The matched plugin's `enabled` flag is `true` in the registry, which is set by whether its endpoint env var is present.

If any gate fails, `tryPluginAutoRoute()` returns `{ matched: false }` and the caller falls through to the normal LLM path. There is no failure mode where the user sees an error from auto-routing — a plugin that 5xx's just falls through.

---

## Keyword map

Order matters: more specific rules fire first. From `RULES` in `plugin-autorouter.ts`:

| Pattern (regex, case-insensitive)                                        | Intent     | Plugin                  |
| ------------------------------------------------------------------------ | ---------- | ----------------------- |
| `research / investigate / look up / find out / web search for / deep research` | `browse`   | `agent-orchestrator`    |
| `manus / autonomous agent / run a task on manus`                         | `browse`   | `agent-orchestrator`    |
| `transcribe / voice loop / speech to text / real-time voice / voice agent` | `voice`    | `voice-agent-starter`   |
| `run eval / run evals / evaluate model / benchmark model / eval runner / eval dataset` | `eval`     | `ai-eval-runner`        |
| `orchestrate / multi-agent workflow / durable workflow / agent chain`    | `workflow` | `agent-orchestrator`    |
| `ingest pdf / embed pdf / rag over / retrieval augmented / vector search` | `rag`      | `rag-over-pdf`          |
| `scan receipt / ocr receipt / receipt scanner / parse receipt`           | `ocr`      | `receipt-scanner`       |

These are deterministic regex matches. Same reason the mode auto-router in `lib/ai-models.ts` is regex: instant, free, auditable, no extra round-trip, no non-determinism on retry. If a phrasing routes wrong, add a pattern. Don't swap it for an LLM classifier.

---

## What happens on a match

```mermaid
flowchart TD
    Msg([User message])
    Msg --> Gate1{ENABLE_PLUGIN_<br/>AUTOROUTE = true?}
    Gate1 -->|no| LLM([Normal LLM path])
    Gate1 -->|yes| Match{Any rule pattern<br/>matches?}
    Match -->|no| LLM
    Match -->|yes| Reg{Plugin enabled?<br/>endpoint env set}
    Reg -->|no| LLM
    Reg -->|yes| Invoke[invokePlugin POST<br/>body: message + prompt]
    Invoke -->|ok| Synth([Return synthetic<br/>assistant reply])
    Invoke -->|non-2xx<br/>or exception| LLM

    style Synth fill:#4ade80,color:#000
    style LLM fill:#fbbf24,color:#000
```

The plugin receives a `POST` with `{ message, prompt }`. The reply is extracted from the response in this preference order: `data.reply` → `data.output` → `data.message` → `JSON.stringify(data)`.

---

## Enabling it

```bash
# Vercel project env (or .env.local for dev):
ENABLE_PLUGIN_AUTOROUTE=true

# Plus the endpoint env vars for whichever plugins you want to be reachable:
PLUGIN_AGENT_ORCHESTRATOR_URL=https://your-orchestrator.fly.dev
PLUGIN_AGENT_ORCHESTRATOR_TOKEN=...
PLUGIN_VOICE_AGENT_URL=https://your-voice-agent.example.com
PLUGIN_RAG_PDF_URL=https://your-rag.example.com
# ...
```

The `/docs` page (server-rendered list of every plugin with its enabled state) is the live source of truth — it reflects what `process.env` currently contains in your deployment. Visit `/docs` after setting env vars to confirm.

The full env-var matrix lives in [`docs/PLUGINS.md`](https://github.com/sarmakska/Sarmalink-ai/blob/main/docs/PLUGINS.md).

---

## Why pre-LLM, not function-calling?

Two reasons.

**Latency.** Function-calling makes the LLM decide whether to dispatch. That's one extra round-trip to a 100B-parameter model just to route a clearly-scoped request. The regex hits in microseconds.

**Cost predictability.** A research request handled by `agent-orchestrator` is zero LLM tokens on the gateway side. With function-calling, you pay for the routing decision every time even when the answer is unambiguous.

The trade-off is recall. Regex misses fuzzy phrasings. The router is opt-in (`ENABLE_PLUGIN_AUTOROUTE` defaults off) precisely because the right answer for most deployments is "let the LLM handle everything, route only the obvious cases." Add patterns as you discover misses.

---

## Extending

Three steps to wire a new sibling project as an auto-routable plugin.

1. Add a `Plugin` entry in [`lib/plugins/index.ts`](https://github.com/sarmakska/Sarmalink-ai/blob/main/lib/plugins/index.ts) with `id`, `repo`, `purpose`, `intents`, `endpoint`, and `auth`.
2. Add a `KeywordRule` to `RULES` in `plugin-autorouter.ts` pointing at that `pluginId`.
3. Set the endpoint env var in production. The `/docs` page should now show the plugin as `enabled` and the router will start dispatching matching messages to it.

Tests for the router live in `__tests__/plugin-autorouter.test.ts` — add a case for any new rule.

---

## See also

- [[Manus Integration]] — the autonomous-agent counterpart, persisted via webhook
- [[Architecture Overview]] — full request lifecycle including the auto-router hook
- [[Architecture Diagrams]] — see the auto-router node in the system diagram
- [[API Endpoints]] — `/api/v1/plugins` and `/api/v1/plugins/invoke`
