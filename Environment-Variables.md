# Environment Variables

Full reference. Every variable, what it does, what happens if you don't set it.

The `.env.example` in the repo has the canonical list with inline documentation. This page gives deeper context.

---

## Required

### `NEXT_PUBLIC_SUPABASE_URL`
Your Supabase project URL. Looks like `https://abcdefghijklmnop.supabase.co`.

Found in **Supabase dashboard → Settings → API → Project URL**.

**Required:** without this, the app won't boot past the first request.

### `NEXT_PUBLIC_SUPABASE_ANON_KEY`
The public (anonymous) API key for Supabase. Starts with `eyJhbGciOiJIUzI1...`.

Used by the client-side Supabase SDK and by server code for user-scoped queries (respects RLS).

**Safe to expose** — this key is designed to be public. The `NEXT_PUBLIC_` prefix is mandatory so Next.js includes it in the client bundle.

### `SUPABASE_SERVICE_ROLE_KEY`
The secret service-role key. Starts with `eyJhbGciOiJIUzI1...`.

**Bypasses Row-Level Security.** Used by `supabaseAdmin` for cross-user operations (event logging, admin dashboard queries).

**NEVER expose this.** Keep it server-only (no `NEXT_PUBLIC_` prefix). If it leaks, rotate it immediately in the Supabase dashboard.

---

## App metadata

### `NEXT_PUBLIC_APP_NAME`
Default: `SarmaLink-AI`. Used in the `X-Title` header for OpenRouter requests.

### `NEXT_PUBLIC_APP_URL`
Default: `http://localhost:3000`. Used in the `HTTP-Referer` header for OpenRouter requests.

### `NEXT_PUBLIC_COMPANY_NAME`
Default: `Your Company`. Shown in the system prompt and UI branding. Override this to display your own company name.

---

## Chat providers (at least one required)

### Groq

```
GROQ_API_KEY
GROQ_API_KEY_2
GROQ_API_KEY_3
...
GROQ_API_KEY_15  # up to this many
```

The loader in `lib/env/validate.ts` collects every defined key up to `_15`. You can have 1 or 15 keys — the failover chain rotates through whatever you provide.

**Free tier:** ~14,400 requests/day per key across all models.

### SambaNova

```
SAMBANOVA_API_KEY
SAMBANOVA_API_KEY_2
...
SAMBANOVA_API_KEY_8
```

**Free tier:** generous but exact limits aren't published. Gracefully 429s when exceeded.

### Cerebras

```
CEREBRAS_API_KEY
CEREBRAS_API_KEY_2
...
CEREBRAS_API_KEY_8
```

**Free tier:** 1M tokens/day per key.

### Google Gemini

```
GOOGLE_GEMINI_API_KEY
GOOGLE_GEMINI_API_KEY_2
...
GOOGLE_GEMINI_API_KEY_12
GEMINI_CHATBOT_KEY_1
GEMINI_CHATBOT_KEY_2
...
GEMINI_CHATBOT_KEY_6
```

Both naming conventions are accepted. The loader merges them into one pool.

**Free tier:** 250 requests/day per project per model.

### OpenRouter

```
OPENROUTER_API_KEY
OPENROUTER_API_KEY_2
...
OPENROUTER_API_KEY_5
```

Used for `:free` models. Free tier depends on which specific models you invoke.

### GitHub Models (v1.1.0+)

```
GITHUB_MODELS_TOKEN
GITHUB_MODELS_TOKEN_2
...
GITHUB_MODELS_TOKEN_4
```

A GitHub classic PAT — no scopes required for public models. Endpoint: `https://models.inference.ai.azure.com/chat/completions`.

**Models exposed:** `o3-mini` (Reasoner step 1), `gpt-4o` (Smart fallback), `gpt-4o-mini` (Fast fallback), `Mistral Large 2`.

**Free tier:** generous developer quota tied to your GitHub account. Rate limits apply per model.

Sign up: [github.com/settings/tokens](https://github.com/settings/tokens) → "Generate new token (classic)" → no scopes needed.

### Cohere (v1.1.0+)

```
COHERE_API_KEY
COHERE_API_KEY_2
...
COHERE_API_KEY_4
```

Routed via Cohere's OpenAI-compatibility shim at `https://api.cohere.com/compatibility/v1/chat/completions`.

**Models exposed:** `command-r-plus-08-2024` (top of LMSYS Arena, excellent tool use) — slotted into Smart step 2 and Live step 2.

**Free tier:** ~1,000 calls/month on the developer trial tier.

Sign up: [dashboard.cohere.com/api-keys](https://dashboard.cohere.com/api-keys).

### Mistral La Plateforme (v1.1.0+)

```
MISTRAL_API_KEY
MISTRAL_API_KEY_2
...
MISTRAL_API_KEY_4
```

Pure OpenAI-compatible. Endpoint: `https://api.mistral.ai/v1/chat/completions`.

**Models exposed:** `codestral-latest` (80+ languages, FIM, slotted into Coder step 2) and `pixtral-12b-2409` (Vision fallback).

**Free tier:** free development tier on la-plateforme.

Sign up: [console.mistral.ai](https://console.mistral.ai).

### Ollama — local fallback (v1.1.0+)

```
OLLAMA_URL=http://localhost:11434
```

Set `OLLAMA_URL` to point at a running Ollama instance (defaults to `http://localhost:11434`). If the env var is unset, the Ollama step is silently skipped — no impact on cloud-only deployments.

**Models expected:** by default the failover uses `llama3.1:8b` (smart/fast/reasoner) and `qwen2.5-coder:7b` (coder). Pull whichever you want with `ollama pull <model>`.

**Free tier:** it's your machine. 🙂

Sign up / install: [ollama.com/download](https://ollama.com/download).

Ollama is the final step in every cloud failover. The engine still answers if every cloud provider is rate-limited AND the internet drops.

### Anthropic — Opus 4.7, PAID frontier (v1.3.0+)

```
ANTHROPIC_API_KEY
ANTHROPIC_API_KEY_2
ANTHROPIC_VERSION=2023-06-01
```

The one paid provider. When `ANTHROPIC_API_KEY` is set, Opus 4.7 becomes the first step of the Smart, Reasoner and Coder chains. It is wired through Anthropic's OpenAI-compatible endpoint, so it streams through the same pipeline as every other engine, with the `anthropic-version` header pinned by `ANTHROPIC_VERSION` (default `2023-06-01`). Leave the key unset and those chains run entirely on the free tiers.

Sign up: [console.anthropic.com](https://console.anthropic.com).

---

## OpenAI-compatible proxy (v1.1.0+)

```
ENABLE_OPENAI_PROXY=true
```

When set to `true`, exposes `/api/v1/chat/completions` as an OpenAI-compatible drop-in endpoint. Any non-empty bearer token is accepted, so protect it behind a firewall or reverse proxy in production. See [[API Endpoints]] for the full spec.

Leave unset (or any value other than `"true"`) to keep the route returning 404.

---

## Prompt caching and MCP (v1.3.0+)

```
ENABLE_PROMPT_CACHE=true
PLUGIN_MCP_SERVER_URL=https://your-mcp-server.example.com/rpc
PLUGIN_MCP_SERVER_TOKEN=...
```

`ENABLE_PROMPT_CACHE` controls cross-provider prompt caching of the stable system prefix. It defaults to on; set it to `false` to disable. Caching is a no-op for prompts under 1 KB.

`PLUGIN_MCP_SERVER_URL` and `PLUGIN_MCP_SERVER_TOKEN` enable the MCP tool-call passthrough at `/api/v1/mcp`. The token is sent to the MCP server as a bearer credential and is never accepted from a caller.

---

## Failover timeout (v1.3.0+)

```
PROVIDER_TIMEOUT_MS=30000
```

`PROVIDER_TIMEOUT_MS` is the per-attempt timeout for the failover runner, in milliseconds. It guards both the connect/headers phase and, re-armed on every streamed chunk, the streaming phase, so a provider that hangs on connect or stalls mid-stream is aborted and the chain falls through to the next key or step instead of blocking the request. Defaults to 30000; out-of-range values are clamped to 1000..300000. See [How Failover Works](How-Failover-Works) for the full mechanism.

---

## Tavily (optional, for web search fallback)

```
TAVILY_API_KEY_1
TAVILY_API_KEY_2
...
TAVILY_API_KEY_8
```

**Free tier:** 1,000 searches/month per key.

If none are configured, web search falls back to DuckDuckGo HTML scraping (fragile but works).

---

## Cloudflare Workers AI (optional, for image generation)

```
CLOUDFLARE_ACCOUNT_ID
CLOUDFLARE_API_TOKEN

CLOUDFLARE_ACCOUNT_ID_2
CLOUDFLARE_API_TOKEN_2

CLOUDFLARE_ACCOUNT_ID_3
CLOUDFLARE_API_TOKEN_3

CLOUDFLARE_ACCOUNT_ID_4
CLOUDFLARE_API_TOKEN_4
```

Token must be paired with the matching account ID. Mismatched pairs return 403.

**Free tier:** 10,000 neurons/day per account (≈100 FLUX.2 image generations).

If none are configured, image generation is disabled (the endpoint returns 503).

---

## Cloudflare R2 (optional, for file storage)

```
R2_ACCOUNT_ID
R2_ENDPOINT
R2_BUCKET_NAME
R2_ACCESS_KEY_ID
R2_SECRET_ACCESS_KEY
```

If R2 isn't configured, file uploads and generated image persistence don't work — but the app still boots. Attachments are stored in-memory only for the duration of the request.

**Free tier:** 10GB storage, unlimited egress.

---

## How the loader works

`lib/env/validate.ts` runs once per process and caches the result:

```ts
const env = loadEnv()
// env.providers.groq = ['gsk_...', 'gsk_...']
// env.providers.cloudflare = [{ accountId, token }, ...]
// env.r2 = { endpoint, bucket, accessKeyId, secretAccessKey } | null
```

Keys are filtered out if:
- They're empty
- They contain the substring `placeholder` (to avoid booting with dummy values from `.env.example`)
- They're not defined at all

If zero chat provider keys are configured in production, the loader logs a warning but doesn't crash. The landing page still renders. The chat endpoint returns an error.

---

## Development vs Production

### Local development (`.env.local`)
- Copy from `.env.example`
- Fill in the keys you have
- Missing keys degrade gracefully (failover steps with no keys are skipped)

### Production (Vercel dashboard)
- Add the same variables under **Settings → Environment Variables**
- Scope: Production + Preview + Development (for consistent behaviour)
- Mark secret values as **Sensitive** for encryption at rest

### CI (GitHub Actions)
- Build step uses placeholder Supabase URLs to avoid booting into a real project
- Tests don't make real network calls — they only exercise the routing and sanitization logic
- No secrets need to be configured in GitHub Actions

---

## Rotating keys

Best practice: rotate API keys every 3-6 months, or immediately if a leak is suspected.

1. Generate a new key on the provider's dashboard
2. Add it to Vercel env vars as the new primary (e.g. `GROQ_API_KEY`)
3. Shift the old key to a fallback slot (e.g. `GROQ_API_KEY_2`)
4. After a week, delete the old key on the provider's dashboard
5. Remove the slot from Vercel env vars

The failover chain will seamlessly use whichever keys are configured without downtime.

---

## See also

- [[Quick Start]]
- [[Providers — how to sign up|Providers-how-to-sign-up]]
- [[Deploying to Vercel]]
