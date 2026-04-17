# Contributing to SarmaLink-AI

Contributions are welcome and appreciated. This page complements the short [CONTRIBUTING.md](https://github.com/sarmakska/sarmalink-ai/blob/main/CONTRIBUTING.md) in the repo with more detail on how to get involved, what kinds of contributions are most valued, and the standards you'll be held to.

---

## What kinds of contributions are valued?

### Very welcome

- **New AI providers** — any OpenAI-compatible free-tier service that fits the failover chain model
- **New live tools** — anything that fetches real-world data without requiring paid keys (stocks, sports scores, flight status, unit conversion, etc.)
- **Bug fixes** — especially around edge cases in the failover chain (rate limits, empty streams, malformed SSE)
- **Security hardening** — sanitization improvements, injection-pattern additions, RLS policy fixes
- **Test coverage** — more unit tests, integration tests, property-based tests
- **Documentation** — wiki pages, inline comments, architectural explanations
- **Performance** — streaming optimizations, failover latency reductions

### Welcome with discussion

- **New modes** — post an issue first; the 6 modes cover most use cases
- **UI components** — the repo intentionally ships no chat UI, but helper components (markdown renderer, code block styling) could land in a new `/components` folder
- **Database schema changes** — must be backwards-compatible or introduce a new migration

### Not accepted

- **Paid-tier providers as defaults** — the project is about showcasing free-tier AI. Paid providers can be *added* but must be opt-in and never replace free defaults
- **Vendor branding** — "powered by X" stickers in the UI are out of scope
- **AI-generated PRs without human review** — use AI to help, but you submit and stand behind the change
- **Breaking changes without a migration path** — v1.x is stable; any schema or API change must be additive

---

## Getting started

### 1. Set up your dev environment

Follow [[Quick Start]]. You'll need:
- Node.js 20+
- A Supabase project (free tier)
- At least one AI provider key (Groq is easiest)

### 2. Find something to work on

- **[Good first issues](https://github.com/sarmakska/sarmalink-ai/labels/good%20first%20issue)** — small, self-contained tasks suitable for newcomers
- **[Help wanted](https://github.com/sarmakska/sarmalink-ai/labels/help%20wanted)** — specifically flagged as needing community input
- **[Discussions](https://github.com/sarmakska/sarmalink-ai/discussions)** — propose your own ideas before writing code

Or just open an issue describing what you want to build. Maintainer will typically respond within 48 hours.

### 3. Fork and branch

```bash
git clone https://github.com/YOUR_USERNAME/sarmalink-ai.git
cd sarmalink-ai
git remote add upstream https://github.com/sarmakska/sarmalink-ai.git
git checkout -b feat/your-change
```

### 4. Make your changes

Keep PRs small and focused on one concern. A PR that adds a new provider AND refactors the memory system AND adds five new tools will be asked to split.

### 5. Verify locally before pushing

```bash
npm test              # must pass — 40+ tests
npx tsc --noEmit      # must pass — zero errors
npx next lint         # must pass — zero warnings
npm run build         # must pass — production build works
```

All four are gated by CI. If any fails, your PR is blocked.

### 6. Commit with conventional format

```bash
git commit -m "feat(scope): short description"  \
  -m "Longer explanation of the change: what it does, why it's needed,  \
      any trade-offs you made."
```

Prefixes: `feat`, `fix`, `refactor`, `perf`, `test`, `docs`, `chore`, `ci`, `build`, `style`, `revert`.

### 7. Push and open a PR

```bash
git push -u origin feat/your-change
```

Then go to GitHub and open a pull request. Fill in the PR template (auto-populated from `.github/PULL_REQUEST_TEMPLATE.md`).

---

## Code standards

### TypeScript

- **No `any`** in new code. If you're sure you need it, add an inline comment explaining why
- **Prefer interfaces over type aliases** for object shapes
- **Use `@/` alias** for internal imports, not relative paths like `../../`
- **Document public APIs** with JSDoc comments explaining intent, not implementation

### Style

- **4-space indents, single quotes, no semicolons at line end** (or match the existing file)
- **No new dependencies without discussion** — we keep the dependency tree small
- **No emoji in code** unless the function is genuinely display-related

### Tests

Every new public function should have at least one unit test in `__tests__/`:

```ts
describe('your function name', () => {
    it('does the expected thing', () => {
        expect(yourFunction('input')).toBe('output')
    })

    it('handles the edge case', () => {
        expect(yourFunction('')).toBe(null)
    })
})
```

For changes to existing logic, either add tests that would have caught the bug, or update the existing tests to cover the new behaviour.

### Documentation

- Update `CHANGELOG.md` under `[Unreleased]` for any user-facing change
- Update the relevant wiki page if architecture, setup, or behaviour changes
- Update `.env.example` if a new env var was added
- Update `README.md` only for significant feature additions

---

## Commit message style

Conventional Commits with a twist — the commit BODY should explain WHY, not WHAT. The diff shows what changed.

```
✓ Good:
feat(tools): add stock price lookup via Yahoo Finance

Adds support for queries like "what's $AAPL today?" or "NVDA stock price".
Uses Yahoo Finance's public quote API — no key required. Falls back to
the generic web search if Yahoo is down.

Free-tier capacity: unlimited for now. Yahoo's public API has no
documented rate limit, though I'd expect they'd add one if abuse
started. Not a concern at our scale.

✗ Bad:
feat: added new tool
```

If you've touched multiple unrelated concerns, use multiple commits:

```
feat(tools): add stock price lookup
docs(wiki): add stock tool to provider list
test(tools): unit tests for stock ticker extraction
```

---

## Review process

### What reviewers look for

1. **Does it follow the standards above?** (TypeScript, tests, docs)
2. **Does it make the codebase simpler or more complex?** Simpler wins
3. **Does it preserve the zero-leaks policy?** No hardcoded keys, no company-specific code
4. **Does it introduce a new failure mode?** New failovers that can hang, new tools that can crash, etc.
5. **Is the change proportionate to the problem?** A 500-line PR to fix a typo is suspicious

### Timeline

- First response within 48 hours (usually much faster)
- Initial review with feedback: 3-5 days for small PRs, longer for large ones
- Once feedback addressed and CI green: merged same day

### What to do if you disagree with feedback

Say so. The maintainer isn't always right. If you have a clear rationale for keeping your approach, write it out in a PR comment. Constructive disagreement is welcomed; silent resentment is not.

---

## Security contributions

**Never open a public issue for a security vulnerability.**

Instead:
1. Email helpme@sarmalinux.com with full details
2. Wait for acknowledgement (72 hour target)
3. Coordinate on a disclosure timeline
4. Submit your fix as a PR once the fix timeline is agreed

Credited in release notes unless you prefer anonymity.

See [SECURITY.md](https://github.com/sarmakska/sarmalink-ai/blob/main/SECURITY.md) for full details.

---

## Recognition

All contributors are added to the **Contributors** section of the README and tagged in release notes.

Significant contributions (major features, sustained maintenance help) may be offered commit access.

---

## Code of conduct

This project follows the [Contributor Covenant](https://www.contributor-covenant.org/version/2/1/code_of_conduct/). In short:

- Be respectful and assume good intent
- Disagree on code, never on people
- English is fine, but plain English is better than jargon
- Criticism should target the work, not the person

Violations can be reported to helpme@sarmalinux.com.

---

## FAQ for contributors

### "Can I rewrite the failover runner?"

Probably not as an external contribution. The failover chain is load-bearing and any rewrite needs extensive testing. Small improvements (new error types, better logging, additional hooks) are welcome.

### "Can I port SarmaLink-AI to a different framework (SvelteKit, Nuxt, etc.)?"

That would be a fork, not a contribution. Happy to link to good forks from the main README.

### "Can I add my product as a featured example?"

Open an issue describing your use case. If it demonstrates SarmaLink-AI in production, yes.

### "Do I need to sign a CLA?"

No. The MIT License covers both the project and contributions. By submitting a PR, you confirm you have the right to license the contribution under MIT.

### "Can I use the SarmaLink-AI name for my fork?"

No — the name and "Built by Sarma Linux" attribution are reserved. Your fork should have its own name. The code itself is MIT-licensed and you can do anything with it; just don't claim it's *the* SarmaLink-AI.

### "What's the maintainer's bus factor?"

Currently 1 (Sarma Linux). That's an open risk. Contributors who show sustained interest may be offered co-maintainer status.

---

## See also

- [CONTRIBUTING.md in the repo](https://github.com/sarmakska/sarmalink-ai/blob/main/CONTRIBUTING.md) — canonical short version
- [SECURITY.md](https://github.com/sarmakska/sarmalink-ai/blob/main/SECURITY.md) — vulnerability disclosure
- [[FAQ]] — general project questions
