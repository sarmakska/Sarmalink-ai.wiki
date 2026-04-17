# Troubleshooting

Common issues and how to resolve them.

---

## "All providers failed"

The user sees: `All providers are rate-limited. Try again in a minute.`

### Diagnose

Query the event log:

```sql
SELECT event_type, backend, status, COUNT(*) AS n
FROM ai_events
WHERE created_at > now() - interval '1 hour'
  AND user_id = '<affected-user-id>'
GROUP BY event_type, backend, status
ORDER BY n DESC;
```

### Common causes

1. **No provider keys configured.** Check `.env.local` or Vercel env vars. `/api/admin/health` tells you which providers have keys.
2. **All keys are invalid (401).** Test individually with curl. Revoke and regenerate any 401 keys at the provider's dashboard.
3. **All keys are rate-limited (429).** Add more keys via the Gmail `+alias` trick. Or the user is sending at a genuinely unsustainable rate — consider edge rate limiting.
4. **Model IDs are wrong (404).** Providers deprecate models. Check the `backend` column — if a specific backend always 404s, remove it from the failover chain.
5. **Network issues in the deployment region.** Vercel's Edge Runtime can have transient issues reaching specific providers. Check the provider's status page.

### Fix

Most often: add more keys, or remove a deprecated model from the failover chain. Both are single-file edits.

---

## "Supabase client not configured"

On boot or on the first request.

### Diagnose

```bash
# Local
grep NEXT_PUBLIC_SUPABASE_URL .env.local
grep SUPABASE_SERVICE_ROLE_KEY .env.local
```

For Vercel, check the environment variables panel.

### Fix

- Make sure the variable names are exact — `NEXT_PUBLIC_SUPABASE_URL`, not `SUPABASE_URL` or `SUPABASE_PROJECT_URL`
- Restart `npm run dev` after changing `.env.local` — Next.js caches env
- Redeploy Vercel after changing env vars there
- The URL should start with `https://` and end with `.supabase.co`
- The anon key starts with `eyJhbGci...`
- The service role key also starts with `eyJhbGci...` — different value than anon

---

## Chat is slow

First-token latency is >3 seconds consistently.

### Diagnose

```sql
SELECT backend,
       percentile_cont(0.5) WITHIN GROUP (ORDER BY latency_ms) AS p50,
       percentile_cont(0.95) WITHIN GROUP (ORDER BY latency_ms) AS p95
FROM ai_events
WHERE event_type = 'message'
  AND latency_ms IS NOT NULL
  AND created_at > now() - interval '24 hours'
GROUP BY backend
ORDER BY p50;
```

### Common causes

1. **Failover depth exceeded for most requests.** If you're hitting step 5+ regularly, earlier steps are saturated. Remove them or add keys.
2. **Provider is having a slow day.** Groq is usually 45ms; if it's 800ms, something's off upstream.
3. **Too-cold cold-start.** Serverless functions on Vercel cold-start in ~1 second. First request after inactivity is always slow.
4. **Running the AI classifier before the failover chain.** (No longer present in current code, but if you added something similar, it adds a round-trip.)

### Fix

- Reorder failover — put the currently-fastest provider first
- Upgrade to Vercel Pro to reduce cold-start latency
- Add more Groq keys if Groq is your primary and saturated

---

## Images disappear after page refresh

User generates an image, refreshes the page, the image is gone.

### Diagnose

Look at the message content in `ai_chat_sessions`. It should contain URLs like:

```
![Generated image](https://your-account.r2.cloudflarestorage.com/...?X-Amz-...)
```

Not base64 data URLs.

### Common causes

1. **R2 is not configured.** The app falls back to stripping images with a placeholder.
2. **R2 upload failed silently.** Check server logs for errors during session save.
3. **Signed URL expired.** Default lifetime is 7 days — past that, the URL returns 403.

### Fix

- Configure R2 (see [[Providers — how to sign up|Providers-how-to-sign-up]])
- Extend the signed URL lifetime in `lib/ai-sessions.ts::persistImages` if 7 days is too short
- Implement a URL refresh endpoint — when a client sees a 403, request a fresh signed URL

---

## File uploads return 413

User tries to upload a file, gets `413 Payload Too Large`.

### Cause

The file exceeds 15 MB. This is a hard limit set in the attachment upload route.

### Fix

- Compress the file first (ZIP → unsupported; but PDFs can often be compressed via Adobe or browser tools)
- Split into multiple smaller files
- Or increase the limit in `app/api/attachments/upload/route.ts`:

```diff
- if (file.size > 15 * 1024 * 1024) {
+ if (file.size > 25 * 1024 * 1024) {
```

Be aware that Vercel Hobby has a 4.5 MB body limit for serverless functions. Large uploads need Vercel Pro or a different host.

---

## Memory isn't working

User mentions their name, starts a new chat, AI doesn't remember.

### Diagnose

```sql
SELECT * FROM ai_user_memories WHERE user_id = '<user-id>';
```

### Common causes

1. **Session wasn't saved.** Memory extraction only fires after a session save with 4+ messages.
2. **Extraction failed.** Groq key exhausted, network error, parse failure. Check server logs.
3. **Extraction returned zero new facts.** The model decided the conversation didn't contain user facts worth remembering. Force it by explicitly saying "remember that I..."
4. **Memory fetch failing.** The `getUserMemories` call wrapped in try/catch swallows errors. Check if the `ai_user_memories` table exists.

### Fix

- Verify the table exists (run the migration)
- Have a longer conversation (≥4 messages) before refreshing
- Explicitly state facts you want remembered: "Remember that my name is Alex and I work in accounts"
- Check server logs for memory extraction errors

---

## Images look generic / wrong

User asks for "a photo of a cat," gets something that isn't a cat.

### Cause

FLUX.2 klein is good but not perfect. It's not as photorealistic as DALL-E or Midjourney. Expected limitations:

- Human faces often look off
- Fine details (text in images, complex backgrounds) are inconsistent
- Style instructions help but don't always work

### Fix

- Be very specific in prompts: "A photograph of a British Shorthair cat sitting on a wooden floor, soft natural lighting, shot on a 50mm lens, shallow depth of field"
- Use the edit endpoint to refine: generate first, then edit with specific corrections
- Accept this trade-off — it's free and unlimited

---

## Container tracking says "no live status"

User asks about a real container, gets "no live tracking data available" message.

### Cause

1. The container number format isn't recognized. ISO 6346 is `4 letters + 7 digits`, e.g. `MSCU1234567`.
2. Tavily couldn't find recent indexed content mentioning the container.
3. The shipping line doesn't publish tracking data publicly.

### Fix

- Verify the container number is correct
- Try with more context: "Track my Maersk container MAEU1234567 shipping from Shanghai"
- Accept that some carriers don't publish tracking — the tool provides direct links to the carrier's tracking page as a fallback

---

## CI fails on GitHub Actions

Your PR is blocked because CI is red.

### Common failures

### TypeScript errors

```bash
npx tsc --noEmit
```

Run locally first. If it passes locally but fails in CI, check for type mismatches in files you haven't committed (like `.env.d.ts`).

### Lint errors

```bash
npx next lint
```

Fix the reported issues. The repo uses `next/core-web-vitals` with a few rules disabled.

### Test failures

```bash
npm test
```

The failing test output tells you what broke. Common: you changed auto-router logic, now some tests expect the old behaviour.

### Build failures

```bash
npm run build
```

Usually an import that doesn't resolve, or a runtime error on a static page. The error message is in the full CI log.

---

## GitHub push rejected — "workflow scope required"

```
! [remote rejected] main -> main (refusing to allow a Personal Access Token to create or update workflow)
```

### Cause

Your PAT doesn't have the `workflow` scope. GitHub requires it for any change to `.github/workflows/*`.

### Fix

1. Go to [github.com/settings/tokens/new](https://github.com/settings/tokens/new)
2. Create a classic token with scopes: `repo`, `workflow`, `user`
3. Update your git remote to use the new token:

```bash
git remote set-url origin https://<NEW_TOKEN>@github.com/sarmakska/sarmalink-ai.git
```

---

## Vercel deploy fails with "commit email not matched"

```
The deployment was blocked because the commit email ... could not be matched to a GitHub account.
```

### Cause

Your local git is set to one email; your GitHub account uses another.

### Fix

```bash
git config user.email "your-github-email@example.com"
git commit --amend --reset-author --no-edit
git push --force
```

Or configure globally:

```bash
git config --global user.email "your-github-email@example.com"
```

---

## "Column 'X' does not exist"

Supabase returns this when you query a column that wasn't created.

### Cause

You haven't run the migration, or you're querying a newer column on an older schema.

### Fix

- Run `supabase/migrations/001_sarmalink_ai.sql` in the Supabase SQL editor
- If you've modified the schema, add a new migration file and run it
- Verify via `\d+ tablename` in the SQL editor

---

## "RLS policy violation"

Supabase returns 401 on a query you expect to work.

### Cause

Row-Level Security policy is rejecting the query. Either:
1. The user isn't authenticated (`auth.uid()` is null)
2. The policy matches the row ID incorrectly

### Diagnose

```sql
SELECT * FROM pg_policies WHERE tablename = 'ai_chat_sessions';
```

### Fix

- Verify the user is authenticated (check cookies, run `SELECT auth.uid()` in a session)
- Check the policy — for `user_id`-owned tables, the policy should be `auth.uid() = user_id`
- Never weaken RLS to "fix" this — it's protecting user data

---

## I can't find my answer here

1. Search existing [GitHub issues](https://github.com/sarmakska/sarmalink-ai/issues)
2. Ask in [Discussions](https://github.com/sarmakska/sarmalink-ai/discussions)
3. Open a new issue with:
   - What you tried
   - What happened
   - What you expected
   - Your environment (Node version, OS, deploy target)
   - Relevant logs (sanitize any secrets first)

---

## See also

- [[FAQ]] — questions that aren't errors
- [[Observability and Health]] — digging into event logs
- [[Environment Variables]] — configuration reference
