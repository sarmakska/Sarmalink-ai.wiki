# SarmaLink-AI Wiki

Open-source, multi-provider AI assistant with automatic failover. Built by [Sarma Linux](https://sarmalinux.com). MIT License.

> **Source:** [github.com/sarmakska/sarmalink-ai](https://github.com/sarmakska/sarmalink-ai)

---

## Why this exists

Every major AI provider offers a free tier — Groq hosts GPT-OSS 120B, SambaNova runs DeepSeek V3.2 (685B parameters), Cerebras does 2,000 tokens/sec on their WSE-3 chip, Google Gemini has grounded Google Search built in. But every tier has rate limits. Hit a 429 and the app breaks.

**SarmaLink-AI chains them together.** If one engine is busy, the next fires in under 50 milliseconds. Users never see errors — they always get an answer, from whichever engine is available.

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
- [[Roadmap]] — where the project is going
- [[FAQ]] — common questions and gotchas

---

## Quick links

- [Repository](https://github.com/sarmakska/sarmalink-ai)
- [Releases](https://github.com/sarmakska/sarmalink-ai/releases)
- [Issues](https://github.com/sarmakska/sarmalink-ai/issues)
- [README](https://github.com/sarmakska/sarmalink-ai/blob/main/README.md)
- [CONTRIBUTING](https://github.com/sarmakska/sarmalink-ai/blob/main/CONTRIBUTING.md)
- [SECURITY](https://github.com/sarmakska/sarmalink-ai/blob/main/SECURITY.md)
- [CHANGELOG](https://github.com/sarmakska/sarmalink-ai/blob/main/CHANGELOG.md)

---

## License

MIT — see [LICENSE](https://github.com/sarmakska/sarmalink-ai/blob/main/LICENSE).

Built by [Sarma Linux](https://sarmalinux.com).
