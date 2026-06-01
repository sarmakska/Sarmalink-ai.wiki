# Auto-Routing

`lib/v2/auto-route.ts` returns a model tier for a free-text user message.

The function is two-layer:

1. **Regex pre-filter**. Handles the obvious cases such as fenced code blocks, image verbs (`generate an image of`, `draw me`), time-sensitive words (`today`, `latest`, `weather`), and attached images. Returns immediately when it matches.
2. **LLM fallback**. When the regex returns nothing, the function asks the gateway's fast tier (Groq Llama 3.3 70B) for a single-word classification, capped at four output tokens and a four-second timeout.

The seven tiers are `code`, `live`, `reasoner`, `fast`, `smart`, `vision`, `image`. Add new tiers by editing the Zod enum and the prompt.

## Gating

The classifier is a no-op unless `ENABLE_AUTO_ROUTE=1`. When disabled it returns `{ tier: 'smart', method: 'disabled', confidence: 0 }`, so callers can wire it in without changing default behaviour.

## Example

```ts
import { autoRoute } from '@/lib/v2/auto-route'

const decision = await autoRoute({
    message: 'What is the weather in London today?',
    hasImageAttachment: false,
})
// decision.tier === 'live', decision.method === 'regex'
```

## Input and output schemas

Both schemas are exported as Zod objects so call sites can validate independently:

- `AutoRouteInputSchema` requires `message: string` (1 to 8000 chars) and optional `hasImageAttachment: boolean`.
- `AutoRouteOutputSchema` returns `{ tier, method: 'disabled' | 'regex' | 'llm' | 'fallback', confidence: number }`.
