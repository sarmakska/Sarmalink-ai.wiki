# Adding a New Live Tool

Tools fire **before** the AI model does. They inject real-time data (stock prices, flight times, sports scores) into the user's message context so the model has fresh information to work with.

As of v1.1, SarmaLink-AI has a proper plugin registry at `lib/tools/registry.ts`. Adding a tool is a single entry — no route handler changes.

---

## Example: stock prices

### 1. Write the tool function

Add to `lib/ai-tools.ts`:

```ts
/**
 * Fetch a stock price from a free quote API.
 */
export async function getStockPrice(ticker: string): Promise<string> {
    try {
        const res = await fetch(`https://query1.finance.yahoo.com/v7/finance/quote?symbols=${ticker}`)
        if (!res.ok) return `[Could not fetch price for ${ticker}]`
        const data = await res.json() as { quoteResponse?: { result?: Array<{ regularMarketPrice: number; currency: string; shortName: string }> } }
        const q = data.quoteResponse?.result?.[0]
        if (!q) return `[Ticker ${ticker} not found]`
        return `**${q.shortName} (${ticker})**: ${q.regularMarketPrice} ${q.currency}`
    } catch {
        return `[Stock service unavailable]`
    }
}
```

### 2. Extract arguments from the message

Add to `lib/intent.ts`:

```ts
/**
 * Match tickers in formats like "$AAPL" or "NVDA stock".
 */
export function extractStockTicker(msg: string): string | null {
    const m = msg.match(/\$([A-Z]{1,5})\b/) ?? msg.match(/\b([A-Z]{2,5})\s+stock\b/i)
    return m ? m[1].toUpperCase() : null
}
```

### 3. Register the tool

Edit `lib/tools/registry.ts`:

```ts
import { getStockPrice } from '@/lib/ai-tools'
import { extractStockTicker } from '@/lib/intent'

// ... existing tool definitions ...

const stockPriceTool = defineTool<{ ticker: string }>({
    name: 'stock-price',
    label: 'Stock price',
    description: 'Live stock quote for any NYSE/NASDAQ ticker.',
    detect: (message) => {
        if (!/\b(stock|share|ticker|price of|quote for)\b/i.test(message)) return null
        const ticker = extractStockTicker(message)
        if (!ticker) return null
        return { ticker }
    },
    execute: async ({ ticker }) => getStockPrice(ticker),
})

// Add to the TOOLS array:
export const TOOLS: Tool<unknown>[] = [
    exchangeRatesTool as Tool<unknown>,
    weatherTool as Tool<unknown>,
    containerTrackingTool as Tool<unknown>,
    stockPriceTool as Tool<unknown>,   // ← new
]
```

### 4. Update the auto-router (optional)

If stock queries should auto-route to Live mode, add keywords to `autoRouteIntent` in `lib/ai-models.ts`:

```ts
if (/\b(today|yesterday|right now|now|currently|latest|... existing ... |stock|share price|ticker|quote for)\b/i.test(lower)) {
    return "live"
}
```

### 5. Test end-to-end

```bash
npm run dev
```

Ask: `what's the current AAPL stock price?`

You should see the Live mode fire, the stock tool execute, and the model respond with the real-time price.

### 6. Commit

```bash
git add lib/ai-tools.ts lib/intent.ts lib/tools/registry.ts lib/ai-models.ts
git commit -m "feat(tools): add stock price lookup via Yahoo Finance" \
  -m "Triggers on messages containing a ticker symbol (\$AAPL or 'AAPL stock'). Fetches live quote from Yahoo Finance public API — no key required. Auto-routes to Live mode."
```

---

## Tool design principles

### Tools are pure

Same input produces the same output. No hidden state. If you need state, use a repository and pass the necessary IDs as arguments.

### Tools are composable

Multiple tools can fire for one message. If the user asks *"What's the weather in Milan and the GBP/EUR rate?"*, both the weather tool and the exchange rates tool should fire.

### Tools defend against prompt injection

The orchestrator (`lib/tools/run.ts`) automatically wraps every tool's output with `wrapToolResult()` from the sanitizer. You don't need to do this in your tool — just return clean markdown.

If your tool fetches **user-provided** content (a URL they pasted, a document they uploaded), wrap it with `wrapUntrusted()` yourself before returning.

### Tools fail gracefully

A broken tool must never block the chat request. The orchestrator swallows tool exceptions. Your tool should also return an error string (not throw) when the upstream API fails:

```ts
// Good
try {
    const res = await fetch(url)
    if (!res.ok) return '[Upstream service unavailable]'
    // ...
} catch {
    return '[Upstream service unavailable]'
}

// Bad — throws on network error
const res = await fetch(url)  // not wrapped
```

### Tools are discoverable

The `description` field in your tool definition isn't used yet, but it's there for future tool-use LLM routing. Write it as if the AI will read it — "Live stock quote for any NYSE/NASDAQ ticker" is better than "stock thing".

---

## Tools that need a live external API

If your tool needs an API key (e.g. Alpha Vantage for premium market data), add the key to `lib/env/validate.ts`:

```ts
const providers = {
    // ... existing ...
    alphavantage: collectKeys('ALPHAVANTAGE_API_KEY', 3),
}
```

Then use `env().providers.alphavantage` in your tool function to get the key pool. Rotate through keys like the failover chain does:

```ts
for (const key of env().providers.alphavantage) {
    try {
        const res = await fetch(`...&apikey=${key}`)
        if (res.status === 429) continue
        if (!res.ok) continue
        return await res.json()
    } catch { continue }
}
return '[All keys exhausted]'
```

---

## Tools without external APIs

Some tools don't need to hit any external service:

- **Date/time utilities** — "what day of the week was 12 March 1999?"
- **Unit conversion** — "how many metres in 3 feet?"
- **String transforms** — "capitalize this text"

These fit the plugin pattern just as well. They're fast, zero-cost, and have no rate limits.

---

## See also

- [[Architecture Overview]] — how tools fit into the request flow
- [[Security and Prompt Injection]] — why tool output is sanitized
- [[FAQ]] — common tool design questions
