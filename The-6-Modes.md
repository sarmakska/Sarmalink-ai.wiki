# The 6 Modes

SarmaLink-AI ships with six specialised chat modes. Each has its own failover tuned for a different kind of task. The auto-router picks the right mode from the user's message — or the user can select manually in the UI.

Definitions live in `lib/ai-models.ts::MODELS`.

---

## Smart ✨

**For everyday work.** Emails, summaries, analysis, brainstorming, translation.

- **Primary engine**: SambaNova DeepSeek V3.2 (685B parameters, MoE)
- **Failover depth**: 10 engines
- **Daily limit per user**: 1,000 messages
- **Auto-routed when**: the message doesn't match Code, Live, Reasoner, Fast, or Vision patterns (i.e. the default)

Smart is the workhorse. Most messages end up here.

---

## Reasoner 🧠

**For hard problems.** Complex code, multi-step maths, legal reasoning, strategy. Shows the chain of thought in a collapsible panel.

- **Primary engine**: SambaNova DeepSeek V3.2
- **Fallback**: DeepSeek V3.1, V3.1-cb
- **Failover depth**: 10 engines
- **Daily limit**: 500 messages
- **Auto-routed when**: the message contains "step by step", "prove", "reason through", "think carefully", or long maths expressions

---

## Live 🔴

**For real-time information.** Current news, weather, exchange rates, prices. Grounded in Google Search with cited sources.

- **Primary engine**: Gemini 2.5 Flash with Google Search grounding
- **Fallback**: Gemini 2.5 Flash Lite → Gemini 3 Flash Preview → Groq GPT-OSS 120B + Tavily
- **Failover depth**: 4 engines
- **Daily limit**: 1,000 messages
- **Auto-routed when**: the message contains "now", "today", "latest", "current", year references, weather, prices, currency, leaders, container tracking, etc.

Live is the only mode that makes a web request before generating. Expect ~1-2 seconds for first token instead of ~40-800ms for other modes.

---

## Fast ⚡

**For instant answers.** Quick lookups, one-liner rewrites, simple questions.

- **Primary engine**: Groq GPT-OSS 20B (41ms first-token latency)
- **Fallback**: Groq Llama 3.1 8B Instant → Cerebras Llama 3.1 8B (2000 tok/sec)
- **Failover depth**: 7 engines
- **Daily limit**: 5,000 messages (effectively unlimited)
- **Auto-routed when**: the message is very short (< 6 words) and looks like a simple lookup

Fast uses smaller, cheaper models. Don't use it for serious writing or reasoning.

---

## Coder 💻

**For programming tasks.** Generates code, explains patterns, spots bugs, writes tests, refactors.

- **Primary engine**: SambaNova DeepSeek V3.2
- **Fallback**: GPT-OSS 120B → Qwen 3 235B → Qwen3 Coder :free
- **Failover depth**: 8 engines
- **Daily limit**: 800 messages
- **Auto-routed when**: the message contains triple backticks, code keywords, file extensions (`.ts`, `.py`, `.sql`, etc.), or phrases like "fix this bug"

DeepSeek V3.2 topped SWE-bench — it genuinely is a frontier code model, and it's free on SambaNova.

---

## Vision 👁

**For images.** Reads photos, screenshots, receipts, diagrams, charts. Auto-activates when the user uploads an image.

- **Primary engine**: Groq Llama-4 Scout 17B (native vision)
- **Fallback**: Gemini 2.5 Flash (vision) → Gemma 4 31B → Gemma 4 26B → Nemotron Nano VL
- **Failover depth**: 6 engines
- **Daily limit**: 500 messages
- **Auto-routed when**: the message includes an image attachment

Plus: image generation and editing via FLUX.2 klein on Cloudflare Workers AI.

---

## Auto 🎯 (the "let the system decide" mode)

**Not a failover itself.** When the user selects Auto, the system runs the auto-router (`autoRouteIntent`) against their message and dispatches to one of the six real modes.

- **Daily limit**: 2,000 (routes to one of the others)
- **User sees**: the actual mode that served the response in the backend label

---

## Tuning daily limits

Limits in `lib/ai-models.ts::MODELS[mode].perUserDailyLimit`. Change them based on your team size:

- 10 active users → current defaults are appropriate
- 50+ users → consider reducing Smart to 200-300 to preserve provider capacity
- Enterprise (1000+ users) → the free-tier numbers become a constraint; either add more keys or upgrade to paid providers

---

## Adding a new mode

1. Define the mode in `lib/ai-models.ts::MODELS`:

```ts
researcher: {
    id: "researcher",
    name: "Researcher",
    emoji: "🔬",
    tagline: "Deep research with citations",
    description: "...",
    knowledge: "April 2025",
    cutoffDate: "April 2025",
    badge: "NEW",
    recommended: true,
    perUserDailyLimit: 200,
    totalDailyCapacity: 2000,
    failover: [
        // ... failover steps ...
    ],
},
```

2. Update `ModelId` union to include the new ID
3. Update `autoRouteIntent` in `lib/ai-models.ts` with patterns that route to the new mode
4. Add a unit test in `__tests__/auto-router.test.ts`
5. Update the UI selector in your chat frontend

---

## See also

- [[How Failover Works]] — how modes iterate providers under the hood
- [[Adding a New Provider]] — add an engine to existing failovers
- [[Rate Limits and Quotas]] — per-user daily caps
