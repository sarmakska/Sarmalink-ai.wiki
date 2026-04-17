# Database Schema

Four tables, one view, two migration files. This page is the full reference.

Canonical SQL lives in `supabase/migrations/001_sarmalink_ai.sql`. Run it in the Supabase SQL editor as part of setup.

---

## `ai_chat_sessions`

One row per conversation. Stores the full message history as JSONB.

```sql
CREATE TABLE ai_chat_sessions (
    id          uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id     uuid NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
    title       text NOT NULL DEFAULT 'New Chat',
    messages    jsonb NOT NULL DEFAULT '[]'::jsonb,
    created_at  timestamptz NOT NULL DEFAULT now(),
    updated_at  timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX idx_ai_sessions_user ON ai_chat_sessions(user_id, updated_at DESC);
```

### Column notes

- **`messages`** — array of `{ role: 'user' | 'assistant', content: string, image?: string }` objects. Base64 image data is stripped before save (uploaded to R2, replaced with signed URLs).
- **`title`** — auto-generated from the first user message (truncated to 50 chars).
- **`updated_at`** — manually updated on every save. Powers the sidebar ordering and auto-deletion of oldest sessions.

### Retention policy

Sessions are capped at **50 per user**. The repository code (`lib/repositories/sessions.ts`) deletes the oldest when a new session is created past this cap.

### Indexes

The primary index covers the session list query: `SELECT id, title, updated_at FROM ai_chat_sessions WHERE user_id = $1 ORDER BY updated_at DESC LIMIT 50`.

---

## `ai_chat_usage`

Per-user, per-model, per-day message counts. Powers quota enforcement.

```sql
CREATE TABLE ai_chat_usage (
    id        uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id   uuid NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
    model_id  text NOT NULL,
    date      date NOT NULL DEFAULT CURRENT_DATE,
    count     integer NOT NULL DEFAULT 1,
    CONSTRAINT ai_chat_usage_unique UNIQUE (user_id, model_id, date)
);
```

### Column notes

- **`model_id`** — the mode the user selected, e.g. `'smart'`, `'reasoner'`, `'live'`. Matches the `ModelId` union in `lib/ai-models.ts`.
- **`date`** — UTC date. Rollover is at UTC midnight.
- **`count`** — incremented on every successful message in this mode.

### Write pattern

The route handler does an upsert:

```sql
INSERT INTO ai_chat_usage (user_id, model_id, date, count)
VALUES ($1, $2, CURRENT_DATE, 1)
ON CONFLICT (user_id, model_id, date)
DO UPDATE SET count = ai_chat_usage.count + 1;
```

---

## `ai_events`

Observability log. Every failover step inserts a row.

```sql
CREATE TABLE ai_events (
    id          uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id     uuid,
    event_type  text NOT NULL,       -- 'message' | 'rate_limit' | 'error' | 'fallback'
    model_id    text,                -- 'smart' | 'reasoner' | etc.
    backend     text,                -- human label e.g. 'Groq GPT-OSS 120B'
    key_index   integer,             -- which key in the pool (1-indexed)
    status      text,                -- HTTP status or named error
    latency_ms  integer,             -- TTFT on success, null otherwise
    tokens_out  integer,             -- approximate
    meta        jsonb,               -- additional debug info
    created_at  timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX idx_ai_events_user ON ai_events(user_id, created_at DESC);
```

### Event types

- **`message`** — a successful streamed response completed
- **`rate_limit`** — the provider returned 429 for this specific key
- **`error`** — any other failure (5xx, network, empty stream, JSON parse error)
- **`fallback`** — the failover chain exhausted and a last-resort non-failover path was tried (e.g. OpenRouter one-shot)

### Retention

Not auto-pruned by the app. For production, set up a Supabase scheduled function or a cron job to delete events older than 90 days:

```sql
DELETE FROM ai_events WHERE created_at < now() - interval '90 days';
```

### Typical queries

See [[Observability and Health]] for example SQL — latency percentiles, per-backend success rates, etc.

---

## `ai_user_memories`

Persistent user facts for ChatGPT-style memory. One row per user.

```sql
CREATE TABLE ai_user_memories (
    id         uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id    uuid NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
    facts      jsonb NOT NULL DEFAULT '[]'::jsonb,
    updated_at timestamptz NOT NULL DEFAULT now(),
    created_at timestamptz NOT NULL DEFAULT now(),
    CONSTRAINT ai_user_memories_user_unique UNIQUE (user_id)
);
```

### Column notes

- **`facts`** — JSONB array of short strings, each a self-contained fact about the user.
- **Capped at 30 facts** — the memory extractor truncates to the most recent 30 whenever new facts are merged.
- **Deduplicated** — the extractor does fuzzy matching against existing facts to avoid storing the same thing twice.

### Write pattern

Background job fires after every session save (4+ messages). Uses a cheap model (Groq Llama 3.1 8B) to extract facts, merges with existing, saves via upsert:

```sql
INSERT INTO ai_user_memories (user_id, facts, updated_at)
VALUES ($1, $2, now())
ON CONFLICT (user_id)
DO UPDATE SET facts = $2, updated_at = now();
```

---

## `ai_usage_today` (view)

Aggregate view for admin dashboards.

```sql
CREATE OR REPLACE VIEW ai_usage_today AS
SELECT
    model_id,
    SUM(count) AS total_messages,
    COUNT(DISTINCT user_id) AS active_users
FROM ai_chat_usage
WHERE date = CURRENT_DATE
GROUP BY model_id;
```

Query example:

```sql
SELECT * FROM ai_usage_today;
-- ┌──────────┬────────────────┬──────────────┐
-- │ model_id │ total_messages │ active_users │
-- ├──────────┼────────────────┼──────────────┤
-- │ smart    │ 847            │ 12           │
-- │ fast     │ 1203           │ 18           │
-- │ live     │ 234            │ 8            │
-- └──────────┴────────────────┴──────────────┘
```

---

## Row-Level Security

RLS is enabled on the user-facing tables. The migration file creates default policies:

```sql
-- ai_chat_sessions
ALTER TABLE ai_chat_sessions ENABLE ROW LEVEL SECURITY;

CREATE POLICY "users read own sessions"
    ON ai_chat_sessions FOR SELECT USING (auth.uid() = user_id);
CREATE POLICY "users write own sessions"
    ON ai_chat_sessions FOR ALL USING (auth.uid() = user_id);
CREATE POLICY "service role full access"
    ON ai_chat_sessions FOR ALL USING (true);
```

The `service role full access` policy lets `supabaseAdmin` bypass RLS for the admin endpoint and event logging.

**Never expose the service role key to the client.** See [[Security and Prompt Injection]].

---

## TypeScript types

`lib/types/database.ts` hand-maintains TypeScript interfaces matching the schema:

```ts
export interface AiChatSession {
    id: string
    user_id: string
    title: string
    messages: ChatMessageRow[]
    created_at: string
    updated_at: string
}

export interface ChatMessageRow {
    role: 'user' | 'assistant'
    content: string
    image?: string
}

// ... and so on
```

For auto-generation, run:

```bash
npx supabase gen types typescript --project-id YOUR_PROJECT_REF > lib/types/database.ts
```

This replaces the hand-maintained types with Supabase's generated ones.

---

## Migrations

As the schema evolves, add new migration files:

```
supabase/migrations/001_sarmalink_ai.sql         # initial schema
supabase/migrations/002_add_preferences.sql    # future
supabase/migrations/003_team_quotas.sql        # future
```

Run them in order in the Supabase SQL editor, or via `npx supabase db push` if using the Supabase CLI.

**Never edit an existing migration after it's been applied** — add a new one that alters the existing schema.

---

## Backup

Supabase's free tier doesn't include automated backups. For production:

- Use pg_dump + cron to a cloud storage bucket
- Or upgrade to Supabase Pro for daily backups with point-in-time recovery
- Or replicate to a separate Postgres instance

Critical tables to back up: `ai_chat_sessions` (user chat history), `ai_user_memories` (learned facts), `ai_chat_usage` (quota state).

---

## See also

- [[Architecture Overview]] — how the schema is used
- [[Observability and Health]] — query patterns for `ai_events`
- [[Rate Limits and Quotas]] — `ai_chat_usage` mechanics
- [[Security and Prompt Injection]] — RLS and privilege escalation
