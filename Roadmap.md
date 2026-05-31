# Roadmap

Where SarmaLink-AI is going. Rough priorities, not firm commitments.

> 📝 **For scoped contributor tasks with acceptance criteria, see [`docs/OPEN-ISSUES.md`](https://github.com/sarmakska/sarmalink-ai/blob/main/docs/OPEN-ISSUES.md)** — the canonical list of what's open for PRs, graded by difficulty (`good first issue` / `help wanted` / `refactor`).

Open [an issue](https://github.com/sarmakska/sarmalink-ai/issues) if you want to contribute to any of these.

---

## Now (v1.x)

Shipped in v1.0 and v1.1.0 (2026-04-20):

- ✅ Multi-provider failover with automatic failover
- ✅ 6 specialised modes (Smart, Reasoner, Live, Fast, Coder, Vision)
- ✅ Live data tools (exchange rates, weather, container tracking)
- ✅ Image generation and editing via FLUX.2 klein
- ✅ Persistent memory across conversations
- ✅ Document analysis (PDF, Excel, Word)
- ✅ Supabase auth + session storage
- ✅ Cloudflare R2 file storage with signed URLs
- ✅ GitHub Actions CI + CodeQL + Dependabot
- ✅ Branch protection and PR workflow
- ✅ Typed repository layer (zero `as any` in data path)
- ✅ Prompt injection sanitization
- ✅ Observability endpoint (`/api/admin/health`) — now with per-step `fallbackUsage` metrics (v1.1.0)
- ✅ Plugin registry for tools
- ✅ Vitest test harness — 151 tests (v1.3.0)
- ✅ **Frontier adapters** (v1.3.0) — Opus 4.7, GPT-5.5 and Gemini 3.5 Pro at the head of Smart/Reasoner/Coder/Live, opt-in via keys
- ✅ **Cross-provider prompt caching** (v1.3.0) — Anthropic ephemeral, OpenAI-compatible prefix, Gemini implicit
- ✅ **Structured streaming protocol** (v1.3.0) — typed SSE event union with serialiser, parser and usage reader
- ✅ **MCP tool-call passthrough** (v1.3.0) — JSON-RPC 2.0 tools/list and tools/call at `/api/v1/mcp`
- ✅ **Per-model cost dashboards** (v1.3.0) — list-price table and per-model USD breakdown in `/api/admin/health`
- ✅ **OpenAI-compatible proxy at `/api/v1/chat/completions`** (v1.1.0) — Cursor, VS Code AI, AnythingLLM all work as OpenAI clients
- ✅ **GitHub Models provider** (v1.1.0) — `o3-mini`, `gpt-4o`, `gpt-4o-mini`, Mistral Large 2 via a GitHub PAT
- ✅ **Cohere Command R+ provider** (v1.1.0)
- ✅ **Mistral La Plateforme provider** (v1.1.0) — Codestral + Pixtral-12B
- ✅ **Ollama local fallback** (v1.1.0) — last step of every cloud failover
- ✅ **Supabase CLI bootstrap** (v1.1.0) — `npx supabase db push`
- ✅ **Failover integration tests** (v1.1.0) — 6 tests covering 429, 5xx, throws, `<think>` routing
- ✅ **Silent tool failures surfaced** (v1.1.0) — revoked keys now visible on `/api/admin/health`

---

## Next (v1.4 and beyond)

### Developer experience

- [ ] Reference chat UI, unstyled and functional, shipping in `/examples/basic-ui/`
- [ ] CLI smoke-test tool (`npm run smoke-test`) that verifies every configured provider
- [ ] Auto-generated Supabase types via `supabase gen types`
- [ ] Versioned prompt system with A/B test support

### Observability

- [ ] Admin dashboard UI (`/admin/dashboard`) consuming the health endpoint, including the new `cost` block
- [ ] Per-hour breakdown of provider stats
- [ ] Alerting webhook configuration
- [ ] Request-tracing IDs in all logs
- [x] Per-model cost tracking for paid providers (shipped in v1.3.0)

### Security hardening

- [ ] Rate limiting at the edge (Upstash Redis + `@upstash/ratelimit`)
- [ ] Tool result classifier to detect outputs that contain injection attempts
- [ ] RLS policy audit script
- [ ] OpenAPI spec for all endpoints

---

## Soon (v2.x)

### v2.0: Platform features

- [ ] Team workspaces — shared quotas, shared memory pools
- [ ] Per-team custom system prompts
- [ ] Role-based access to modes (e.g. Vision only for premium users)
- [ ] SSO integration (Google Workspace, Microsoft Azure AD)
- [ ] Audit logs for compliance

### v2.1: Tool-use model routing

- [ ] OpenAI function-calling style tools (structured outputs)
- [ ] Dynamic tool selection based on LLM reasoning, not regex
- [ ] Tool chaining (weather → flight times → booking URL)
- [ ] User-defined tools (YAML config, not code)

### v2.2: Document intelligence

- [ ] Async document extraction pipeline
- [ ] Chunk-based storage with metadata
- [ ] Vector search via pgvector
- [ ] Citations tied to page/section, not whole documents
- [ ] Summary caching for large PDFs

---

## Later (v3.x and beyond)

### Voice

- [ ] Speech-to-text input (Whisper)
- [ ] Text-to-speech output (ElevenLabs / browser native)
- [ ] Real-time voice chat mode

### Multi-modal

- [ ] Image input to all modes (not just Vision)
- [ ] Video analysis (frame-by-frame + transcript)
- [ ] Audio analysis (music, speech, sound effects)

### Agents

- [ ] Scheduled tasks ("summarise my emails every Monday 9am")
- [ ] Background research agents
- [ ] Multi-agent orchestration (researcher + writer + editor)

### Integrations

- [ ] Slack / Discord bots built on SarmaLink-AI API
- [ ] VS Code extension (Coder mode in the editor)
- [ ] Browser extension for in-page AI assist
- [ ] API gateway that proxies OpenAI SDK calls to SarmaLink-AI

---

## Not planned

Things people sometimes ask for that aren't on the roadmap:

- **Proprietary UI components** — the project stays headless; UIs live in forks or separate repos
- **Paid-only features** — everything must work on free tiers
- **Cloud-hosted SaaS version** — self-hosting is the model
- **Windows-specific installer** — web app, runs on any Node host
- **iOS/Android native apps** — use the API, build your own client
- **Migration tools from other chat platforms** — probably not; it's not the value-add

---

## How priorities get set

The roadmap is a guideline, not a contract. Priorities shift based on:

1. **User feedback** — what people actually ask for in issues
2. **Contributor interest** — features someone's willing to build
3. **Security / stability** — bugs and vulnerabilities jump the queue
4. **Technology changes** — new free-tier providers, new free models

If you see something on the roadmap you want sooner, comment on the relevant issue or open a PR.

---

## How to influence the roadmap

1. **Open an issue** describing your use case and why it matters
2. **Upvote existing issues** — the most-reacted-to ones get priority
3. **Submit a PR** — anything you build yourself becomes part of the roadmap
4. **Share publicly** — if SarmaLink-AI helps your project, say so on social media or write about it

---

## See also

- [[Contributing]] — how to work on roadmap items
- [[FAQ]] — common questions about direction
- [GitHub issues](https://github.com/sarmakska/sarmalink-ai/issues) — live discussion
