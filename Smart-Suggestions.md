# Smart Suggestions

`POST /api/v1/suggestions` returns up to three short follow-up prompts a user might want to send next.

## Request

```json
{
    "userMsg": "How does a CDN cache invalidation work?",
    "aiMsg": "A CDN cache invalidation is..."
}
```

## Response

```json
{
    "ok": true,
    "suggestions": [
        "What's the cost of a global purge?",
        "How fast is stale-while-revalidate?",
        "Show me a sample purge API call."
    ]
}
```

The route calls Groq Llama 3.3 70B in JSON response mode, temperature 0.3, max 120 output tokens. It rotates across all configured Groq keys. If no key is configured the route returns `{ ok: true, suggestions: [] }`.

## Use in a chat UI

Render the three strings as clickable chips under the assistant's last reply. On click, send the chip text back to your chat route as if the user typed it.
