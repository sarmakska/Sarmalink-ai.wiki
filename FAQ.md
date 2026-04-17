# FAQ

Common questions and gotchas. Not finding your answer? [Open an issue](https://github.com/sarmakska/sarmalink-ai/issues/new).

---

## Setup

### "I added my keys but the chat returns `All providers are rate-limited`"

Check the `ai_events` table in Supabase. Filter by recent `event_type = 'error'`. You'll see the HTTP status codes.

- `401` / `403` → the key itself is invalid. Regenerate on the provider's dashboard.
- `404` → the model ID is wrong. Providers change model names; check their latest docs.
- `429` → legitimate rate limit. You need more keys or a different failover order.
- `500`, `502`, `503` → the provider is down. Not your fault.

### "Does SarmaLink-AI come with a chat UI?"

No — by design. The repo ships with the API and a landing page. Build your own frontend or connect any OpenAI-compatible chat client (LibreChat, BetterChatGPT, Chatbot UI, etc.).

The API is Server-Sent Events with the same event shapes as OpenAI, so most clients work with minimal adaptation.

### "I'm getting `Supabase client not configured` even though I set the env vars"

Check for typos:
- `NEXT_PUBLIC_SUPABASE_URL` (not `_SUPABASE_URL` or `SUPABASE_URL`)
- `NEXT_PUBLIC_SUPABASE_ANON_KEY` (not `SUPABASE_ANON_KEY`)
- `SUPABASE_SERVICE_ROLE_KEY` (no `NEXT_PUBLIC_` prefix — server-only)

Restart `npm run dev` after changing `.env.local`. Next.js caches env at startup.

### "Can I use paid providers (OpenAI, Anthropic)?"

Yes, technically. You'd need to add them as new providers (see [[Adding a New Provider]]). But the project is designed around free-tier providers; mixing in paid providers defeats the point.

If you do add paid providers, put them at the **bottom** of failovers (as last-resort fallback), not the top. Otherwise you'll burn through paid credit before your free tiers are exhausted.

---

## Failover behaviour

### "Why does my response sometimes come from a different model each time?"

That's the failover chain working. If the primary engine is busy, the next fires automatically. The backend label under each response tells you which engine served it.

If this is undesirable (e.g. you need deterministic output for testing), set the failover chain to a single step.

### "Can I disable the failover chain?"

Yes. Define a failover with one step:

```ts
failover: [
    { provider: "groq", model: "openai/gpt-oss-120b", label: "Groq only" },
],
```

If that engine fails, the user gets an error — but there are no surprises.

### "How do I pin specific users to specific models?"

Not built in. Common approach: add a `preferred_model` column to your user table, then override `selectedModel` in the route handler if the user has one set.

### "Can two users share an API key?"

The current architecture pools keys globally. Every user's request can use any of the keys in the pool. There's no concept of "this key is for user X."

If you need per-user keys (e.g. for billing), you'd need to:
1. Store user-specific keys in Supabase
2. Fetch them at request time
3. Pass them into `tryFailover()` as an override

---

## Models and providers

### "Why does `moonshotai/kimi-k2-instruct` return 404?"

Moonshot removed Kimi K2 from Groq in early 2026. It was in earlier failover configs. Current `lib/ai-models.ts` doesn't reference it — if you see 404s on this model, your local branch is out of date.

### "Why is SambaNova so much slower than Groq?"

Groq uses custom LPU (Language Processing Unit) chips optimised for inference throughput. SambaNova uses RDU (Reconfigurable Dataflow Unit) chips optimised for large-model capacity. Groq is 10x faster on token rate; SambaNova runs 685B-parameter models that Groq can't host. Different tools, different jobs.

### "DeepSeek V3.2 vs GPT-OSS 120B — which should I use as primary?"

DeepSeek V3.2 is a larger, higher-quality model (685B vs 120B parameters). Use it as primary where quality matters (Smart, Reasoner, Coder). Use GPT-OSS 120B when speed matters more (Groq serves it in 45ms).

### "What happened to the AI intent classifier?"

Removed. An earlier version used a cheap Cerebras-hosted LLM to classify user intent. The regex router in `lib/ai-models.ts::autoRouteIntent` is faster, free, deterministic, and auditable. If you find it routing wrong, add a pattern — don't swap it back for an LLM.

---

## Memory

### "How does memory work?"

After every saved chat session (≥4 messages), a background job calls Groq Llama 3.1 8B to extract facts about the user. Facts go into `ai_user_memories` as a JSONB array, capped at 30 facts per user.

On the next chat, all facts are injected into the system prompt via `wrapMemories()`.

### "Can users delete their memory?"

Not in the UI that ships with the repo. To build this, expose a `DELETE /api/user/memories` endpoint that deletes the user's row in `ai_user_memories`. It's a one-liner.

### "How do I see what memories I have?"

Query Supabase:

```sql
SELECT facts FROM ai_user_memories WHERE user_id = 'your-uuid';
```

Or build a `/api/user/memories` GET endpoint that returns it.

### "Can I turn off memory extraction?"

Set `if (slim.length >= 4)` to `if (false)` in `lib/ai-sessions.ts::updateSession`. Or comment out the `extractMemoriesFromChat` call.

---

## Deployment

### "Does this run on Vercel's free tier?"

Yes, with caveats:
- Vercel Hobby (free) has a 10-second function timeout. Long failovers can hit this. Upgrade to Pro ($20/mo) for 60-second timeouts.
- Vercel Hobby has 100GB bandwidth/month. Plenty for personal use, tight for teams.

### "Can I self-host?"

Yes. It's a standard Next.js app. Deploy anywhere Node.js runs:
- Railway, Render, Fly.io — easy Next.js support
- VPS with Docker — use the `next start` command
- Cloudflare Pages — works but R2 integration is native

### "How do I add a custom domain?"

Vercel: Settings → Domains → Add → follow DNS instructions. Typically a CNAME to `cname.vercel-dns.com`.

---

## Security

### "Is prompt injection really stopped?"

No. Nothing fully stops prompt injection in a concatenation-based pipeline. SarmaLink-AI's sanitizer raises the bar substantially (wrap untrusted content, strip known patterns) but don't rely on it alone for high-stakes deployments.

Add layers:
1. Classifier on user input
2. Classifier on model output
3. Role-based access control for sensitive tool calls
4. Audit logs

See [[Security and Prompt Injection]].

### "Can users see each other's data?"

Only if Row-Level Security on your Supabase tables is misconfigured. The migration in `supabase/migrations/001_sarmalink_ai.sql` includes policies — double-check them after deployment.

### "What's the attack surface?"

The route handler (`/api/ai-chat`) is the main surface. It:
- Accepts arbitrary user input → goes to the model
- Accepts file uploads → extracted, goes to the model
- Pulls user memory → injected into system prompt

Everything untrusted is sanitized. But review the code yourself if you're deploying this at scale.

---

## Contributing

### "I want to add a provider/tool. How do I get started?"

See [[Adding a New Provider]] and [[Adding a New Live Tool]].

### "Will you accept my PR?"

Probably yes, if it:
- Passes CI (tests, typecheck, lint, build)
- Follows the conventional commit format
- Doesn't break the zero-leaks policy (no company-specific code, no hardcoded keys)
- Has a test for new behaviour

### "Can I fork and commercial-license my fork?"

MIT License — yes. You can fork, modify, and sell without restriction. A credit to the original is appreciated but not required.

---

## Operations

### "How do I monitor health?"

Hit `/api/admin/health`. It returns per-provider success rates, median latency, dead-model flags.

For alerting, poll the endpoint every minute and trigger on success_rate < 80% for any provider.

### "My quota resets when?"

Midnight UTC by default (the `date` column in `ai_chat_usage` is `CURRENT_DATE`). If you want a different reset time, modify the query to use a custom timezone.

### "Can I increase a specific user's quota?"

Not supported out-of-the-box. Possible extensions:
- Add a `quota_override` column to your users table
- In the route handler, fetch the override and apply it before the quota check

---

## See also

- [[Quick Start]]
- [[Architecture Overview]]
- [[How Failover Works]]
- [[Security and Prompt Injection]]
