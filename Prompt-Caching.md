# Prompt Caching

SarmaLink-AI sends a large, stable system prompt on every turn. The visible part of a request, the user's latest message, is small; the prefix is the same across every turn in a mode. Every frontier provider now bills a cached prefix at a fraction of the input rate, but each does it differently. The caching layer normalises those differences so the failover runner opts in with a single call, regardless of which engine wins the step.

Added in v1.3.0. Implementation: `lib/providers/cache.ts`. Tests: `__tests__/cache.test.ts`.

---

## How each provider caches

| Provider | Mechanism | What the layer does |
|---|---|---|
| Anthropic (Opus 4.7) | Explicit `cache_control: { type: "ephemeral" }` breakpoints | Rewrites the system message into structured content and marks the long prefix as ephemeral, so it is cached and re-read at roughly a tenth of the input price |
| OpenAI-compatible (GPT-5.5, Groq, OpenRouter, Cerebras, Mistral) | Implicit prefix caching keyed on `prompt_cache_key` | Sets a stable `prompt_cache_key` so identical prefixes under the same key hit the cache automatically |
| Gemini (3.5 Pro) | Implicit caching on the grounded path | Surfaces a stable cache key so hits can be correlated in telemetry |

A provider with no caching support (for example `gemini-grounded` on the chat path) is left untouched.

---

## When it engages

Caching engages only when the system prefix is at least 1 KB, since short prompts gain nothing and can incur a write penalty. The layer is pure: it takes a request body and returns a new body with the right directives applied, never mutating the input.

The runner keys the cache on the selected mode (`sarmalink-smart`, `sarmalink-coder`, and so on), so each mode's stable prefix is cached independently.

---

## Turning it off

Caching is on by default. Set `ENABLE_PROMPT_CACHE=false` in the environment to disable it entirely; every request then goes out without caching directives.

---

## Seeing the savings

The runner reads the cache-hit count out of the provider's terminal usage block, normalising the OpenAI shape (`usage.prompt_tokens_details.cached_tokens`) and the Anthropic shape (`usage.cache_read_input_tokens`). It emits a `usage` SSE event carrying `cachedTokens` and `cacheHit`, and the per-model cost dashboard bills those tokens at the cached rate. See [[Structured Streaming]] and [[Cost Dashboards]].

---

## See also

- [[Structured Streaming]]
- [[Cost Dashboards]]
- [[How Failover Works]]
