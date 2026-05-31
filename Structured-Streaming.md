# Structured Streaming

Every SSE frame SarmaLink-AI emits is one of a fixed set of typed events. The protocol is defined as a discriminated union with a serialiser, a validating parser, and a usage reader, so a client integrating against the stream works from a documented contract rather than reverse-engineering object literals.

Added in v1.3.0. Implementation: `lib/streaming/events.ts`. Tests: `__tests__/streaming.test.ts`.

---

## The event union

| Type | Payload | Meaning |
|---|---|---|
| `token` | `{ text }` | Visible answer token |
| `thinking` | `{ text }` | Reasoning token, separated so a UI can collapse it |
| `backend` | `{ label }` | Which backend engine served the turn |
| `auto_routed` | `{ to, label }` | The auto-router picked a mode different from the request |
| `image` | `{ url, source? }` | A generated or edited image |
| `sources` | `{ sources: [{ title?, uri }] }` | Grounding sources for a Live answer |
| `usage` | `{ promptTokens?, completionTokens?, cachedTokens?, cacheHit? }` | Token and prompt-cache accounting, emitted just before `backend` |
| `done` | `{ usage?, model?, tokensOut? }` | Terminal event; no frames follow |
| `error` | `{ message, code? }` | A recoverable error surfaced to the client |

---

## Forwards compatibility

A client should ignore any event whose `type` it does not recognise rather than erroring. That rule lets new event types ship without breaking existing consumers. The `parseEventLine` helper enforces this: it returns `{ ok: false }` for the `[DONE]` sentinel, non-data lines, malformed JSON, and unknown event types, so callers skip rather than throw.

---

## Using the helpers

```ts
import { serialiseEvent, parseEventLine } from '@/lib/streaming/events'

// Server: frame an event
const frame = serialiseEvent({ type: 'token', text: 'hello' })
// "data: {\"type\":\"token\",\"text\":\"hello\"}\n\n"

// Client: parse a line back into a typed event
const result = parseEventLine(line.trim())
if (result.ok && result.event.type === 'usage') {
    console.log('cached tokens:', result.event.cachedTokens)
}
```

`serialiseEvent` throws on an unknown event type, so a bug never ships a malformed frame. `readUsageFromProviderPayload` normalises the OpenAI and Anthropic usage shapes into a single `usage` event, including prompt-cache reads.

---

## See also

- [[Prompt Caching]]
- [[Cost Dashboards]]
- [[API Endpoints]]
