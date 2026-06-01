# Agent Runner

`POST /api/v1/agent` decomposes a goal into a short plan, runs each step in turn, and synthesises a final answer.

Three layers, all backed by Groq Llama 3.3 70B:

1. **Planner** turns the goal into at most five sub-tasks, one per line.
2. **Worker** runs each sub-task with the prior outputs as context.
3. **Synthesiser** stitches the worker outputs into the final answer.

Hard caps: five steps, sixty seconds per worker call, one synthesiser call.

## Request

```json
{ "goal": "Outline a one-week study schedule for learning Rust" }
```

## Response

`text/event-stream` carrying these events:

```
data: {"type":"step","index":0,"title":"List the topics to cover"}
data: {"type":"token","index":0,"text":"..."}
data: {"type":"step_done","index":0,"output":"..."}
data: {"type":"done","summary":"..."}
data: {"type":"error","message":"..."}
```

Each event is a single JSON object on a `data:` line, terminated by a blank line.

## Client example

```ts
const res = await fetch('/api/v1/agent', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ goal: 'Plan a small project to learn Rust in a week' }),
})

const reader = res.body!.getReader()
const decoder = new TextDecoder()
let buf = ''
while (true) {
    const { value, done } = await reader.read()
    if (done) break
    buf += decoder.decode(value, { stream: true })
    let idx
    while ((idx = buf.indexOf('\n\n')) >= 0) {
        const frame = buf.slice(0, idx)
        buf = buf.slice(idx + 2)
        if (!frame.startsWith('data: ')) continue
        const event = JSON.parse(frame.slice(6))
        // handle event
    }
}
```

## Error handling

Any failure inside a worker emits an `error` event with the step number, and the runner continues with the next step (the failed step contributes `(step failed)` to the synthesiser context).
