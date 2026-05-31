# Per-Model Cost Dashboards

Most of SarmaLink-AI runs on free tiers, but the moment a deployment adds a premium key (Opus 4.7, GPT-5.5, Gemini 3.5 Pro) it is spending real money, and an operator needs to see where. The cost layer holds a published price table, a pure per-turn cost function, and an aggregator that rolls the event log into a per-model USD breakdown.

Added in v1.3.0. Implementation: `lib/providers/cost.ts`. Tests: `__tests__/cost.test.ts`. Surfaced in `GET /api/admin/health` under the `cost` block.

---

## The price table

Prices are list prices as of May 2026, stored as data rather than code so an operator can correct them for negotiated rates without touching logic.

| Model | Input ($/M) | Output ($/M) | Cached input ($/M) |
|---|---|---|---|
| `claude-opus-4-7` | 15 | 75 | 1.5 |
| `gpt-5.5` | 5 | 15 | 0.5 |
| `gemini-3.5-pro` | 2.5 | 10 | 0.25 |
| `codestral-latest` | 0.3 | 0.9 | (input / 10) |

A model not in the table is treated as free (0.00), which is correct for the free-tier engines that make up most of the failover chains.

---

## How a turn is costed

Cached prompt tokens are billed at the cached rate and subtracted from the input total, so they are never double-counted:

```
cost = (promptTokens - cachedTokens) / 1e6 * inputRate
     + cachedTokens                  / 1e6 * cachedRate
     + completionTokens              / 1e6 * outputRate
```

Cached tokens are clamped to the prompt total so the fresh-input cost can never go negative.

---

## The dashboard block

`summariseCost` aggregates a window of `ai_events` into:

- `totalEstimatedUsd` across every priced engine
- a `paidTurns` / `freeTurns` split
- a `byModel` array, one row per mode and winning backend, sorted by spend descending

A free-tier-only deployment reports a total of zero. Human backend labels (for example "Anthropic Opus 4.7") are mapped back to price-table keys by substring, so the labels in the failover chains line up with the prices automatically.

---

## See also

- [[Prompt Caching]]
- [[Observability and Health]]
- [[The 6 Modes]]
