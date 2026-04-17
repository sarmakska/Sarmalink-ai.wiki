# Complete Setup Guide — Zero to Production

A step-by-step walkthrough for anyone setting up SarmaLink-AI from scratch. Assumes no prior experience with Next.js, Supabase, or any of the AI providers.

**Total time**: 45–60 minutes
**Total cost**: £0 (everything is free tier)
**What you need**: a computer, an email address, a browser. That's it.

---

## Before you start

You'll need three things installed:

1. **[Node.js 20 or later](https://nodejs.org/)** — download and install the LTS version
2. **[Git](https://git-scm.com/downloads)** — download and install
3. **A text editor** — [VS Code](https://code.visualstudio.com/) is recommended but any will do

Check everything is installed by opening a terminal (Command Prompt / PowerShell / Terminal) and running:

```bash
node --version   # should print v20.x.x or higher
git --version    # should print git version 2.x.x
```

If either command says "not found", install the missing tool and restart your terminal.

---

## Step 1 — Clone the repository

In your terminal, navigate to where you want the project to live (e.g. your Documents folder), then:

```bash
git clone https://github.com/sarmakska/sarmalink-ai.git
cd sarmalink-ai
```

This downloads the full project. You'll now have a `sarmalink-ai` folder with all the code.

### Install dependencies

```bash
npm install
```

This downloads all the Node.js packages the project needs. Takes 1–2 minutes. You'll see a progress bar.

If you get permission errors on Windows, run your terminal as Administrator.

---

## Step 2 — Create a Supabase project

Supabase is your database and authentication backend. Free forever for small projects.

1. Go to **[supabase.com](https://supabase.com)** and click **Start your project**
2. Sign in with GitHub (easiest) or email
3. Click **New project**:
   - **Name**: pick anything, e.g. `sarmalink-ai`
   - **Database password**: click the generate button — **save this somewhere safe, you might need it**
   - **Region**: pick the one closest to you
   - **Pricing plan**: Free
4. Click **Create new project**
5. Wait 2 minutes for Supabase to provision your database

### Copy your Supabase keys

While it's provisioning:

1. Open a new browser tab to **[supabase.com/dashboard/projects](https://supabase.com/dashboard/projects)**
2. Click your new project
3. Go to **Project Settings → API** (cog icon in the sidebar)
4. Copy three values into a temporary text file:
   - **Project URL** (ends in `.supabase.co`)
   - **`anon` `public`** key (starts with `eyJhbGci...`)
   - **`service_role`** key (starts with `eyJhbGci...`)

These will go into your `.env.local` file in Step 4.

### Run the database migration

1. In your Supabase project, go to **SQL Editor** in the left sidebar
2. Click **New query**
3. Open the file `supabase/migrations/001_sarmalink_ai.sql` in your code editor
4. Copy its entire contents and paste into the Supabase SQL editor
5. Click **Run** (bottom right)
6. You should see a success message. This creates the `ai_chat_sessions`, `ai_chat_usage`, `ai_events`, and `ai_user_memories` tables.

### Configure auth

Still in Supabase:

1. Go to **Authentication → URL Configuration**
2. **Site URL**: `http://localhost:3000` (we'll change this after deploying)
3. **Redirect URLs**: add `http://localhost:3000/**`
4. Click **Save changes**

---

## Step 3 — Sign up for AI providers

You need at least one chat provider, but more = better. The more keys you have, the higher your daily capacity.

### Groq (required — primary chat provider)

1. Go to **[console.groq.com](https://console.groq.com)**
2. Sign in with Google
3. Click **API Keys** in the left sidebar
4. Click **Create API Key** → give it a name → **Submit**
5. Copy the key (starts with `gsk_...`) to your temporary text file

This one key alone is enough to run SarmaLink-AI. Every other provider is optional bonus capacity.

### SambaNova (highly recommended — frontier model)

SambaNova hosts DeepSeek V3.2, a 685-billion-parameter model that beats GPT-4o on maths and code.

1. Go to **[cloud.sambanova.ai](https://cloud.sambanova.ai)**
2. Sign in with Google or GitHub
3. Find the **API** section → **Get API Key**
4. Copy the key to your text file

### Cerebras (recommended — ultra-fast)

2,000 tokens per second on their wafer-scale chip.

1. Go to **[cloud.cerebras.ai](https://cloud.cerebras.ai)**
2. Sign in with Google
3. Navigate to API keys → create new
4. Copy the key (starts with `csk-...`)

### Google Gemini (required if you want Live mode)

Live mode uses Gemini with Google Search grounding. Without this, the "search the web" capability doesn't work.

1. Go to **[aistudio.google.com/app/apikey](https://aistudio.google.com/app/apikey)**
2. Sign in with any Google account
3. Click **Get API key** → **Create API key in new project**
4. Copy the key (starts with `AIzaSy...`)

### OpenRouter (recommended — free-model fallback pool)

Aggregates 17+ free models from various providers.

1. Go to **[openrouter.ai](https://openrouter.ai)**
2. Sign in with Google or GitHub
3. Go to **Keys** → **Create Key**
4. Copy the key (starts with `sk-or-v1-...`)

### Tavily (optional — web search)

Used by Live mode as a fallback when Gemini is busy.

1. Go to **[app.tavily.com](https://app.tavily.com)**
2. Sign in with Google
3. Copy the default API key (starts with `tvly-...`)

### Cloudflare (optional — image generation + file storage)

Needed only if you want image generation or persistent file uploads.

1. Go to **[dash.cloudflare.com](https://dash.cloudflare.com)** and sign up
2. In the sidebar: **Workers & Pages → AI**
3. Note your **Account ID** (in the right sidebar)
4. Go to **My Profile → API Tokens → Create Token**
5. Use the **Edit Cloudflare Workers** template, or create custom with **Workers AI: Read, Edit**
6. Save the generated token

For file storage (R2):
1. Go to **R2 Object Storage → Create bucket**, name it `sarmalink-ai-attachments`
2. Go to **Manage R2 API tokens → Create token**
3. Give it Object Read & Write permission on your bucket
4. Save: Account ID, Access Key ID, Secret Access Key, S3 endpoint URL

---

## Step 4 — Create `.env.local`

This file tells SarmaLink-AI which services to connect to. It stays on your computer (and later in Vercel) but is never committed to Git.

In your `sarmalink-ai` folder:

```bash
cp .env.example .env.local
```

Now open `.env.local` in your text editor and fill in every value you collected in Steps 2 and 3.

### Minimum viable `.env.local` (just Supabase + Groq)

```
NEXT_PUBLIC_SUPABASE_URL="https://yourproject.supabase.co"
NEXT_PUBLIC_SUPABASE_ANON_KEY="eyJhbGciOiJIUzI1..."
SUPABASE_SERVICE_ROLE_KEY="eyJhbGciOiJIUzI1..."
GROQ_API_KEY="gsk_yourkeyhere"
NEXT_PUBLIC_APP_NAME="SarmaLink-AI"
NEXT_PUBLIC_APP_URL="http://localhost:3000"
```

### Full `.env.local` (all providers)

See `.env.example` in the repo — it has every variable documented with comments.

### Common mistakes

- **Variables wrapped in extra quotes** — the values should NOT have surrounding `"` when loaded (unless the value actually contains quotes)
- **Missing `NEXT_PUBLIC_` prefix** — these three variables MUST have this prefix, otherwise they won't be exposed to the client
- **Whitespace around values** — `GROQ_API_KEY = "gsk_..."` with spaces around `=` breaks `.env` parsing; use `GROQ_API_KEY="gsk_..."`

---

## Step 5 — Run it locally

In your terminal, still inside the `sarmalink-ai` folder:

```bash
npm run dev
```

You should see output like:

```
▲ Next.js 14.2.29
- Local:        http://localhost:3000
✓ Ready in 1.2s
```

Open **[http://localhost:3000](http://localhost:3000)** in your browser. You should see the SarmaLink-AI landing page.

### Testing the chat

The repo ships with the backend API but no frontend chat UI. To test the API:

Create a test user in Supabase first:
1. Go to your Supabase project → **Authentication → Users → Add user**
2. Enter an email and password
3. In your app at localhost:3000, sign in with that user (if you've built a login page) or use the Supabase JS SDK to get a session token

Then test the API:

```bash
curl -N -X POST http://localhost:3000/api/ai-chat \
  -H "Content-Type: application/json" \
  -H "Cookie: <your-auth-cookie>" \
  -d '{"message":"Hello!","model":"smart"}'
```

You should see a stream of SSE tokens. The first response proves everything is connected.

### Troubleshooting local setup

- **Blank page** — check the terminal for errors. Usually a syntax error in `.env.local`
- **"Supabase client not configured"** — your three Supabase env variables are missing or wrong
- **"All providers failed"** — your provider API keys are wrong or the provider is temporarily down. Check `ai_events` in your Supabase database for the HTTP status code
- **Port 3000 already in use** — run `npm run dev -- -p 3001` to use a different port

See [[Troubleshooting]] for more.

---

## Step 6 — Deploy to Vercel

Once it works locally, push to production.

### Push your code to GitHub

If you cloned from the main repo, you need your own fork/repo to deploy:

1. Go to GitHub and **create a new repository** (private or public, your choice)
2. In your local `sarmalink-ai` folder:

```bash
git remote set-url origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git push -u origin main
```

### Import into Vercel

1. Go to **[vercel.com/new](https://vercel.com/new)**
2. Sign in with GitHub
3. Find your sarmalink-ai repo → click **Import**
4. Vercel auto-detects Next.js — don't click Deploy yet

### Add environment variables

Before deploying, expand **Environment Variables** and paste every variable from your `.env.local`:

- One at a time, paste the **name** and **value**
- Apply to **Production, Preview, and Development**
- For sensitive values (API keys, service role key), check the **Sensitive** box

Shortcut: in Vercel, you can paste a whole `.env`-style block at once using the "bulk add" button.

### Click Deploy

Vercel builds your app. Takes 2–3 minutes. You'll get a URL like `your-project.vercel.app`.

Visit it — you should see the landing page just like localhost.

### Update Supabase auth URLs

Now that you have a production URL, tell Supabase about it:

1. In your Supabase project → **Authentication → URL Configuration**
2. **Site URL**: `https://your-project.vercel.app` (or your custom domain)
3. **Redirect URLs**: add `https://your-project.vercel.app/**`
4. Save

### (Optional) Add a custom domain

1. In Vercel: **your project → Settings → Domains → Add**
2. Enter your domain (e.g. `failover.yourdomain.com`)
3. Follow the DNS instructions (usually a CNAME to `cname.vercel-dns.com`)
4. Wait for DNS propagation (5 minutes to 24 hours)
5. SSL is auto-provisioned

Then update Supabase with the custom domain.

---

## Step 7 — Verify production

After deployment, do a smoke test:

### Test 1 — Landing page loads

Visit your production URL. The landing page should render. If you see a Vercel error page, check **Vercel dashboard → Deployments → latest → Logs**.

### Test 2 — API endpoint responds

```bash
curl https://your-project.vercel.app/api/admin/health
```

You should get `401 Unauthorized` (because you're not signed in). That's actually good — it proves the endpoint is running and enforcing auth.

### Test 3 — Database connection

In Supabase, go to **Database → Tables** and confirm all four tables exist:
- `ai_chat_sessions`
- `ai_chat_usage`
- `ai_events`
- `ai_user_memories`

If any are missing, re-run the migration SQL.

### Test 4 — Chat actually works

Sign in as a test user, send a message. Check:

1. You get a streaming response
2. `ai_events` has a new row with `event_type = 'message'`
3. `ai_chat_usage` has a row with `count` incremented

If any of these fail, see [[Troubleshooting]].

---

## Step 8 — Monitor the failover chain

Once in production, keep an eye on:

### The admin health endpoint

```bash
curl https://your-project.vercel.app/api/admin/health -H "Cookie: <your-auth-cookie>" | jq .
```

Shows per-provider success rates and dead-model detection. See [[Observability and Health]].

### Vercel function logs

**Vercel dashboard → Deployments → latest → Runtime Logs**

Look for errors. Common:
- `429` from providers means a rate limit hit — the failover chain should have handled it, but check the next step succeeded
- `500` errors are bugs — report them

### Supabase logs

**Supabase dashboard → Logs → API Logs** shows every database query. Useful for debugging slow requests.

---

## Step 9 — Scale up (when needed)

If you have multiple users and hit rate limits, add more keys per provider.

The Gmail `+alias` trick:

1. Create `youraddress+failover2@gmail.com` — Gmail treats it as your inbox
2. Sign up for Groq (or another provider) with this address
3. Get a new API key
4. Add it to `.env.local` and Vercel as `GROQ_API_KEY_2`

Repeat up to 5 accounts per provider. The failover chain automatically rotates through all keys.

### Providers that reward multiple keys most

- **Groq**: 9+ keys is where things get generous. Free tier is 14K req/day per key = 126K/day total
- **Gemini**: 1 key = 250 req/day per project. 12 keys across 8 projects = 3,000+ req/day
- **Cerebras**: 1 key = 1M tokens/day. 4 keys = 4M tokens/day
- **Tavily**: 1,000 searches/month per key, so 3 keys = 3,000/month

---

## Step 10 — (Optional) Build a chat UI

The repo ships with the API only. To give end users a real interface:

### Option A — Use an existing OpenAI-compatible client

These connect to any OpenAI-style API and work out of the box:

- **[LibreChat](https://librechat.ai/)** — full-featured, self-hosted
- **[BetterChatGPT](https://github.com/ztjhz/BetterChatGPT)** — single-page app
- **[Open WebUI](https://openwebui.com/)** — polished, extensible

Configure them to point at `https://your-failover.vercel.app/api/ai-chat` and you're done.

### Option B — Build your own

The repo has `app/page.tsx` as a landing page. Add a `app/chat/page.tsx` with a basic chat UI. The API sends SSE events — see [[API Endpoints]] for the contract.

Minimal chat UI: ~200 lines of React. The failover chain does all the heavy lifting on the backend.

### Option C — Fork and use someone else's fork

Community forks may ship with UIs included. Check recent GitHub forks of sarmalink-ai.

---

## You're done

If you followed all 10 steps, you now have:

- A working SarmaLink-AI deployment at your own domain
- Automatic failover across multiple AI providers
- Persistent memory, live tools, image generation (if Cloudflare configured)
- Per-user quotas and event logging
- A path to scale as you add more users

**Total cost**: £0 on free tiers. £20/month for Vercel Pro if you want longer function timeouts.

---

## What to do next

- **[[How Failover Works]]** — understand what you just deployed
- **[[Adding a New Provider]]** — extend with more AI providers
- **[[Adding a New Live Tool]]** — add real-world data sources (stocks, flights, etc.)
- **[[Customizing the System Prompt]]** — change the AI's personality
- **[[Observability and Health]]** — monitor failover behaviour
- **[[Roadmap]]** — see what's coming next
- **[[Contributing]]** — help improve the project

---

## Getting help

- **[GitHub Issues](https://github.com/sarmakska/sarmalink-ai/issues)** — bug reports, feature requests
- **[GitHub Discussions](https://github.com/sarmakska/sarmalink-ai/discussions)** — questions, show-and-tell
- **[SECURITY.md](https://github.com/sarmakska/sarmalink-ai/blob/main/SECURITY.md)** — report vulnerabilities privately

---

## See also

- [[Quick Start]] — the abbreviated version of this guide
- [[Providers — how to sign up|Providers-how-to-sign-up]] — deeper detail on each provider
- [[Environment Variables]] — full env var reference
- [[Deploying to Vercel]] — deployment-specific deep-dive
- [[Troubleshooting]] — when things go wrong
