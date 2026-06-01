# Exports

Two export routes plus a reasoning-leak stripper that runs over streamed text.

## POST /api/v1/export/pdf

Body:

```json
{ "content": "# Title\n\nSome **markdown** body.", "filename": "report" }
```

Returns `application/pdf` with a `Content-Disposition: attachment` header. Built with pdfkit.

Markdown handling is deliberately minimal: `# `, `## `, `### ` headings, blank-line paragraphs, and `- ` bullets. For richer output, pre-render the markdown to HTML upstream and feed plain text into the route.

## POST /api/v1/export/xlsx

Single-sheet body:

```json
{
    "headers": ["Name", "Score"],
    "rows": [["Alice", 92], ["Bob", 87]],
    "filename": "scores"
}
```

Multi-sheet body:

```json
{
    "sheets": [
        { "name": "Q1", "headers": ["Month", "Revenue"], "rows": [["Jan", 1200], ["Feb", 1500]] },
        { "name": "Q2", "headers": ["Month", "Revenue"], "rows": [["Apr", 1800]] }
    ],
    "filename": "revenue"
}
```

Built with exceljs. Cell values can be `string`, `number`, `boolean`, or `null`.

## Reasoning-leak stripper

`lib/sanitize/reasoning.ts` exposes:

- `stripReasoning(text)` for a complete string.
- `createStreamStripper()` for streamed token output. The stripper buffers anything inside an open `<think>` block until the closing tag arrives, then drops the entire span. It also removes chatty preambles such as `Let me think...` or `Here's my reasoning:`.

Wire `createStreamStripper()` into your chat-stream output so the client never sees the model's scratchpad.

```ts
import { createStreamStripper } from '@/lib/sanitize/reasoning'

const stripper = createStreamStripper()
for (const chunk of upstreamTokens) {
    const safe = stripper.push(chunk)
    if (safe) emitToClient(safe)
}
const tail = stripper.flush()
if (tail) emitToClient(tail)
```
