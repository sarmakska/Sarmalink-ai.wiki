# Quota

The quota tracker records one row per chat completion call in `ai_chat_usage` and rolls it up by user and tier in the `ai_usage_today` view.

## Migration

`supabase/migrations/20260601_ai_quota.sql` creates:

- `public.ai_chat_usage` with `user_id`, `tier`, `model`, `prompt_tokens`, `completion_tokens`, `total_tokens`, `backend`, `status`, `created_at`.
- `public.ai_usage_today` view, grouped by `user_id` and `tier` for the current UTC day.
- Row-level security: a user can read their own rows.

Apply it in the Supabase SQL editor or via the Supabase CLI.

## Logging from the chat path

```ts
import { logUsage } from '@/lib/v2/quota'

await logUsage({
    userId,
    tier: 'smart',
    model: 'llama-3.3-70b-versatile',
    promptTokens: 412,
    completionTokens: 188,
    totalTokens: 600,
    backend: 'groq',
    status: 'success',
})
```

The logger never blocks completions: any error is swallowed.

## Reading the quota

`GET /api/v1/quota?user_id=<uuid>` returns:

```json
{
    "ok": true,
    "user":    [{ "tier": "smart", "calls": 12, "promptTokens": 4900, "completionTokens": 1800, "totalTokens": 6700 }],
    "company": [{ "tier": "smart", "calls": 380, "promptTokens": 121000, "completionTokens": 42000, "totalTokens": 163000 }]
}
```

Omit `user_id` to get the company totals only.
