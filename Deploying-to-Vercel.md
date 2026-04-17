# Deploying to Vercel

Vercel is the fastest path to production. Free tier is enough for personal use; Pro ($20/mo) gives you longer function timeouts for heavy failovers.

---

## 1. Fork or push the repo

If you're deploying a fork:
- Fork [github.com/sarmakska/sarmalink-ai](https://github.com/sarmakska/sarmalink-ai) to your own account
- Or clone and push to a new private repo

Vercel can deploy from any Git host that supports OAuth (GitHub, GitLab, Bitbucket).

---

## 2. Import into Vercel

1. Go to [vercel.com/new](https://vercel.com/new)
2. Sign in with GitHub
3. Click **Import** next to your sarmalink-ai repo
4. Vercel auto-detects Next.js — no configuration needed
5. **Don't click Deploy yet** — you need to add env vars first

---

## 3. Add environment variables

Before clicking Deploy, expand **Environment Variables** and add every key from your `.env.local`.

Important details:
- Paste the exact value (no surrounding quotes)
- Set the scope to **Production, Preview, Development** for all of them
- `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY` are safe to expose (they're public by design)
- `SUPABASE_SERVICE_ROLE_KEY` and all API keys must stay server-only — Vercel keeps them encrypted

For the full list of required variables, see [[Environment Variables]].

---

## 4. Deploy

Click **Deploy**. First build takes 2-3 minutes.

You'll get a URL like `your-project.vercel.app`. Visit it — you should see the SarmaLink-AI landing page.

---

## 5. Test the API

Open the Vercel function logs: **Vercel dashboard → Deployments → latest → Function logs**

In a separate tab, make a test request:

```bash
curl -N -X POST https://your-project.vercel.app/api/ai-chat \
  -H "Content-Type: application/json" \
  -d '{"message":"hello","model":"smart"}'
```

You should see the function execute and return a 401 (because you're not authenticated). That confirms the handler is running.

---

## 6. Connect a custom domain

1. **Vercel dashboard → your project → Settings → Domains**
2. Click **Add** → enter your domain (e.g. `failover.yourdomain.com`)
3. Follow the DNS instructions — usually a `CNAME` to `cname.vercel-dns.com`
4. Wait for DNS propagation (5 minutes to 48 hours depending on your registrar)

SSL is provisioned automatically.

---

## 7. Supabase auth redirect URLs

By default, Supabase only allows auth redirects to `localhost`. In production, you need to add your Vercel URL:

1. **Supabase dashboard → Authentication → URL Configuration**
2. Add to **Redirect URLs**:
   - `https://your-project.vercel.app/**`
   - `https://your-custom-domain.com/**` (if using one)
3. **Site URL** → set to your production domain

---

## 8. Set up protected env vars on Vercel

Some env vars benefit from extra protection:

- `SUPABASE_SERVICE_ROLE_KEY` → mark as **Sensitive** in Vercel settings
- All API keys → mark as **Sensitive**

Sensitive vars are encrypted at rest and never visible in logs.

---

## Deployment automation

Every push to `main` triggers a new deployment automatically. To disable this (e.g. if you want manual control):

1. **Vercel dashboard → Settings → Git**
2. Uncheck **Auto-deploy** for the production branch

Or configure it to only deploy when CI passes: **Settings → Git → Ignored Build Step** → add a script that exits non-zero if CI hasn't succeeded.

---

## Handling function timeouts

Default Vercel Hobby tier has a **10-second** function timeout. A full failover with retries can exceed this under heavy load.

Options:

### Upgrade to Pro
$20/month. Function timeout jumps to 60 seconds (300 seconds with streaming). Adequate for any failover depth.

### Shorten the failover chain
Trim the failover chain in `lib/ai-models.ts` to 3-5 steps. Less provider depth but fits in 10 seconds.

### Move to a different host
Railway, Render, Fly.io, or a VPS have longer or no timeouts. Next.js runs unchanged on any Node-compatible host.

---

## Monitoring

Vercel's built-in analytics is useful but shallow. For serious monitoring:

### Vercel logs
- **Runtime logs** show every function execution with stdout/stderr
- **Deployment logs** show build output
- **Edge network logs** show CDN-level request data

### Sentry or PostHog
Add an error reporter to catch exceptions in the route handler. Neither is configured by default — it's a ~10-line addition.

### The built-in `/api/admin/health` endpoint
Polls every minute from an external uptime service (UptimeRobot, Checkly, BetterStack). Alerts you when success rate drops.

---

## Scaling considerations

Free-tier providers impose limits. Expected capacity with default failover:

| Users | Status |
|---|---|
| 1-10 | Comfortable. Default limits are generous. |
| 10-50 | Fine with Pro tier + additional provider keys (Gmail `+alias`). |
| 50-200 | Tight. Consider upgrading Gemini to paid tier for Live mode. |
| 200+ | Add paid providers to the failover chain (OpenAI, Anthropic) as mid-failover fallbacks. |
| 1,000+ | Rearchitect — the free-tier assumption breaks down. |

---

## Zero-downtime updates

Vercel handles this automatically. A new deployment is built on a preview URL, then atomically swapped to production. Users mid-request on the old version finish against the old version; new requests go to the new version.

---

## Cost summary

| Item | Cost |
|---|---|
| Vercel Hobby (free tier) | £0 |
| Vercel Pro (optional, for longer timeouts) | £20/month |
| Supabase free tier | £0 |
| Groq free tier | £0 |
| SambaNova free tier | £0 |
| Cerebras free tier | £0 |
| Gemini free tier | £0 |
| OpenRouter `:free` models | £0 |
| Tavily free tier | £0 |
| Cloudflare Workers AI free tier | £0 |
| Cloudflare R2 free tier | £0 |
| Domain (optional) | £10/year |

**Minimum viable total: £0/month.** Most deployments run free indefinitely.

---

## See also

- [[Quick Start]] — local setup
- [[Environment Variables]] — complete reference
- [[Observability and Health]] — monitoring setup
