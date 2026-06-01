# MCP Catalog

`POST /api/v1/mcp/catalog` exposes an in-process tool registry over HTTP. It is shaped like an MCP `tools/call` so the same client can target it.

This is separate from the existing `/api/v1/mcp` route, which forwards to remote MCP servers configured per-plugin. The catalog runs tools that live inside the gateway process.

## Authentication

Bearer token. Set `MCP_INTERNAL_KEY` in your environment.

```
Authorization: Bearer <MCP_INTERNAL_KEY>
```

## Request shapes

```json
{ "tool": "list_tools" }
{ "tool": "echo", "args": { "message": "hi" } }
```

## Demo tools

| Tool          | Args                  | Returns                  |
| ------------- | --------------------- | ------------------------ |
| `current_time`| `{}`                  | `{ "now": "2026-06-01T..." }` |
| `random_uuid` | `{}`                  | `{ "uuid": "..." }`      |
| `echo`        | `{ "message": "..." }`| `{ "message": "..." }`   |

## Registering your own tool

```ts
import { registerTool } from '@/lib/v2/mcp-catalog'
import { z } from 'zod'

registerTool({
    name: 'add',
    description: 'Add two numbers.',
    inputSchema: z.object({ a: z.number(), b: z.number() }),
    handler: ({ a, b }) => ({ sum: a + b }),
})
```

`inputSchema` is a Zod schema. Invalid arguments are rejected before the handler runs, so the handler can trust its input.

## Example call

```bash
curl -sS https://your-gateway.example.com/api/v1/mcp/catalog \
    -H "Authorization: Bearer $MCP_INTERNAL_KEY" \
    -H "Content-Type: application/json" \
    -d '{"tool":"echo","args":{"message":"hello"}}'
```
