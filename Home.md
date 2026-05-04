# SarmaLink-AI Wiki

Open-source, multi-provider AI backend with automatic failover. Built by [Sarma Linux](https://sarmalinux.com). MIT License.

> 🚀 **v1.1.0 shipped on 2026-04-20** — OpenAI-compatible proxy at `/api/v1/chat/completions`, four new free-tier providers (GitHub Models · Cohere · Mistral · Ollama), per-step fallback metrics, 110 tests green. See [[Release Notes v1.1.0|Release-Notes-v1.1.0]] for details.

> **Source:** [github.com/sarmakska/sarmalink-ai](https://github.com/sarmakska/sarmalink-ai)

---

## Why this exists

Every major AI provider offers a free tier — Groq hosts GPT-OSS 120B, SambaNova runs DeepSeek V3.2 (685B parameters), Cerebras does 2,000 tokens/sec on their WSE-3 chip, Google Gemini has grounded Google Search built in, GitHub Models serves o3-mini and GPT-4o for free. But every tier has rate limits. Hit a 429 and the app breaks.

**SarmaLink-AI chains them together.** If one engine is busy, the next fires in under 50 milliseconds. Users never see errors — they always get an answer, from whichever engine is available. Ollama is the final step on every mode so the engine still answers when the internet drops.

---

## Navigation

### Getting started
- ⭐ **[[AI-Assisted Setup]]** — let AI set it up for you in 15 minutes (recommended)
- [[Complete Setup Guide|Complete-Setup-Guide]] — manual setup, zero to production in 45 minutes
- [[Quick Start]] — abbreviated version for experienced devs
- [[Providers — how to sign up|Providers-how-to-sign-up]] — every free-tier provider with direct sign-up links
- [[Deploying to Vercel]] — production deployment in under 10 minutes
- [[Environment Variables]] — complete reference

### Architecture
- [[Architecture Overview]] — request flow, modules, data flow
- [[Architecture Diagrams]] — Mermaid diagrams of every subsystem
- [[How Failover Works]] — how multi-provider failover actually works
- [[The 6 Modes]] — Smart, Reasoner, Live, Fast, Coder, Vision
- [[Database Schema]] — full table definitions

### Plugins & integrations
- [[Plugin Auto-Routing]] — intent-based pre-LLM dispatch to sibling repos (voice, eval, RAG, OCR, workflow)
- [[Manus Integration]] — webhook persistence, signature verification, fork-user setup

### Extending
- [[Adding a New Provider]] — 10 lines of code
- [[Adding a New Live Tool]] — plugin registry walkthrough
- [[Customizing the System Prompt]] — versioning and A/B tests

### Operations
- [[Observability and Health]] — the admin health endpoint
- [[Rate Limits and Quotas]] — per-user caps
- [[Security and Prompt Injection]] — trust boundaries and defences
- [[Troubleshooting]] — common errors and fixes

### API
- [[API Endpoints]] — every route with request/response shapes

### Community
- [[Contributing]] — how to get involved
- [[Roadmap]] — where the project is going — and see [`docs/OPEN-ISSUES.md`](https://github.com/sarmakska/sarmalink-ai/blob/main/docs/OPEN-ISSUES.md) for scoped contributor tasks
- [[Release Notes v1.1.0|Release-Notes-v1.1.0]]
- [[FAQ]] — common questions and gotchas

---

## Quick links

- [Repository](https://github.com/sarmakska/sarmalink-ai)
- [Releases](https://github.com/sarmakska/sarmalink-ai/releases)
- [Latest release — v1.1.0](https://github.com/sarmakska/sarmalink-ai/releases/tag/v1.1.0)
- [Issues](https://github.com/sarmakska/sarmalink-ai/issues)
- [Open contributor tasks](https://github.com/sarmakska/sarmalink-ai/blob/main/docs/OPEN-ISSUES.md)
- [README](https://github.com/sarmakska/sarmalink-ai/blob/main/README.md)
- [CHANGELOG](https://github.com/sarmakska/sarmalink-ai/blob/main/CHANGELOG.md)
- [CONTRIBUTING](https://github.com/sarmakska/sarmalink-ai/blob/main/CONTRIBUTING.md)
- [SECURITY](https://github.com/sarmakska/sarmalink-ai/blob/main/SECURITY.md)

---

## License

MIT — see [LICENSE](https://github.com/sarmakska/sarmalink-ai/blob/main/LICENSE).

Built by [Sarma Linux](https://sarmalinux.com).
