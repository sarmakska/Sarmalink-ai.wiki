# How Failover Works

The failover chain is the load-bearing idea in SarmaLink-AI. This page explains exactly how it works, what it's defending against, and how to reason about it when things go wrong.

---

## The problem

Every free-tier AI API has rate limits. Groq allows 60 requests per minute per key. Gemini allows 250 requests per day per project. SambaNova throttles aggressively when traffic spikes. Cerebras has high-throughput but limited token budgets.

Build a chat app on **one** provider and the moment 10 users send messages at the same time, everybody is stuck for 60 seconds.

The naive solution is "upgrade to paid." The failover chain is a better solution.

---

## The design

For each chat mode (Smart, Reasoner, Coder, etc.), we define an **ordered list of engines**. Each engine is a `{ provider, model, label }` tuple. Example:

```ts
smart: {
    failover: [
        { provider: "anthropic", model: "claude-opus-4-7",          label: "Anthropic Opus 4.7" },
        { provider: "github-models", model: "gpt-5.5",              label: "GitHub GPT-5.5" },
        { provider: "gemini-grounded", model: "gemini-3.5-pro",     label: "Gemini 3.5 Pro" },
        { provider: "sambanova", model: "DeepSeek-V3.2",             label: "SambaNova DeepSeek V3.2" },
        { provider: "groq",      model: "openai/gpt-oss-120b",       label: "Groq GPT-OSS 120B" },
        { provider: "sambanova", model: "Llama-4-Maverick",          label: "SambaNova Llama 4 Maverick" },
        { provider: "groq",      model: "llama-3.3-70b-versatile",   label: "Groq Llama 3.3 70B" },
        { provider: "openrouter-free", model: "openai/gpt-oss-120b:free", label: "OR GPT-OSS 120B (free)" },
        // ... down to the deep free-tier pool and a local Ollama fallback
    ],
}
```

The failover chain is tried **in order**. The first engine that returns a valid response wins. The first three steps above are the May-2026 frontier engines (Opus 4.7, GPT-5.5, Gemini 3.5 Pro); a step whose provider has no configured key is skipped at runtime, so a free-only deployment starts effectively at SambaNova DeepSeek V3.2 with no code change.

Before the request goes out, the runner applies cross-provider prompt caching (`lib/providers/cache.ts`) to the stable system prefix, so re-reads on the winning provider bill at the cached rate. As the response streams, it captures token and prompt-cache usage and emits a `usage` event, which the per-model cost dashboard then attributes.

---

## The runner

`lib/providers/failover.ts::tryFailover()` is the orchestrator. Pseudocode:

```
for each step in failover:
    endpoint = providerEndpoint(step.provider)
    keys = providerKeys(step.provider)
    if no keys for this provider: skip step

    # Rotate keys so key 1 isn't always first
    offset = Date.now() % keys.length
    rotatedKeys = [keys[offset:], keys[:offset]]

    for each key in rotatedKeys:
        response = POST endpoint with this key + step.model
        if response.status == 429:  # rate limit
            log rate_limit event
            continue with next key
        if response.status >= 400:  # error
            log error event
            continue with next key
        if response body is empty:
            log error event
            continue with next key

        # Success — stream tokens to client
        for each SSE chunk in response body:
            parse token / reasoning
            send to client controller
        log message event with latency + token count
        send backend label to client
        return { ok: true, backend, label, latencyMs, tokensOut }

# All steps and all keys exhausted
return { ok: false }
```

---

## Three levels of failover

### Level 1: Within a provider (key rotation)

If Groq key 1 returns 429, the failover chain immediately tries Groq key 2, then key 3, etc. All 9 Groq keys are tried for the same model before moving on.

### Level 2: Between steps (model fallback)

If all Groq keys return 429 on `openai/gpt-oss-120b`, the failover chain moves to the next step. That step might be a different model on a different provider.

### Level 3: To the free pool (last resort)

The last few steps of every failover are OpenRouter `:free` models. These are slow and often rate-limited themselves, but they're a safety net. If every primary provider is exhausted, the user still gets a response — just from a cheaper model.

---

## Timing

Each step switch is fast. On any failure code (429 or 5xx) the chain jumps to the next engine the moment it sees the status, with no artificial delay. The only deliberate wait is the per-attempt timeout below, which exists for the opposite case: a provider that accepts the connection and then never sends anything.

Typical numbers (measured in production):

| Event | Time |
|---|---|
| First-byte on Groq GPT-OSS 120B | 45ms |
| First-byte on SambaNova DeepSeek V3.2 | 800ms |
| Key switch (429 → next key) | <50ms |
| Step switch (exhausted provider → next provider) | <50ms |

So even a worst-case failover — where the first 5 steps all 429 — adds only ~250ms of overhead before a working engine is found. Users perceive that as "the response took a second longer" not as "the app broke."

---

## Per-attempt timeouts

A 429 or a 5xx is easy: the runner reads the status and moves on. The dangerous case is the provider that accepts the TCP connection, returns nothing, and holds the socket open. Without a guard that one bad provider would block the whole request forever, because the chain is waiting on a `fetch` that never resolves.

Every attempt is therefore wrapped in an `AbortController`:

```ts
const abort = new AbortController()
let idleTimer = setTimeout(() => abort.abort(), timeoutMs)
const res = await fetch(endpoint, { ...init, signal: abort.signal })
```

The timer guards two phases:

- **Connect and headers.** If the provider does not return response headers within the budget, the attempt is aborted.
- **Streaming.** The timer is re-armed on every streamed chunk, so the budget applies to the gap between chunks rather than the whole response. A provider that opens the stream and then stalls is cut loose just like a slow connect.

An aborted attempt is logged with a distinct `timeout` status (separate from a generic `exception`) so you can tell a hung provider apart from a hard error in `ai_events`, then the runner falls through to the next key or step exactly as it would on any other failure. The runner never throws.

The budget is `PROVIDER_TIMEOUT_MS`, default 30000, clamped to the 1000..300000 range. Lower it if your providers are fast and you would rather fail over quickly; raise it if you front slow reasoning models that legitimately think for a while before the first token.

---

## Round-robin key rotation

Keys aren't tried in declaration order. For each request:

```ts
const offset = Date.now() % keys.length
const rotatedKeys = [...keys.slice(offset), ...keys.slice(0, offset)]
```

If you have 9 Groq keys and three requests arrive simultaneously at timestamps T, T+1, T+2, they'll start rotation at offsets T%9, (T+1)%9, (T+2)%9 — different keys each. This spreads load across keys instead of hammering key 1.

---

## Event logging

Every attempt (success or failure) is logged to the `ai_events` table with:

| Column | Meaning |
|---|---|
| `user_id` | who made the request |
| `event_type` | `message` (success), `rate_limit`, `error`, `fallback` |
| `model_id` | which mode (`smart`, `reasoner`, etc.) |
| `backend` | provider label that served this attempt |
| `key_index` | which key in the pool (1-indexed) |
| `status` | HTTP status code or named error |
| `latency_ms` | time to first token, only on success |
| `tokens_out` | approximate output token count |

This powers:

- **The observability endpoint** `/api/admin/health` — per-provider success rates, dead-model detection
- **Quota tracking** — per-user, per-mode daily counts derived from `message` events
- **Postmortems** — when a user reports "my chat broke at 3pm", query `ai_events` and see exactly what happened

---

## When the failover chain fails entirely

If all steps and all keys exhaust, the user gets:

```
All providers are rate-limited. Try again in a minute, or switch to Fast mode.
```

This is extremely rare in practice — it requires all 30+ keys across 6+ providers to be exhausted simultaneously. If you see this in production, something is seriously wrong (global Groq outage, for example).

To mitigate: add more keys. The `+alias` Gmail trick means you can usually double a provider's headroom in 10 minutes.

---

## Why not load-balance instead?

A load balancer would spread requests evenly across providers. The failover chain is different: it prefers higher-quality engines **first** and only falls back under pressure.

This matters because the models have different quality. DeepSeek V3.2 (685B) is substantially better than Llama 3.1 8B. Under load, a load balancer would send some users to the weaker model; the failover chain keeps all users on the better model until it's exhausted, then gracefully degrades.

You can think of the failover chain as "quality-first load balancing" — every request starts at the top, but only falls down when forced.

---

## Tuning your failovers

Rules of thumb:

- **Step 1 should be the highest-quality engine available.** DeepSeek V3.2 for Smart/Reasoner/Coder; Gemini 2.5 Flash for Live (grounded search); Groq GPT-OSS 20B for Fast (lowest latency).
- **Steps 2-4 should be "quality peers"** — other engines at similar quality so users don't notice the switch.
- **Mid-failover should be "throughput heroes"** — providers with generous free tiers even if slightly lower quality.
- **Final 2-3 steps should be OpenRouter `:free`** — the safety net.
- **Don't put rate-limited models at the top.** If `gemma-4-31b:free` is always 429, it's not worth the 50ms it costs to try.

Audit your failovers quarterly. Query `ai_events` for the last 30 days, group by `backend`, and see which engines actually serve traffic. If a step never gets past the 429 → next-key transition, demote it.

---

## See also

- [[Architecture Overview]] — how the failover chain fits into the request flow
- [[Adding a New Provider]] — add a new engine
- [[Observability and Health]] — the dashboard endpoint
- [[Rate Limits and Quotas]] — per-user caps that complement the failover chain
