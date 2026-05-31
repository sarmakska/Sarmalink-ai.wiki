# Observability and Health

The `/api/admin/health` endpoint is your window into failover behaviour. This page documents what it returns, how to consume it, and how to build alerts on top of it.

---

## The endpoint

```
GET /api/admin/health
Authorization: Bearer <your-supabase-session-cookie>
```

Returns JSON:

```json
{
  "ok": true,
  "timestamp": "2026-04-20T22:44:56.789Z",
  "providers": [
    {
      "provider": "groq",
      "configured": true,
      "keysConfigured": 9,
      "last24h": {
        "total": 1247,
        "success": 1189,
        "rateLimit": 42,
        "error": 16,
        "successRate": 95.3,
        "medianLatencyMs": 187
      }
    }
  ],
  "deadModels": [
    "Groq moonshotai/kimi-k2-instruct"
  ],
  "fallbackUsage": [
    {
      "modelId": "smart",
      "totalSuccesses": 842,
      "stepWinners": [
        { "backendLabel": "SambaNova DeepSeek V3.2", "wins": 687, "percentage": 81.6 },
        { "backendLabel": "Groq GPT-OSS 120B",        "wins": 113, "percentage": 13.4 },
        { "backendLabel": "Cerebras Qwen 3 235B",     "wins": 42,  "percentage": 5.0 }
      ],
      "stepDepthHistogram": { "step1": 687, "step2to3": 113, "step4plus": 42 },
      "failureRate": 2.1
    }
  ],
  "cost": {
    "totalEstimatedUsd": 4.812,
    "paidTurns": 96,
    "freeTurns": 2723,
    "byModel": [
      {
        "modelId": "smart",
        "backend": "Anthropic Opus 4.7",
        "turns": 96,
        "promptTokens": 384000,
        "completionTokens": 41000,
        "cachedTokens": 305000,
        "estimatedUsd": 4.812
      }
    ]
  },
  "summary": {
    "providersConfigured": 5,
    "providersTotal": 6,
    "totalEvents24h": 3142,
    "totalSuccess24h": 2819
  }
}
```

---

## Fields explained

### Per provider

- **`configured`** — does the provider have at least one API key set?
- **`keysConfigured`** — how many keys are in the pool?
- **`last24h.total`** — total number of requests routed to this provider
- **`last24h.success`** — count of successful responses (full stream completed)
- **`last24h.rateLimit`** — count of 429 responses (triggered key rotation or step fallback)
- **`last24h.error`** — count of all other errors (5xx, network, parse failures)
- **`last24h.successRate`** — `success / total * 100` (percentage, one decimal place)
- **`last24h.medianLatencyMs`** — time to first token, median across successful requests

### Per mode — `fallbackUsage` (added v1.1.0)

One entry per `ModelId` (`smart`, `reasoner`, `live`, `fast`, `coder`, `vision`, `auto`). Use it to see **which failover step is actually answering** your production traffic.

- **`modelId`** — mode identifier
- **`totalSuccesses`** — count of `event_type='message'` events for this mode in the last 24h
- **`stepWinners`** — per-backend success counts sorted descending, with percentage of total successes (1 decimal)
- **`stepDepthHistogram`** — wins bucketed by step position in the mode's failover array:
  - `step1` — the primary provider answered
  - `step2to3` — failed over once or twice
  - `step4plus` — failed over three or more times (serious degradation)
- **`failureRate`** — `errors / (errors + successes)` as a 0–100 percentage, 1 decimal

**How to read it:**
- Healthy state: `step1` dominates, `step4plus` near zero, `failureRate` < 5
- Primary degrading: `step1` drops, `step2to3` rises, `failureRate` creeps up
- Chain exhausting: `step4plus` rises, `deadModels` list grows, `failureRate` > 20
- If a specific `stepWinners[0].backendLabel` appears in `deadModels`, that primary is broken — investigate its API key or model deprecation

### Per model — `cost` (added v1.3.0)

The cost block rolls successful turns up into an estimated USD spend, billing cached prompt tokens at the cached rate. It is computed from the price table in `lib/providers/cost.ts`.

- **`totalEstimatedUsd`** — summed estimate across every priced engine in the window
- **`paidTurns`** / **`freeTurns`** — how many turns hit a priced engine versus a free-tier one
- **`byModel`** — one row per `modelId` and winning backend, with `turns`, `promptTokens`, `completionTokens`, `cachedTokens` and `estimatedUsd`, sorted by spend descending

A free-tier-only deployment reports `totalEstimatedUsd: 0` and `paidTurns: 0`. An unpriced model is treated as free. Correct the price table for negotiated rates without touching any logic.

### Global

- **`deadModels`** — backends with 3+ errors and zero successes. Candidates to remove from failover.
- **`summary.providersConfigured`** / `providersTotal` — how many have at least one key
- **`summary.totalEvents24h`** — every event logged to `ai_events`
- **`summary.totalSuccess24h`** — successful responses across all providers

---

## Access control

As shipped, the endpoint requires a valid Supabase session. It does **not** check for an admin role.

**You should add an admin check** before exposing this in production. Options:

### Email-based admin
```ts
const ADMIN_EMAILS = ['admin@example.com', 'ops@example.com']
if (!ADMIN_EMAILS.includes(user.email ?? '')) {
    return NextResponse.json({ error: 'Forbidden' }, { status: 403 })
}
```

### Role-based admin (if you have a `user_roles` table)
```ts
const { data: roles } = await supabaseAdmin
    .from('user_roles')
    .select('role')
    .eq('user_id', user.id)
if (!roles?.some(r => r.role === 'admin')) {
    return NextResponse.json({ error: 'Forbidden' }, { status: 403 })
}
```

### Shared secret header
```ts
if (request.headers.get('x-admin-secret') !== process.env.ADMIN_SECRET) {
    return NextResponse.json({ error: 'Forbidden' }, { status: 403 })
}
```

---

## Consuming the endpoint

### Uptime monitoring

Poll the endpoint every 60 seconds with an external service:

- **UptimeRobot** — free, supports HTTP + custom status code checks
- **BetterStack** — free tier, nicer UI
- **Checkly** — API-first, supports JSON response assertions

Configure the check to fail if:
- HTTP status != 200
- `summary.totalSuccess24h` == 0 (no successful requests in 24h — something is very broken)
- Any provider has `successRate < 50`

### Grafana / Datadog / custom dashboard

Poll and store the response over time. Useful metrics to track:

- **Success rate per provider** — line chart over time per provider
- **Median latency per provider** — which provider is slowing down?
- **Key rotation frequency** — `rateLimit` count per provider; high numbers mean the free tier is running hot
- **Dead model count** — alert when this grows (a provider deprecated a model without warning)

### Ad-hoc debugging

From a terminal:

```bash
curl https://your-app.vercel.app/api/admin/health \
  -H "Cookie: sb-access-token=..." | jq .
```

From the Vercel dashboard:
1. Go to **Deployments → latest → Runtime Logs**
2. Filter for `/api/ai-chat` failures
3. Cross-reference with the health endpoint's provider error counts

---

## Data source

All stats come from the `ai_events` table. Every failover step (success or failure) inserts a row.

Relevant schema:

```sql
CREATE TABLE ai_events (
    id          uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id     uuid,
    event_type  text NOT NULL,       -- 'message' | 'rate_limit' | 'error' | 'fallback'
    model_id    text,                -- 'smart' | 'live' | etc.
    backend     text,                -- human label, e.g. "Groq GPT-OSS 120B"
    key_index   integer,             -- which key in the pool (1-indexed)
    status      text,                -- HTTP status or named error
    latency_ms  integer,             -- time to first token (success only)
    tokens_out  integer,             -- approximate output token count
    meta        jsonb,               -- additional debug info
    created_at  timestamptz NOT NULL DEFAULT now()
);
```

The health endpoint reads the last 24 hours and aggregates in-memory. For longer time windows or heavier analysis, query the table directly.

---

## Example SQL queries

### Top 10 most-used backends in the last 7 days

```sql
SELECT backend, COUNT(*) AS requests
FROM ai_events
WHERE event_type = 'message'
  AND created_at > now() - interval '7 days'
GROUP BY backend
ORDER BY requests DESC
LIMIT 10;
```

### Per-user daily usage

```sql
SELECT user_id, date, model_id, count
FROM ai_chat_usage
WHERE date > current_date - interval '30 days'
ORDER BY date DESC, count DESC;
```

### Failover depth distribution — how often does the primary engine succeed vs fallback?

```sql
SELECT
    COUNT(*) FILTER (WHERE key_index = 1 AND event_type = 'message') AS primary_success,
    COUNT(*) FILTER (WHERE key_index > 1 AND event_type = 'message') AS fallback_success
FROM ai_events
WHERE created_at > now() - interval '24 hours';
```

### Latency percentiles per provider

```sql
SELECT
    backend,
    percentile_cont(0.5)  WITHIN GROUP (ORDER BY latency_ms) AS p50,
    percentile_cont(0.95) WITHIN GROUP (ORDER BY latency_ms) AS p95,
    percentile_cont(0.99) WITHIN GROUP (ORDER BY latency_ms) AS p99
FROM ai_events
WHERE event_type = 'message'
  AND latency_ms IS NOT NULL
  AND created_at > now() - interval '24 hours'
GROUP BY backend
ORDER BY p50 ASC;
```

---

## What to alert on

Recommended alert thresholds:

| Condition | Severity | Action |
|---|---|---|
| `summary.totalSuccess24h == 0` | Critical | Check the failover chain is running at all |
| Any provider `successRate < 50%` | High | Investigate provider-specific breakage |
| `deadModels.length > 0` | Medium | Update failover — model was deprecated |
| Median latency > 5000ms | Low | Provider is slow today; no action needed usually |
| `totalEvents24h` drops > 80% vs prior day | Medium | User-facing issue; nobody's using the app |

---

## Future improvements

The health endpoint is intentionally minimal as shipped. Easy extensions:

1. **Per-hour breakdown** — show hourly buckets for the last 24 hours instead of just totals
2. **Per-user stats** — which users are hitting their limits? Who's active?
3. **Cost tracking** — if you add paid providers, track $ spent per model
4. **Alerting webhooks** — POST to Slack/Discord when thresholds breach
5. **Export to CSV** — for quarterly reviews

All doable with the existing `ai_events` data.

---

## See also

- [[How Failover Works]] — how events get generated
- [[Rate Limits and Quotas]] — per-user enforcement
- [[Database Schema]] — full table definitions
