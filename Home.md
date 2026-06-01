# SarmaLink-AI Wiki

Open-source, multi-provider AI backend with automatic failover. Built by [Sarma Linux](https://sarmalinux.com). MIT Licence.

> **v2 ten-feature drop in progress.** Intent auto-routing (regex plus LLM fallback), a multi-step agent runner with SSE events, an MCP-shaped HTTP tool catalog, TTS and STT cascades, free public live-data tools, image generation with key rotation, a per-user quota tracker, smart follow-up suggestions, a reasoning-leak stripper, and PDF and XLSX export routes. See [[Auto-Routing]], [[Agent-Runner]], [[MCP-Catalog]], [[Voice]], [[Live-Tools]], [[Quota]], [[Exports]] and [[Smart-Suggestions]].

> **v1.3.0 shipped on 2026-05-31.** Frontier adapters for Opus 4.7, GPT-5.5 and Gemini 3.5 Pro, cross-provider prompt caching, a typed structured-streaming protocol, MCP tool-call passthrough, and per-model cost dashboards. 151 tests green. See [[Release Notes v1.1.0|Release-Notes-v1.1.0]] for the history.

> **Source:** [github.com/sarmakska/sarmalink-ai](https://github.com/sarmakska/sarmalink-ai)

---

## Why this exists

Every major AI provider offers a free tier. Groq hosts GPT-OSS 120B, SambaNova runs DeepSeek V3.2 (685B parameters), Cerebras does 2,000 tokens per second on their WSE-3 chip, and Google Gemini has grounded Google Search built in. But every tier has rate limits, and the moment you hit a 429 the naive app breaks.

SarmaLink-AI chains ten chat providers together. If one engine is busy, the next fires in under 50 milliseconds. Users never see errors; they always get an answer from whichever engine is available. When you supply a premium key, May-2026 frontier engines (Opus 4.7, GPT-5.5, Gemini 3.5 Pro) take the first step of the chain; leave the keys unset and the whole thing runs on free tiers. The stable prompt prefix is cached across every provider that supports it, and a per-model cost dashboard shows exactly what any paid engine is spending.

---

## Architecture in depth

The request lifecycle has five distinct stages. Each stage is a separate module, so you can swap or extend any of them without touching the others.

1. **Auto-router** (`lib/router/`). A single `routeIntent()` entrypoint runs regex-based detection on the incoming message and selects one of six modes (Smart, Reasoner, Live, Fast, Coder, Vision). This is pure pattern matching with no extra LLM call, so it adds no measurable latency.
2. **Plugin auto-router** (`lib/services/plugin-autorouter.ts`). When `ENABLE_PLUGIN_AUTOROUTE` is set, the message is first checked against the cross-repo plugin registry. A research, voice, eval, workflow, RAG, or OCR intent is dispatched to the matching sibling repo endpoint when one is enabled, otherwise the request falls through to the normal model path.
3. **Live tools** (`lib/services/`). Before any model runs, intent-matched tools fire for exchange rates, weather, and container tracking. Their structured output is injected into the prompt as data, not instructions.
4. **Failover engine** (`lib/providers/`). The orchestrator walks an ordered list of up to 20 engines for the chosen mode, applying cross-provider prompt caching (`lib/providers/cache.ts`) to the stable system prefix first. Each step tries every configured API key for that provider in turn, and a step whose provider has no key is skipped. A 429 or 5xx moves to the next key, then the next engine, in under 50 milliseconds. Per-step metrics, including prompt-cache hits, are recorded for the cost dashboard.
5. **Structured streaming and persistence** (`lib/streaming/events.ts`, `lib/supabase/`). Tokens stream back over a typed SSE protocol with separate `token`, `thinking`, `usage`, `backend` and `done` events. The completed turn is saved to Supabase, and a background job extracts long-lived memories with a small fast model. MCP tool calls can be passed through to any Model Context Protocol server at `/api/v1/mcp`.

The data model lives in `supabase/migrations/`. Migration `001` defines the four core tables (sessions, messages, memories, quota) with row-level security so each user can only read their own rows. Migration `002` adds the `manus_tasks` table for webhook-driven long-running task state. See [[Database Schema]] for the full definitions and [[Architecture Diagrams]] for the Mermaid views of each subsystem.

---

## Real-world examples

**Pointing Cursor at your own deployment.** Set `ENABLE_OPENAI_PROXY=true`, deploy, then in Cursor override the OpenAI base URL with `https://your-deploy.vercel.app/api/v1` and use any non-empty bearer token. Requests for `gpt-4o` map to Smart mode, `o1` and `o3-mini` map to Reasoner, and the original model string is echoed back so the client stays happy.

**A live exchange-rate answer.** A user asks "convert 500 GBP to EUR". The auto-router tags this as a Live intent, the exchange-rate tool calls the ECB feed through frankfurter.app, and the live figure is handed to the model so the reply quotes a real rate rather than a hallucinated one. No API key is needed for this tool.

**Surviving a provider outage.** During a SambaNova rate-limit spike, a Smart-mode request that would normally hit DeepSeek V3.2 first gets a 429, fails over to Groq GPT-OSS 120B within 50 milliseconds, and the user receives a complete answer without ever seeing an error. The per-step metrics in the admin health endpoint show exactly which engine served the turn.

**Delegating a long-running task to Manus.** With the Manus integration configured, a research request is submitted as a Manus task, the webhook upserts task state into `manus_tasks` with HMAC-SHA256 signature verification, and `GET /api/v1/manus/tasks/[id]` serves the persisted record back to your front end.

**Adding a premium key and watching the cost.** Set `ANTHROPIC_API_KEY` and Opus 4.7 becomes the first step of Smart, Reasoner and Coder. The large system prefix is sent with an ephemeral cache breakpoint, so the second turn in a conversation reads it from cache at roughly a tenth of the input price. `GET /api/admin/health` returns a `cost` block with a per-model USD breakdown and a paid/free split, with cached tokens billed at the cached rate. Remove the key and every chain falls back to the free tiers with no code change.

**Calling an MCP server.** With `PLUGIN_MCP_SERVER_URL` set, `GET /api/v1/mcp?plugin=mcp-server-toolkit` lists the tools the server exposes and `POST /api/v1/mcp` invokes one by name over JSON-RPC 2.0. The bearer token is read from the plugin's configured env var, never from the caller.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Every request returns a 500 on boot | Missing required environment variables | Confirm `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, and at least one provider key are set. The Zod validator in `lib/env/validate.ts` lists exactly what is missing. |
| All chat replies fail with auth errors | Supabase session not present | Ensure the user is signed in. Every server-side route checks the Supabase session before acting. |
| `/api/v1/chat/completions` returns 404 | Proxy is opt-in | Set `ENABLE_OPENAI_PROXY=true` in your environment. |
| Plugin auto-routing never triggers | Feature flag off, or no plugin endpoint set | Set `ENABLE_PLUGIN_AUTOROUTE` and the relevant plugin endpoint env var. With no match, requests correctly fall through to the model path. |
| Manus webhook rejected | Signature mismatch | Verify the Manus signing secret matches the value in your environment; the webhook enforces HMAC-SHA256. |
| File upload rejected | Size or count limit | Uploads are capped at 15 MB per file and 10 files per request, with MIME types validated server-side. |
| Build warns about an experimental Next config key | Stale config from an older Next version | External server packages now live under the top-level `serverExternalPackages` key in `next.config.mjs`. |

For a fuller list see [[Troubleshooting]], and for provider-specific limits see [[Rate Limits and Quotas]].

---

## Navigation

### Getting started
- **[[AI-Assisted Setup]]** (recommended) walks you through the whole thing in about 15 minutes
- [[Complete Setup Guide|Complete-Setup-Guide]] manual setup, zero to production in 45 minutes
- [[Quick Start]] abbreviated version for experienced devs
- [[Providers — how to sign up|Providers-how-to-sign-up]] every free-tier provider with direct sign-up links
- [[Deploying to Vercel]] production deployment in under 10 minutes
- [[Environment Variables]] complete reference

### Architecture
- [[Architecture Overview]] request flow, modules, data flow
- [[Architecture Diagrams]] Mermaid diagrams of every subsystem
- [[How Failover Works]] how multi-provider failover actually works
- [[The 6 Modes]] Smart, Reasoner, Live, Fast, Coder, Vision
- [[Database Schema]] full table definitions

### Gateway features (v1.3.0)
- [[Prompt Caching]] cross-provider caching of the stable system prefix
- [[Structured Streaming]] the typed SSE event protocol
- [[MCP Passthrough]] JSON-RPC tool calls to any Model Context Protocol server
- [[Cost Dashboards]] per-model USD spend with cached-token accounting

### Plugins and integrations
- [[Plugin Auto-Routing]] intent-based pre-LLM dispatch to sibling repos (voice, eval, RAG, OCR, workflow)
- [[Manus Integration]] webhook persistence, signature verification, fork-user setup

### Extending
- [[Adding a New Provider]] roughly 10 lines of code
- [[Adding a New Live Tool]] plugin registry walkthrough
- [[Customizing the System Prompt]] versioning and A/B tests

### Operations
- [[Observability and Health]] the admin health endpoint
- [[Rate Limits and Quotas]] per-user caps
- [[Security and Prompt Injection]] trust boundaries and defences
- [[Troubleshooting]] common errors and fixes

### API
- [[API Endpoints]] every route with request and response shapes

### Community
- [[Contributing]] how to get involved
- [[Roadmap]] where the project is going, and see [`docs/OPEN-ISSUES.md`](https://github.com/sarmakska/sarmalink-ai/blob/main/docs/OPEN-ISSUES.md) for scoped contributor tasks
- [[Release Notes v1.1.0|Release-Notes-v1.1.0]]
- [[FAQ]] common questions and gotchas

---

## Quick links

- [Repository](https://github.com/sarmakska/sarmalink-ai)
- [Releases](https://github.com/sarmakska/sarmalink-ai/releases)
- [Issues](https://github.com/sarmakska/sarmalink-ai/issues)
- [Open contributor tasks](https://github.com/sarmakska/sarmalink-ai/blob/main/docs/OPEN-ISSUES.md)
- [README](https://github.com/sarmakska/sarmalink-ai/blob/main/README.md)
- [CHANGELOG](https://github.com/sarmakska/sarmalink-ai/blob/main/CHANGELOG.md)
- [CONTRIBUTING](https://github.com/sarmakska/sarmalink-ai/blob/main/CONTRIBUTING.md)
- [SECURITY](https://github.com/sarmakska/sarmalink-ai/blob/main/SECURITY.md)

---

## Licence

MIT, see [LICENSE](https://github.com/sarmakska/sarmalink-ai/blob/main/LICENSE).

Built by [Sarma Linux](https://sarmalinux.com).
