# Adding a New Provider

Any AI provider that exposes an OpenAI-compatible chat completions endpoint can be added to SarmaLink-AI in under 10 lines of code.

---

## Example: adding Fireworks AI

### 1. Register the provider type

Edit `lib/ai-models.ts`:

```ts
export type ProviderType =
  | "groq"
  | "cerebras"
  | "sambanova"
  | "gemini-grounded"
  | "openrouter"
  | "openrouter-free"
  | "fireworks"        // ← new
```

### 2. Add the endpoint

Edit `lib/providers/registry.ts`:

```ts
export function providerEndpoint(provider: ProviderType): string | null {
    switch (provider) {
        case 'groq': return 'https://api.groq.com/openai/v1/chat/completions'
        case 'cerebras': return 'https://api.cerebras.ai/v1/chat/completions'
        case 'sambanova': return 'https://api.sambanova.ai/v1/chat/completions'
        case 'openrouter':
        case 'openrouter-free': return 'https://openrouter.ai/api/v1/chat/completions'
        case 'fireworks': return 'https://api.fireworks.ai/inference/v1/chat/completions'  // ← new
        default: return null
    }
}
```

### 3. Collect keys from env

Edit `lib/env/validate.ts`:

```ts
export function loadEnv(): EnvConfig {
    // ... existing ...

    const providers = {
        groq: collectKeys('GROQ_API_KEY', 15),
        cerebras: collectKeys('CEREBRAS_API_KEY', 8),
        sambanova: collectKeys('SAMBANOVA_API_KEY', 8),
        gemini: [/* ... */],
        openrouter: collectKeys('OPENROUTER_API_KEY', 5),
        tavily: collectKeys('TAVILY_API_KEY', 8),
        cloudflare: collectCloudflarePairs(),
        fireworks: collectKeys('FIREWORKS_API_KEY', 5),  // ← new
    }

    // ... rest unchanged
}
```

Also update the `EnvConfig` interface at the top of the same file:

```ts
providers: {
    // ... existing ...
    fireworks: string[]
}
```

### 4. Expose the keys

Edit `providerKeys()` in `lib/providers/registry.ts`:

```ts
export function providerKeys(provider: ProviderType): string[] {
    const e = env()
    switch (provider) {
        case 'groq': return e.providers.groq
        case 'cerebras': return e.providers.cerebras
        case 'sambanova': return e.providers.sambanova
        case 'openrouter':
        case 'openrouter-free': return e.providers.openrouter
        case 'fireworks': return e.providers.fireworks  // ← new
        default: return []
    }
}
```

### 5. Add models to one or more failovers

Edit `lib/ai-models.ts`:

```ts
smart: {
    // ...
    failover: [
        { provider: "sambanova", model: "DeepSeek-V3.2", label: "SambaNova DeepSeek V3.2" },
        { provider: "groq", model: "openai/gpt-oss-120b", label: "Groq GPT-OSS 120B" },
        // ... existing ...
        { provider: "fireworks", model: "accounts/fireworks/models/llama-v3p3-70b-instruct",
          label: "Fireworks Llama 3.3 70B" },  // ← new
    ],
},
```

### 6. Document in `.env.example`

```
# Fireworks AI (free tier: $1 credit at signup)
# Sign up: https://fireworks.ai
FIREWORKS_API_KEY="fw_your_key_here"
# FIREWORKS_API_KEY_2="..."
```

### 7. Add a test

Edit `__tests__/registry.test.ts`:

```ts
describe('providerEndpoint', () => {
    // ... existing tests ...
    it('returns the correct URL for fireworks', () => {
        expect(providerEndpoint('fireworks')).toBe('https://api.fireworks.ai/inference/v1/chat/completions')
    })
})
```

### 8. Verify

```bash
npm test
npx tsc --noEmit
npx next lint
npm run build
```

All should pass.

### 9. Commit

```bash
git add lib/ai-models.ts lib/providers/registry.ts lib/env/validate.ts __tests__/registry.test.ts .env.example
git commit -m "feat(providers): add Fireworks AI to failover" \
  -m "Fireworks offers \$1 free credit at signup. Added to the Smart failover at step N, after the primary SambaNova/Groq engines but before the OpenRouter :free fallback pool."
```

---

## Providers that need special handling

Some providers don't fit the OpenAI-compatible pattern:

### Google Gemini (grounded search)

Gemini's grounded search uses `https://generativelanguage.googleapis.com/v1beta/models/{MODEL}:generateContent` — not OpenAI-compatible. It has its own handler in the route. Don't add Gemini via the generic registry.

### Anthropic (Opus 4.7)

Anthropic is now a first-class provider, added in v1.3.0. It is wired through Anthropic's OpenAI-compatible endpoint (`https://api.anthropic.com/v1/chat/completions`), so it slots into the generic registry like any other OpenAI-compatible provider. The one extra requirement is the `anthropic-version` header, which `providerHeaders()` adds for the `anthropic` provider (pinned by `ANTHROPIC_VERSION`, default `2023-06-01`). Keys come from `ANTHROPIC_API_KEY` (and `_2` and so on). This is the pattern to copy if you add another provider that needs a static header beyond the bearer token.

Prompt caching is applied to Anthropic via an explicit ephemeral `cache_control` breakpoint on the system message, handled centrally in `lib/providers/cache.ts`, so you do not need to special-case it when adding the provider.

### Local models (Ollama, LM Studio)

Ollama is OpenAI-compatible at `http://localhost:11434/v1/chat/completions`. Add it like any other provider, but be aware that local models can be slow and will block the failover chain if not rate-limited client-side.

---

## Tips

- **Start with more keys.** Use the Gmail `+alias` trick to create 3-5 accounts on the same service. More keys = more rate-limit headroom.
- **Test each key individually.** Some providers issue keys that look valid but return 401 on first use. Test with a simple curl before adding to failover.
- **Order by speed for Fast mode, by quality for Smart mode.** Users expect 41ms on Fast; they expect quality on Smart.
- **Keep the `:free` fallback last.** OpenRouter `:free` models are slow and often rate-limited. They're a safety net, not primary.

---

## See also

- [[Providers — how to sign up|Providers-how-to-sign-up]] — free-tier sign-up links for every provider
- [[How Failover Works]] — how the runner iterates providers
- [[Environment Variables]] — reference for every env var
