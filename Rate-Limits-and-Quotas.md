# Rate Limits and Quotas

SarmaLink-AI has two layers of rate limiting: provider-imposed (external, outside your control) and application-imposed (per-user daily caps, configurable).

---

## Provider rate limits (external)

Every AI provider enforces per-key rate limits on their own infrastructure. The failover chain handles these automatically:

- When a key returns **429**, it's immediately skipped
- The next key in the provider's pool is tried
- If all keys in a pool are exhausted, the failover chain moves to the next provider
- Users see no error — just a different engine serving the response

You can't raise provider limits without paying them. What you *can* do is increase headroom:

- Add more keys per provider (Gmail `+alias` trick — see [[Providers — how to sign up|Providers-how-to-sign-up]])
- Spread load across providers (don't concentrate everything in one failover)
- Use cheaper/faster models for Fast mode to reduce pressure on the high-quality pool

Typical free-tier numbers (approximate):

| Provider | Per-key limit |
|---|---|
| Groq | 14,400 req/day per model |
| SambaNova | ~1,000 req/day (unpublished) |
| Cerebras | 1M tokens/day per key |
| Gemini | 250 req/day per project |
| OpenRouter (`:free` models) | 20 req/min per key |
| Tavily | 1,000 searches/month per key |

---

## Application rate limits (per-user)

`lib/ai-models.ts` defines `perUserDailyLimit` for each mode:

```ts
smart:    { perUserDailyLimit: 1000,  totalDailyCapacity: 10000 }
reasoner: { perUserDailyLimit: 500,   totalDailyCapacity: 5000 }
live:     { perUserDailyLimit: 1000,  totalDailyCapacity: 10000 }
fast:     { perUserDailyLimit: 5000,  totalDailyCapacity: 50000 }
coder:    { perUserDailyLimit: 800,   totalDailyCapacity: 8000 }
vision:   { perUserDailyLimit: 500,   totalDailyCapacity: 5000 }
```

- **`perUserDailyLimit`** — individual user cap per mode, per UTC day
- **`totalDailyCapacity`** — informational, for admin dashboard display; not enforced directly

Enforcement happens in `app/api/ai-chat/route.ts`:

1. Look up the user's row in `ai_chat_usage` for today's date and the selected model
2. If `count >= perUserDailyLimit`, return an error to the user ("Daily limit reached for this mode")
3. If ok, increment the count and proceed

Rollover is at UTC midnight.

---

## Tuning for your team size

Default values are sized for 10 concurrent users. Scale up or down based on your team:

### 1-5 users (e.g. personal use)
Default values are wildly generous. A normal user sends maybe 20-50 chat messages per day; the cap of 1,000 for Smart is never touched.

Don't change anything.

### 10-30 users (small team)
Default values still work well. Monitor the admin dashboard — if no user comes close to any limit, don't touch.

### 30-100 users
Reduce `perUserDailyLimit` to preserve provider headroom:

```ts
smart:    { perUserDailyLimit: 300 }
reasoner: { perUserDailyLimit: 150 }
live:     { perUserDailyLimit: 200 }   // Gemini bottleneck
fast:     { perUserDailyLimit: 2000 }
coder:    { perUserDailyLimit: 250 }
vision:   { perUserDailyLimit: 150 }
```

### 100+ users
Free tiers become a constraint. Either:
- Add paid providers to the end of failovers (OpenAI, Anthropic) as emergency fallback
- Implement per-team quota pools (needs schema changes)
- Move critical modes to paid tiers entirely

---

## Custom per-user limits

Not supported out-of-the-box, but straightforward to add:

1. Add a `ai_user_overrides` table:

```sql
CREATE TABLE ai_user_overrides (
    user_id uuid PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
    mode text NOT NULL,
    daily_limit integer NOT NULL,
    CONSTRAINT ai_user_overrides_pkey_multi UNIQUE (user_id, mode)
);
```

2. In the route handler, before the quota check, fetch any override:

```ts
const { data: override } = await supabaseAdmin
    .from('ai_user_overrides')
    .select('daily_limit')
    .eq('user_id', user.id)
    .eq('mode', selectedModelId)
    .maybeSingle()

const effectiveLimit = override?.daily_limit ?? selectedModel.perUserDailyLimit
if (currentCount >= effectiveLimit) {
    return NextResponse.json({ error: 'Daily limit reached' }, { status: 429 })
}
```

3. Expose an admin endpoint to set overrides (or manage via Supabase Studio).

---

## Quota reset logic

Quotas reset at **UTC midnight** because:

1. The `date` column in `ai_chat_usage` is a DATE type
2. `WHERE date = CURRENT_DATE` in Postgres uses the server's timezone (UTC by default)
3. At midnight UTC, `CURRENT_DATE` advances and yesterday's counts no longer match

To change this behaviour (e.g. reset at user's local midnight), you'd need to:
- Store a user timezone in the `user_profiles` table
- Adjust the quota query to use that timezone

For most use cases, UTC reset is fine. Users in all timezones see a consistent daily cap.

---

## What happens when a user hits their limit?

Current behaviour: the route returns a JSON error response. The UI shows a message like:

> You've hit your daily limit for Smart mode. Try Fast mode (5,000/day) or wait until midnight UTC.

The failover chain is not invoked — no API call is made, no tokens are used.

---

## Can users bypass the quota?

No, because it's enforced server-side before the failover chain fires. A malicious user cannot bypass it by:

- Sending many requests in parallel — each request checks the count fresh
- Spoofing their `user_id` — the route trusts the Supabase session, not client-supplied IDs
- Switching modes — each mode has its own independent quota

They can, however:

- Create multiple accounts to get multiple quotas — mitigated by email domain restrictions (enforced by your Supabase Auth rules)
- Use a different mode once they've hit one — this is by design (Fast is always available when Smart is exhausted)

---

## Monitoring quota usage

### Per-user view

```sql
SELECT
    u.email,
    uc.model_id,
    uc.count,
    (SELECT per_user_daily_limit FROM jsonb_to_record(
        (SELECT models FROM app_config WHERE key = 'MODELS')::jsonb->uc.model_id
    ) AS x(per_user_daily_limit integer)) AS cap
FROM ai_chat_usage uc
JOIN auth.users u ON u.id = uc.user_id
WHERE uc.date = current_date
ORDER BY uc.count DESC
LIMIT 20;
```

### Top-10 users by combined usage today

```sql
SELECT user_id, SUM(count) AS total_today
FROM ai_chat_usage
WHERE date = current_date
GROUP BY user_id
ORDER BY total_today DESC
LIMIT 10;
```

### Users approaching their limit (any mode)

Harder to express in pure SQL because limits are in code, not in DB. Easiest: run the health endpoint from an admin dashboard and cross-reference.

---

## Fast mode is practically unlimited

`perUserDailyLimit: 5000` for Fast. Why so high?

1. Fast routes to Groq GPT-OSS 20B with 41ms first-token latency
2. Each Fast request consumes few tokens (short questions, short answers)
3. Groq's free tier is generous for small models

5,000 Fast messages per day per user equals roughly one message every 17 seconds, every second, for a 24-hour day. Nobody hits that except scripts.

If scripts are a concern, add request-rate limiting (Upstash Redis + `@upstash/ratelimit`) — daily quotas can't catch high-frequency bursts.

---

## See also

- [[Observability and Health]] — query recent events
- [[The 6 Modes]] — per-mode characteristics
- [[Security and Prompt Injection]] — beyond quotas, at-the-edge rate limiting
