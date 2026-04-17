# Quick Start

Total time: under 30 minutes. No credit card required for any provider.

---

## 1. Clone and install

```bash
git clone https://github.com/sarmakska/sarmalink-ai.git
cd sarmalink-ai
npm install
```

## 2. Get your API keys

All providers offer free tiers. Sign up for as many as you can — more keys means more capacity.

| Provider | What it powers | Sign up |
|---|---|---|
| **Supabase** | Database + auth | [supabase.com](https://supabase.com) |
| **Groq** | Fast chat (GPT-OSS 120B, Llama, Qwen) | [console.groq.com](https://console.groq.com) |
| **SambaNova** | Frontier reasoning (DeepSeek V3.2 685B) | [cloud.sambanova.ai](https://cloud.sambanova.ai) |
| **Cerebras** | Ultra-fast inference (2,000 tok/sec) | [cloud.cerebras.ai](https://cloud.cerebras.ai) |
| **Google Gemini** | Live web search grounding | [aistudio.google.com/app/apikey](https://aistudio.google.com/app/apikey) |
| **OpenRouter** | Free-model fallback pool | [openrouter.ai](https://openrouter.ai) |
| **Tavily** | Structured web search | [app.tavily.com](https://app.tavily.com) |
| **Cloudflare** | FLUX.2 image gen + R2 storage | [dash.cloudflare.com](https://dash.cloudflare.com) |

> Pro tip: sign up with `youremail+failover1@gmail.com`, `youremail+failover2@gmail.com` etc. to get multiple free-tier keys per provider. Gmail treats all `+alias` addresses as the same inbox.

## 3. Configure environment

```bash
cp .env.example .env.local
```

Open `.env.local` and paste your keys. The file is fully commented — every variable explains what it's for.

You only need **Supabase + one chat provider** to boot. The rest are optional capacity.

## 4. Set up the database

Create a new Supabase project, then open the SQL editor and run:

```sql
-- Contents of supabase/migrations/001_sarmalink_ai.sql
```

This creates:
- `ai_chat_sessions` — chat history (50 per user, oldest auto-deleted)
- `ai_chat_usage` — per-user daily quota tracking
- `ai_events` — observability log for failover behaviour
- `ai_user_memories` — persistent facts for ChatGPT-style memory
- `ai_usage_today` — view for the admin dashboard

## 5. Run locally

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). The landing page shows the architecture. The chat itself is an API (`/api/ai-chat`) — build your own UI or connect any OpenAI-compatible chat client.

## 6. Verify the failover chain is working

Make a test request:

```bash
curl -N -X POST http://localhost:3000/api/ai-chat \
  -H "Content-Type: application/json" \
  -H "Cookie: <your-supabase-auth-cookie>" \
  -d '{"message":"hello","model":"smart"}'
```

You should see a Server-Sent Events stream with `{"type":"token","text":"..."}` messages as the model responds.

Check the `ai_events` table in Supabase to see which provider and key served the request.

---

## Common issues

### "Supabase client not configured"
- `NEXT_PUBLIC_SUPABASE_URL` or `NEXT_PUBLIC_SUPABASE_ANON_KEY` is missing or set to a placeholder
- Double-check `.env.local` values against your Supabase project settings

### "All providers failed"
- You haven't configured any chat provider keys. Add at least one of `GROQ_API_KEY`, `SAMBANOVA_API_KEY`, `CEREBRAS_API_KEY`, `GOOGLE_GEMINI_API_KEY`, or `OPENROUTER_API_KEY`
- Or your keys are invalid. Check the `ai_events` table — failed requests show the status code

### Rate limited immediately
- Your single key is exhausted. Add more keys via the `+alias` Gmail trick
- Or switch to a different mode — Fast uses cheaper models with higher limits

### Image generation returns 400 or blank
- Cloudflare account ID and token don't match. They must be from the same account
- The bucket doesn't exist. Create it in the Cloudflare R2 dashboard

---

## Next steps

- [[Architecture Overview]] — understand what you just deployed
- [[Adding a New Provider]] — extend the failover chain
- [[Deploying to Vercel]] — push it to production
