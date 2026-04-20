# v1.1.0 — OpenAI-compatible proxy + free-tier expansion

**Released:** 2026-04-20 · [GitHub release](https://github.com/sarmakska/sarmalink-ai/releases/tag/v1.1.0) · [CHANGELOG.md](https://github.com/sarmakska/sarmalink-ai/blob/main/CHANGELOG.md)

Two rounds of external critique turned into commits, plus a major feature push: four new free-tier providers, an OpenAI-compatible proxy, and deeper observability.

---

## Highlights

### OpenAI-compatible proxy at `/api/v1/chat/completions`

Cursor, VS Code AI plugins, AnythingLLM, and any OpenAI SDK can point at your SarmaLink deployment as a drop-in replacement for `api.openai.com`. Opt-in via `ENABLE_OPENAI_PROXY=true`.

Model name mapping (heuristic):
- Anything containing `code`, `coder`, `codestral` → Coder mode
- Anything containing `reason`, `o1`, `o3`, `think` → Reasoner mode
- Anything containing `vision`, `pixtral`, `scout` → Vision mode
- Anything containing `flash`, `fast`, `mini`, `8b` → Fast mode
- Everything else (`gpt-4o`, `claude-*`, etc.) → Smart mode

Curl example:

```bash
curl https://your-deploy.vercel.app/api/v1/chat/completions \
  -H "Authorization: Bearer any-token" \
  -H "Content-Type: application/json" \
  -d '{"model":"gpt-4o","messages":[{"role":"user","content":"hi"}],"stream":true}'
```

See [[API Endpoints]] for the full spec and security note.

### Four new free-tier providers

| Provider | Env var | Models exposed | Sign-up |
|---|---|---|---|
| **GitHub Models** | `GITHUB_MODELS_TOKEN` | `o3-mini`, `gpt-4o`, `gpt-4o-mini`, `Mistral Large 2` | [github.com/settings/tokens](https://github.com/settings/tokens) |
| **Cohere** | `COHERE_API_KEY` | `command-r-plus-08-2024` | [dashboard.cohere.com/api-keys](https://dashboard.cohere.com/api-keys) |
| **Mistral** | `MISTRAL_API_KEY` | `codestral-latest`, `pixtral-12b-2409` | [console.mistral.ai](https://console.mistral.ai) |
| **Ollama** | `OLLAMA_URL` | Whatever you've pulled locally | [ollama.com/download](https://ollama.com/download) |

Ollama is the final step of every mode — if every cloud provider is rate-limited AND the internet drops, the local model still answers.

### Per-step fallback metrics on `/api/admin/health`

The endpoint now returns a new `fallbackUsage` array per mode, including:

- `stepWinners` — which backend actually answered successful requests, sorted desc
- `stepDepthHistogram` — bucketed counts: `step1` / `step2to3` / `step4plus`
- `failureRate` — ratio of errors vs successes, 0–100 with 1dp

This answers the question "are my primaries healthy, or is every request falling through to step 3+?"

See [[Observability and Health]] for field-by-field meaning.

### 110 tests passing

Up from 90. Six new integration tests in `__tests__/failover.test.ts` cover:

- 200 on step 1 (wins immediately, no retries)
- 429 on every key of step 1 falls through to step 2
- 5xx on every provider returns `ok: false` without throwing
- Thrown network errors (`ECONNRESET`) treated as step failures, continue
- Unconfigured providers silently skipped
- `<think>` blocks separated into the `thinking` SSE stream

### Supabase CLI bootstrap

`supabase/config.toml` + `supabase/seed.sql` now ship in the repo. First-boot drops from ~10 minutes (copy/paste SQL into the web dashboard) to ~30 seconds:

```bash
npx supabase link --project-ref YOUR_PROJECT_ID
npx supabase db push
```

### Silent tool failures fixed

`lib/tools/run.ts` previously caught and ignored every tool error with a bare `continue`. A revoked Tavily key or Open-Meteo outage was invisible.

Now: every tool error routes through `logEvent()` with `backend: "tool:<name>"`. The admin health endpoint aggregates these automatically. A `console.error` fires unconditionally too.

---

## Upgrade notes

Existing deployments work unchanged. No breaking changes.

To light up the new providers, add any of these env vars to `.env.local`:

```
GITHUB_MODELS_TOKEN=ghp_xxx         # classic PAT, no scopes needed
COHERE_API_KEY=xxx                  # dashboard.cohere.com/api-keys
MISTRAL_API_KEY=xxx                 # console.mistral.ai
OLLAMA_URL=http://localhost:11434   # optional local fallback
ENABLE_OPENAI_PROXY=true            # opt-in OpenAI-compat proxy
```

See [[Environment Variables]] for the full matrix.

---

## Deferred to open issues

Critics were right about these, but they're non-trivial. Every one has full acceptance criteria in [`docs/OPEN-ISSUES.md`](https://github.com/sarmakska/sarmalink-ai/blob/main/docs/OPEN-ISSUES.md). Pick one:

- Edge runtime split (Edge handler for auth/routing, Node endpoint for attachment parsing)
- Upstash-backed pre-auth IP rate limiter
- Pipeline-pattern refactor of `orchestrateChat`
- Migration from hand-rolled SSE parsing to `eventsource-parser`
- Config-driven models (YAML or Supabase `models` table)
- Admin health dashboard UI (backend exists; frontend waiting for a contributor)
- Gemini 2.5 Pro (2M token context, 50 req/day free)
- Hugging Face Serverless (infinite fallback — thousands of models)
- NVIDIA NIM (Nemotron-70B, 1000 free credits)
- Hyperbolic AI (free Llama 3.1 70B and Qwen-Coder)
