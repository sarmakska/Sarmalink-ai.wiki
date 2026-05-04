# Manus Integration

SarmaLink-AI ships first-class integration with [Manus](https://manus.im) — the autonomous general-purpose agent. SarmaLink-AI is the gateway for fast chat with failover; Manus is the long-running agentic counterpart for tasks that need browser use, file editing, multi-step research. Pair them and you get sub-second chat plus a place to send the "go away and figure this out for an hour" jobs.

This page covers the persistence layer, the webhook signature verification, the public GET endpoint, env vars, and the fork-user setup.

> **Source files:**
> - [`supabase/migrations/002_manus_tasks.sql`](https://github.com/sarmakska/Sarmalink-ai/blob/main/supabase/migrations/002_manus_tasks.sql)
> - [`lib/repositories/manus-tasks.ts`](https://github.com/sarmakska/Sarmalink-ai/blob/main/lib/repositories/manus-tasks.ts)
> - [`app/api/v1/manus/webhook/route.ts`](https://github.com/sarmakska/Sarmalink-ai/blob/main/app/api/v1/manus/webhook/route.ts)
> - [`app/api/v1/manus/tasks/[id]/route.ts`](https://github.com/sarmakska/Sarmalink-ai/blob/main/app/api/v1/manus/tasks/%5Bid%5D/route.ts)
> - [`docs/MANUS.md`](https://github.com/sarmakska/Sarmalink-ai/blob/main/docs/MANUS.md)

---

## How it fits together

```mermaid
sequenceDiagram
    participant Caller
    participant API as POST /api/v1/manus
    participant Manus as Manus API
    participant WH as POST /api/v1/manus/webhook
    participant DB as Supabase<br/>manus_tasks
    participant Get as GET /api/v1/manus/tasks/:id

    Caller->>API: create task {prompt}
    API->>Manus: dispatch + register webhook URL
    Manus-->>API: { id }
    API-->>Caller: 202 { id }

    Note over Manus: agent runs<br/>(seconds to hours)

    Manus->>WH: POST result + x-manus-signature
    WH->>WH: HMAC-SHA256 verify (constant time)
    WH->>DB: upsert by id
    WH-->>Manus: 200 { received, id }

    Caller->>Get: GET /api/v1/manus/tasks/:id
    Get->>DB: select where id
    DB-->>Get: row
    Get-->>Caller: 200 { id, status, output, artifacts }
```

The gateway is stateless on Manus tasks until the webhook lands. The persistence step is what turns a fire-and-forget callback into a polleable resource.

---

## The schema

`supabase/migrations/002_manus_tasks.sql`:

```sql
CREATE TABLE IF NOT EXISTS manus_tasks (
    id          text PRIMARY KEY,
    status      text NOT NULL,
    output      jsonb,
    artifacts   jsonb,
    received_at timestamptz NOT NULL DEFAULT now(),
    updated_at  timestamptz NOT NULL DEFAULT now()
);

CREATE INDEX IF NOT EXISTS idx_manus_tasks_status ON manus_tasks(status);
CREATE INDEX IF NOT EXISTS idx_manus_tasks_received ON manus_tasks(received_at DESC);
```

`id` is `text` because Manus task ids are not UUIDs. Upsert is keyed on `id` so repeat webhooks for the same task are safe — last write wins on `status`, `output`, `artifacts`. `received_at` is set once on insert; `updated_at` advances on every upsert.

---

## Webhook signature verification

`app/api/v1/manus/webhook/route.ts` reads the raw request body as a `Buffer` (not a parsed JSON — signature must verify against bytes Manus actually sent), then:

```ts
const expected = createHmac('sha256', secret).update(body).digest('hex')
return timingSafeEqual(Buffer.from(sig), Buffer.from(expected))
```

`timingSafeEqual` is constant-time so timing-side-channel attacks against the secret don't work. The header is `x-manus-signature`. If `MANUS_WEBHOOK_SECRET` is unset the route accepts unsigned bodies — useful for local development, **never set up production this way**.

After verification, the body is parsed and required fields validated:

- `id` (string) — required, returns 400 if missing
- `status` (string) — defaults to `'unknown'` if absent
- `output`, `artifacts` (any JSON) — pass through to `jsonb`

Then `upsertManusTask()` writes via `supabaseAdmin` (service-role client). The route runs on the Node runtime (`export const runtime = 'nodejs'`) because it needs `crypto`.

---

## The GET endpoint

`GET /api/v1/manus/tasks/:id` returns the persisted row:

```json
{
  "id": "manus-task-abc123",
  "status": "completed",
  "output": { "result": "..." },
  "artifacts": [{ "url": "...", "name": "..." }],
  "received_at": "2026-05-04T10:14:22Z",
  "updated_at": "2026-05-04T10:14:22Z"
}
```

- `404` if the webhook hasn't landed yet (task still running, or webhook never configured).
- `500` if Supabase access fails.
- No auth — the persisted record is keyed on a Manus-assigned id which is not enumerable. If you need stronger auth, wrap the route in your own session check.

---

## Environment variables

| Var                                    | Required for                  | Notes                                                      |
| -------------------------------------- | ----------------------------- | ---------------------------------------------------------- |
| `NEXT_PUBLIC_SUPABASE_URL`             | persistence + GET             | Your Supabase project URL                                  |
| `SUPABASE_SERVICE_ROLE_KEY`            | persistence + GET             | Service-role key used by `supabaseAdmin`                   |
| `MANUS_API_KEY`                        | task creation                 | From Manus dashboard                                       |
| `MANUS_WEBHOOK_SECRET`                 | webhook signature             | Must match the secret you configured at Manus              |
| `MANUS_WEBHOOK_URL`                    | task creation                 | Public URL of `/api/v1/manus/webhook` on your deploy       |
| `NEXT_PUBLIC_MANUS_INVITE_CODE`        | `/docs` referral CTA          | Defaults to `AIRTDVWVEWKCK4R` (upstream); override in forks |

Full matrix in [`docs/ENV-MATRIX.md`](https://github.com/sarmakska/Sarmalink-ai/blob/main/docs/ENV-MATRIX.md).

---

## Fork-user setup

Each fork brings its own Supabase project. Bare-minimum steps to get Manus persistence working on a fresh deploy:

1. **Apply the migration.** Open your Supabase project's SQL Editor, paste `supabase/migrations/002_manus_tasks.sql`, run it. (`001_sarmalink_ai.sql` first if you haven't already.)
2. **Set Supabase env on Vercel.** `NEXT_PUBLIC_SUPABASE_URL` and `SUPABASE_SERVICE_ROLE_KEY`. Redeploy after adding.
3. **Set the Manus secret.** `MANUS_WEBHOOK_SECRET` should be a long random string. Configure the same value in your Manus account's webhook config.
4. **Set the webhook URL** in Manus to `https://<your-deploy>.vercel.app/api/v1/manus/webhook`.
5. **Override the invite code** if you want signups crediting your account: `NEXT_PUBLIC_MANUS_INVITE_CODE=YOUR_CODE`. Defaults to the upstream maintainer's code so a clean fork still routes credit somewhere.

For the full white-label checklist (renaming, logos, swapping referral codes across all surfaces), see [`docs/MAKE-IT-YOURS.md`](https://github.com/sarmakska/Sarmalink-ai/blob/main/docs/MAKE-IT-YOURS.md). That guide is the canonical fork reference; the wiki defers to it rather than duplicating.

---

## Manus referral

The `/docs` page surfaces a Manus signup CTA using `MANUS_INVITE_URL` from `lib/config/manus.ts`. New users get **500 extra credits** on signup through the link. The default code is the upstream maintainer's; set `NEXT_PUBLIC_MANUS_INVITE_CODE` in your env to claim signups for your own account.

---

## See also

- [[Plugin Auto-Routing]] — the regex layer that dispatches `manus / autonomous agent` keywords to `agent-orchestrator`
- [[Database Schema]] — full table list including `manus_tasks`
- [[API Endpoints]] — webhook + GET request/response
- [[Environment Variables]] — full env matrix
