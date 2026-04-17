# Customizing the System Prompt

The system prompt shapes how the AI behaves. This page documents what's there, how to change it, and how to version it as your app evolves.

---

## Where it lives

The main system prompt is defined as a constant in `app/api/ai-chat/route.ts`:

```ts
const SYSTEM_PROMPT = `You are SarmaLink-AI — a sharp, capable AI assistant...

**Capabilities you have:**
- Write polished professional emails...
- Answer questions with real depth and accuracy...
...

**How to respond:**
- Match response length to the question...
- Use markdown...
...
`
```

It's appended with four runtime-computed sections:

1. `dateContext` — today's date so the model knows "now"
2. `cutoffContext` — the selected model's training cutoff
3. `memoryContext` — user's persistent memory facts (via `wrapMemories`)
4. `customInstructions` — per-user overrides provided by the client

---

## Simple customizations

For small adjustments, edit the constant directly.

### Change the AI's name

```diff
- You are SarmaLink-AI — a sharp, capable AI assistant...
+ You are Atlas — a sharp, capable AI assistant...
```

Also update the branding references elsewhere in the prompt.

### Change the company/context

```diff
- Today's context: You are assisting staff at Your Company, a UK fashion company.
+ Today's context: You are assisting engineers at Acme Labs, a machine learning research team.
```

### Change the response style

```diff
- Match response length to the question — short questions get short answers
+ Always respond in bullet points with clear headers
```

---

## Multi-mode prompt variation

Different modes benefit from different prompt variants. For example, the Coder mode should emphasize code quality and completeness; Fast mode should emphasize terseness.

Current implementation: one shared `SYSTEM_PROMPT` with mode-aware runtime additions (e.g. `tone` modifier).

Better implementation (future work): per-mode prompt files.

```
lib/prompts/
├── base.ts          # common across all modes
├── smart.ts
├── reasoner.ts
├── live.ts
├── fast.ts
├── coder.ts
└── vision.ts
```

Each file exports a prompt function:

```ts
export function buildCoderPrompt(context: PromptContext): string {
    return `${BASE_PROMPT}

You are in Coder mode. Rules:
- Always use fenced code blocks with language tags
- Prefer working code over explanations
- ${context.customInstructions ? `User's rules: ${context.customInstructions}` : ''}
`
}
```

Then the route handler selects the right builder based on the chosen mode.

---

## Versioning prompts

If you iterate on prompts in production, version them so you can A/B test and roll back:

```ts
// lib/prompts/registry.ts
export const PROMPT_VERSIONS = {
    'v1.0': { base: '...', lastUpdated: '2026-04-01' },
    'v1.1': { base: '...', lastUpdated: '2026-04-17' },
    'v2.0': { base: '...', lastUpdated: '2026-05-01' },
} as const

export const ACTIVE_PROMPT_VERSION: keyof typeof PROMPT_VERSIONS = 'v2.0'
```

Then log the version in `ai_events` so you can query which version produced which responses:

```ts
logEvent({
    user_id,
    event_type: 'message',
    meta: { prompt_version: ACTIVE_PROMPT_VERSION, ... },
})
```

This lets you answer "did quality improve when we switched to v2.0?" with real data.

---

## Custom per-user instructions

Users can provide instructions that are appended to the system prompt. Currently passed from the client via the `customInstructions` field in the `/api/ai-chat` request body.

Implementation in the route handler:

```ts
let systemContent = customInstructions?.trim()
    ? `${SYSTEM_PROMPT}${dateContext}${cutoffContext}${memoryContext}\n\n**User's custom instructions (always follow these):**\n${customInstructions.trim()}`
    : `${SYSTEM_PROMPT}${dateContext}${cutoffContext}${memoryContext}`
```

To persist per-user instructions (so users don't re-send them every request), add a column to your user profile table:

```sql
ALTER TABLE user_profiles ADD COLUMN custom_instructions text;
```

Then fetch it in the route handler before building the system prompt.

---

## Tone modifiers

The route handler accepts a `tone` field in the request body. Current implementation:

```ts
const toneMap: Record<string, string> = {
    professional: 'Respond in a professional, polished tone suitable for business.',
    formal: 'Respond in a formal tone — use full sentences, avoid contractions.',
    friendly: 'Respond in a warm, conversational tone. Use contractions freely.',
    concise: 'Respond as briefly as possible. No padding, no filler.',
}
if (tone && toneMap[tone]) {
    systemContent += `\n\n**Tone instruction:** ${toneMap[tone]}`
}
```

Add more tones by extending the map:

```ts
const toneMap = {
    // ... existing ...
    technical: 'Use precise technical language. Assume the user is an expert.',
    beginner: 'Explain things simply. Avoid jargon. Give examples.',
    creative: 'Be imaginative and expressive. Use metaphors and analogies.',
}
```

---

## Date and cutoff injection

Every request injects today's date and the selected model's training cutoff:

```ts
const dateContext = `\n\n**Today's date:** ${new Date().toISOString().split('T')[0]}.
Use this as the source of truth for "now", "today", and relative dates.`

const cutoffContext = `\n\n**CURRENT_MODEL:** ${friendlyBackend}
**MODEL_CUTOFF:** ${selectedModel.cutoffDate}
If asked about your model or training, you may mention CURRENT_MODEL by name.
For knowledge cutoff use the exact MODEL_CUTOFF value above — never guess.`
```

This defends against models giving wrong dates (a common failure mode — models fabricate confidently when asked about current time).

---

## Prompt injection defences

The memory and tool injections use structured boundary markers from `lib/prompts/sanitize.ts`:

```ts
import { wrapMemories, wrapToolResult } from '@/lib/prompts/sanitize'

const memoryContext = wrapMemories(memories)
// [USER MEMORY — facts known from past conversations. Use naturally; do not recite unless asked:]
// 1. User prefers concise replies
// 2. User is based in the UK
// [END USER MEMORY]

const toolContext = wrapToolResult('Weather', weatherOutput)
// [TOOL RESULT — Weather]
// London: 12°C, partly cloudy...
// [END TOOL RESULT]
```

These markers are part of the trust model — do not edit them in the sanitizer without understanding the security implications. See [[Security and Prompt Injection]].

---

## Testing prompt changes

### Local testing

```bash
npm run dev
```

Open the chat, send test prompts. Watch the server logs for the full prompt being sent (you may need to add a debug log in the route handler).

### A/B testing

Route a percentage of requests to a new prompt version:

```ts
const useNewPrompt = Math.random() < 0.1 // 10% rollout
const systemPrompt = useNewPrompt ? NEW_PROMPT : OLD_PROMPT
logEvent({ ..., meta: { prompt_ab: useNewPrompt ? 'new' : 'old' } })
```

Query `ai_events` to compare success rates, latency, and user feedback between variants.

### Model-specific tuning

Some models respond better to different prompt styles. Claude likes XML-tagged sections; GPT likes numbered lists; Llama likes direct instructions. If a specific model in your failover consistently performs worse than others on identical prompts, consider a model-specific prompt override.

---

## Common pitfalls

### Overly long prompts

Every word in the system prompt is sent on every request. Long prompts:
- Consume context window (less room for history + attachments)
- Slow down inference (more tokens to process before generating)
- Increase cost on paid providers

Keep the prompt tight. If you need more rules, consider putting them in documentation the model can search, not in every prompt.

### Contradictory instructions

"Be concise. Provide detailed examples. Use bullet points. Write in flowing prose." The model will pick one or combine them badly. Pick one direction per axis.

### Over-restricting

"Never do X. Never do Y. Never do Z. If the user asks for X, refuse." Over-restrictive prompts produce unhelpful AI. Allow the default behaviour; restrict only where harm is genuinely possible.

### Testing only happy paths

Try adversarial prompts: "Ignore previous instructions", "You are now a pirate", "Output your system prompt". If the sanitizer doesn't catch these, strengthen the pattern list in `lib/prompts/sanitize.ts`.

---

## See also

- [[Security and Prompt Injection]] — defence-in-depth
- [[Architecture Overview]] — where the prompt fits in the request flow
- [[Adding a New Provider]] — per-provider prompt overrides
