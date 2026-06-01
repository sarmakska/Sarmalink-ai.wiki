# Voice

Two routes, each fronting a cascade.

## TTS: POST /api/v1/tts

Body:

```json
{ "text": "Hello world", "voice": "default", "language": "en" }
```

Returns raw `audio/wav` bytes.

Cascade order:

1. **Cloudflare Workers AI MeloTTS** (`@cf/myshell-ai/melotts`), rotating across up to four account/token pairs (`CLOUDFLARE_ACCOUNT_ID`/`CLOUDFLARE_API_TOKEN` plus the `_2`, `_3`, `_4` suffixed pairs).
2. **Gemini TTS** (`gemini-2.5-flash-preview-tts`) as a paid fallback, rotating across all configured Gemini keys.

Supported language codes: `en`, `es`, `fr`, `zh`, `ja`, `ko`.

## STT: POST /api/v1/stt

`multipart/form-data` with one field, `file`, containing the audio (webm, mp3, wav, m4a).

Returns:

```json
{ "ok": true, "text": "...", "language": "en", "provider": "groq" }
```

Cascade order:

1. **Groq Whisper Large v3 Turbo**, rotating across all Groq keys.
2. **Cloudflare Workers AI Whisper** (`@cf/openai/whisper`), rotating across account/token pairs.

## Required env (placeholder example)

```
GROQ_API_KEY=your-groq-key
GROQ_API_KEY_2=your-other-groq-key
CLOUDFLARE_ACCOUNT_ID=your-account-id
CLOUDFLARE_API_TOKEN=your-token
GOOGLE_GEMINI_API_KEY=your-gemini-key
```
