# Providers — how to sign up

Every provider SarmaLink-AI supports offers a free tier. No credit card required for any of them. This page walks through signing up for each, getting your API keys, and configuring them in `.env.local`.

> Pro tip for more keys: Gmail treats `yourname+anything@gmail.com` as the same inbox. Use `yourname+failover1@gmail.com`, `+failover2`, `+failover3` to create multiple accounts on the same provider for extra free-tier capacity. Just respect each provider's terms of service.

---

## Supabase (required)

Your database and auth layer. Without this, the app won't boot.

1. Go to [supabase.com](https://supabase.com) → **Start your project**
2. Sign in with GitHub
3. Create a new project (pick any name, any region)
4. Wait ~2 minutes for provisioning
5. Go to **Settings → API** in your project:
   - Copy `Project URL` → `NEXT_PUBLIC_SUPABASE_URL`
   - Copy `anon public` key → `NEXT_PUBLIC_SUPABASE_ANON_KEY`
   - Copy `service_role` key → `SUPABASE_SERVICE_ROLE_KEY` (keep this secret)
6. Go to **SQL Editor → New query** and paste the contents of `supabase/migrations/001_sarmalink_ai.sql` from the repo, then **Run**

Free tier gives you: 500MB database, 1GB file storage, 50K monthly active users.

---

## Groq (primary chat provider)

Custom LPU inference chips. Fastest first-token latency commercially available (41ms).

1. Go to [console.groq.com](https://console.groq.com)
2. Sign in with Google
3. Click **API Keys** in the left sidebar
4. Click **Create API Key** → give it a name → **Submit**
5. Copy the key (starts with `gsk_...`) → `GROQ_API_KEY` in `.env.local`

Free tier: roughly 14,400 requests/day per key across all Groq models.

**For more capacity**, create 2-3 accounts with different Gmail `+alias` addresses and add the additional keys as `GROQ_API_KEY_2`, `GROQ_API_KEY_3`, etc.

Models available on the free tier: `openai/gpt-oss-120b`, `openai/gpt-oss-20b`, `llama-3.3-70b-versatile`, `llama-3.1-8b-instant`, `qwen/qwen3-32b`, `meta-llama/llama-4-scout-17b-16e-instruct` (vision).

---

## SambaNova (frontier reasoning)

Hosts DeepSeek V3.2 — a 685-billion-parameter model that outscores GPT-4o on maths and code benchmarks.

1. Go to [cloud.sambanova.ai](https://cloud.sambanova.ai)
2. Sign in with Google or GitHub
3. Click **API** or **Get API Key**
4. Copy the key → `SAMBANOVA_API_KEY`

Free tier: generous daily token budget. Exact limits are set per account.

Models: `DeepSeek-V3.2`, `DeepSeek-V3.1`, `DeepSeek-V3.1-cb`, `Llama-4-Maverick-17B-128E-Instruct`, `Meta-Llama-3.3-70B-Instruct`, `gemma-3-12b-it`.

---

## Cerebras (ultra-fast inference)

Wafer-Scale Engine 3 — the largest chip ever built. 2,000 tokens per second on Llama 3.1 8B.

1. Go to [cloud.cerebras.ai](https://cloud.cerebras.ai)
2. Sign in with Google
3. Go to the API keys section
4. Create a key → copy it (starts with `csk-...`) → `CEREBRAS_API_KEY`

Free tier: 1 million tokens per day per key.

Models: `qwen-3-235b-a22b-instruct-2507`, `llama3.1-8b`.

---

## Google Gemini (live search)

The only provider with built-in Google Search grounding — critical for Live mode.

1. Go to [aistudio.google.com/app/apikey](https://aistudio.google.com/app/apikey)
2. Sign in with a Google account
3. Click **Get API key** → **Create API key in new project**
4. Copy the key (starts with `AIzaSy...`) → `GOOGLE_GEMINI_API_KEY`

Free tier: 250 requests per day per project, per model.

**To get more**, create additional Google Cloud projects. Each project gets its own independent free-tier allowance. Go to [console.cloud.google.com](https://console.cloud.google.com), create a new project, enable the Generative Language API, then create an API key restricted to that project. Add as `GOOGLE_GEMINI_API_KEY_2`, `_3`, etc.

Models: `gemini-3.5-pro` (Live primary as of v1.3.0), `gemini-2.5-flash`, `gemini-2.5-flash-lite`, `gemini-3-flash-preview`.

---

## GitHub Models — GPT-5.5, `o3-mini`, `gpt-4o`, `gpt-4o-mini` (v1.1.0+, GPT-5.5 v1.3.0+)

OpenAI's flagships — for free — backed by your GitHub Personal Access Token.

1. Go to [github.com/settings/tokens](https://github.com/settings/tokens)
2. Click **Generate new token → Generate new token (classic)**
3. Name it "SarmaLink-AI — GitHub Models", expiration as you prefer, **no scopes needed** for public models
4. Click **Generate token**
5. Copy the token (starts with `ghp_...`) → `GITHUB_MODELS_TOKEN`

Free tier: generous daily quota tied to your GitHub account, rate-limited per model. Add `GITHUB_MODELS_TOKEN_2`, `_3`, `_4` if you want even more headroom by rotating through multiple accounts.

**Wired into:** the head of Smart, Reasoner and Coder (`gpt-5.5`), Reasoner (`o3-mini`), Smart fallback (`gpt-4o`), Fast fallback (`gpt-4o-mini`).

---

## Anthropic — Opus 4.7 (PAID, v1.3.0+)

The one paid provider, and the highest-quality engine in the gateway.

1. Go to [console.anthropic.com](https://console.anthropic.com)
2. Add a payment method and create an API key
3. Copy the key (starts with `sk-ant-...`) into `ANTHROPIC_API_KEY`

This is not a free tier. When the key is set, Opus 4.7 becomes the first step of Smart, Reasoner and Coder, and the per-model cost dashboard in `/api/admin/health` tracks the spend (with cached prompt tokens billed at the cached rate). Remove the key and those chains run entirely on the free tiers. Add `ANTHROPIC_API_KEY_2` and so on to rotate across keys.

**Wired into:** the head of Smart, Reasoner and Coder (`claude-opus-4-7`).

---

## Cohere — Command R+ (v1.1.0+)

Top of LMSYS Chatbot Arena. Excellent tool-use adherence.

1. Go to [cohere.com](https://cohere.com) → **Sign up** (free)
2. After signing in, go to [dashboard.cohere.com/api-keys](https://dashboard.cohere.com/api-keys)
3. Click **+ New Trial key** → name it "SarmaLink-AI" → copy it → `COHERE_API_KEY`

Free tier: ~1,000 calls per month on the trial tier — rate-limited per minute, but plenty for personal/demo use.

**Wired into:** Smart step 2 and Live step 2 (`command-r-plus-08-2024`).

---

## Mistral La Plateforme — Codestral + Pixtral (v1.1.0+)

Specialists: Codestral for code (80+ languages, FIM, repo-level refactors). Pixtral-12B for vision/OCR.

1. Go to [console.mistral.ai](https://console.mistral.ai)
2. Sign up with Google or email
3. Go to **API Keys** → **Create new key** → name it "SarmaLink-AI" → copy → `MISTRAL_API_KEY`
4. Add billing info if prompted — the free la-plateforme tier won't charge you, but Mistral requires a billing profile

Free tier: la-plateforme free tier covers Codestral and Pixtral usage at reasonable daily limits.

**Wired into:** Coder step 2 (`codestral-latest`), Vision fallback (`pixtral-12b-2409`).

---

## Ollama — local fallback (v1.1.0+)

Runs locally on your machine. The failover's last-resort safety net: answers even when every cloud provider is rate-limited AND the internet drops.

1. Download Ollama: [ollama.com/download](https://ollama.com/download) (macOS, Linux, Windows)
2. Run `ollama serve` (it usually starts automatically after install)
3. Pull the models SarmaLink falls back to:
   ```bash
   ollama pull llama3.1:8b
   ollama pull qwen2.5-coder:7b
   ```
4. Set `OLLAMA_URL=http://localhost:11434` in `.env.local`

Free: it's your machine. 🙂

**Wired into:** final step of every mode (except Vision — local vision models are rare and tend to be heavy).

Leave `OLLAMA_URL` unset to disable entirely — no impact on cloud-only deployments.

---

## OpenRouter (free fallback pool)

Aggregates 17+ free models from multiple providers into a single API. The failover chain's safety net.

1. Go to [openrouter.ai](https://openrouter.ai)
2. Sign in with Google or GitHub
3. Go to **Keys** → **Create Key**
4. Copy it (starts with `sk-or-v1-...`) → `OPENROUTER_API_KEY`

Free tier: usage of any `:free` suffix model — `openai/gpt-oss-120b:free`, `nvidia/nemotron-3-super-120b-a12b:free`, `z-ai/glm-4.5-air:free`, `google/gemma-4-31b-it:free`, etc. Each has its own rate limit.

---

## Tavily (web search)

Structured web search results with relevance scoring. Used by Live mode when Gemini grounded search is rate-limited.

1. Go to [app.tavily.com](https://app.tavily.com)
2. Sign in with Google
3. Click **API Keys** → copy the default key (starts with `tvly-...`) → `TAVILY_API_KEY_1`

Free tier: 1,000 searches per month.

Create 2-3 accounts for more headroom: `TAVILY_API_KEY_2`, `TAVILY_API_KEY_3`.

---

## Cloudflare (image generation + storage)

Powers FLUX.2 klein image generation and R2 object storage for file persistence.

### Cloudflare Workers AI (image generation)

1. Go to [dash.cloudflare.com](https://dash.cloudflare.com) → sign up if new
2. In the sidebar, go to **Workers & Pages → AI**
3. Click **Use REST API** to get your credentials
4. Note your **Account ID** (shown in the right sidebar) → `CLOUDFLARE_ACCOUNT_ID`
5. Create an API token at **My Profile → API Tokens → Create Token → Edit Cloudflare Workers** template
6. Edit the template permissions to include **Workers AI → Read** and **Workers AI → Edit**
7. Copy the token → `CLOUDFLARE_API_TOKEN`

Free tier: 10,000 neurons per day (≈100 FLUX.2 image generations).

### Cloudflare R2 (file storage)

1. In the Cloudflare dashboard, go to **R2 Object Storage → Overview**
2. Click **Create bucket** → name it `sarmalink-ai-attachments` (or whatever) → **Create**
3. Go to **Manage R2 API Tokens → Create API Token**
4. Give it **Object Read & Write** permission on your bucket
5. Copy the values:
   - Account ID → `R2_ACCOUNT_ID`
   - Bucket name → `R2_BUCKET_NAME`
   - Access Key ID → `R2_ACCESS_KEY_ID`
   - Secret Access Key → `R2_SECRET_ACCESS_KEY`
   - S3 endpoint URL (ends in `.r2.cloudflarestorage.com`) → `R2_ENDPOINT`

Free tier: 10GB storage, 10 million Class A operations/month (writes), 10 million Class B operations/month (reads), unlimited egress.

---

## Example `.env.local`

Here's what a complete `.env.local` looks like with every provider configured (placeholders only):

```
# Supabase
NEXT_PUBLIC_SUPABASE_URL="https://your-project.supabase.co"
NEXT_PUBLIC_SUPABASE_ANON_KEY="eyJhbGci..."
SUPABASE_SERVICE_ROLE_KEY="eyJhbGci..."

# App metadata
NEXT_PUBLIC_APP_NAME="SarmaLink-AI"
NEXT_PUBLIC_APP_URL="http://localhost:3000"

# Groq (primary chat)
GROQ_API_KEY="gsk_..."
GROQ_API_KEY_2="gsk_..."
GROQ_API_KEY_3="gsk_..."

# SambaNova (DeepSeek V3.2)
SAMBANOVA_API_KEY="your-key"

# Cerebras (2000 tok/sec)
CEREBRAS_API_KEY="csk-..."

# Gemini (Live mode)
GOOGLE_GEMINI_API_KEY="AIzaSy..."
GOOGLE_GEMINI_API_KEY_2="AIzaSy..."
GOOGLE_GEMINI_API_KEY_3="AIzaSy..."

# OpenRouter (free fallback)
OPENROUTER_API_KEY="sk-or-v1-..."

# Tavily (web search)
TAVILY_API_KEY_1="tvly-..."

# Cloudflare Workers AI (images)
CLOUDFLARE_ACCOUNT_ID="your-account-id"
CLOUDFLARE_API_TOKEN="your-token"

# Cloudflare R2 (file storage)
R2_ACCOUNT_ID="your-account-id"
R2_ENDPOINT="https://your-account-id.r2.cloudflarestorage.com"
R2_BUCKET_NAME="sarmalink-ai-attachments"
R2_ACCESS_KEY_ID="your-access-key"
R2_SECRET_ACCESS_KEY="your-secret-key"
```

**Minimum to boot:** Supabase + at least one chat provider (Groq is recommended).

**Minimum to use every feature:** All of the above.

---

## See also

- [[Quick Start]] — putting it all together
- [[Environment Variables]] — full reference for every variable
- [[Adding a New Provider]] — add your own beyond the defaults
