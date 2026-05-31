# MCP Tool-Call Passthrough

The Model Context Protocol is how tools advertise themselves to and are invoked by an LLM host. SarmaLink-AI registers an MCP plugin (`mcp-server-toolkit`) in the cross-repo registry, and the passthrough gives that registration teeth by speaking the MCP JSON-RPC 2.0 wire protocol over the Streamable HTTP transport.

Added in v1.3.0. Implementation: `lib/plugins/mcp.ts` and `app/api/v1/mcp/route.ts`. Tests: `__tests__/mcp.test.ts`.

---

## The two methods

A passthrough needs exactly two MCP methods:

- `tools/list` enumerates the tools the server exposes.
- `tools/call` invokes one tool by name with an arguments object.

---

## The endpoint

### List tools

```bash
curl "https://your-deploy.vercel.app/api/v1/mcp?plugin=mcp-server-toolkit"
```

Calls `tools/list` and returns `{ ok, status, result: { tools: [...] } }`. The `plugin` query parameter defaults to `mcp-server-toolkit`.

### Call a tool

```bash
curl -X POST https://your-deploy.vercel.app/api/v1/mcp \
  -H "content-type: application/json" \
  -d '{"plugin":"mcp-server-toolkit","tool":"search","args":{"q":"hello"}}'
```

Calls `tools/call` with the tool name and arguments, returning the structured result.

---

## Transport details

Each request is a single POST with `Accept: application/json, text/event-stream`, per the Streamable HTTP specification. A server may answer with a plain JSON body or an SSE stream carrying one JSON-RPC response; `parseRpcBody` handles both, scanning SSE `data:` lines for the first well-formed JSON-RPC frame.

---

## Security

The target plugin must be registered with an `mcp` intent and have its endpoint env var set (`PLUGIN_MCP_SERVER_URL`). The upstream bearer token is read from the plugin's configured token env var (`PLUGIN_MCP_SERVER_TOKEN`); a token is never accepted from the caller. A plugin that is not enabled returns `503`.

---

## See also

- [[Plugin Auto-Routing]]
- [[API Endpoints]]
