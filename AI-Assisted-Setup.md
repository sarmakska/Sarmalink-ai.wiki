# AI-Assisted Setup

SarmaLink-AI can be set up entirely by an AI assistant. No terminal knowledge required.

## How it works

The repo includes a built-in setup skill that any AI coding tool can use. The AI:

1. Installs dependencies
2. Walks you through creating free accounts (Supabase, Groq, optional providers)
3. Creates your `.env.local` with your actual keys
4. Runs the database migration
5. Verifies the build works
6. Launches the app or deploys to Vercel
7. Optionally locks down registration

**Total time: ~15 minutes.**

## Choose your AI tool

### Claude Code (recommended)

The setup skill loads automatically when you open the repo.

```bash
git clone https://github.com/sarmakska/sarmalink-ai.git
cd sarmalink-ai
claude  # Opens Claude Code
```

Then say: **"Help me set up SarmaLink-AI"**

Claude reads the `CLAUDE.md` project file and the setup skill automatically. It knows exactly what to do.

### Cursor

1. Open the repo folder in Cursor
2. Press `Cmd+K` (Mac) or `Ctrl+K` (Windows)
3. Copy the full prompt from [`docs/SETUP-AI.md`](https://github.com/sarmakska/sarmalink-ai/blob/main/docs/SETUP-AI.md)
4. Paste it and follow the AI's instructions

### VS Code + GitHub Copilot

1. Open the repo in VS Code
2. Open Copilot Chat (sidebar or `Cmd+Shift+I`)
3. Paste the prompt from `docs/SETUP-AI.md`
4. Follow the steps

### ChatGPT / Gemini / Other

1. Open the prompt at [`docs/SETUP-AI.md`](https://github.com/sarmakska/sarmalink-ai/blob/main/docs/SETUP-AI.md)
2. Copy the entire "Setup Prompt" section
3. Paste it into your AI tool
4. Follow the instructions — copy-paste commands into your terminal as directed

## What you'll need

- **A computer** with Node.js 18+ installed
- **10-15 minutes**
- **A browser** to create free accounts

That's it. The AI handles the rest.

## After setup

Your AI assistant is running. To customize:

- **Change the name:** Edit `NEXT_PUBLIC_APP_NAME` in `.env.local`
- **Add more providers:** Sign up for free at any provider, paste the key into `.env.local`
- **Lock signups:** Uncheck "Enable sign-ups" in Supabase Dashboard → Authentication → Settings
- **Deploy publicly:** The AI can walk you through Vercel deployment too

## Contributing back

If the AI fixed something or improved the code during your setup, please submit a PR back to the repo. See [Contributing](Contributing).

---

Built by [Sarma Linux](https://sarmalinux.com) — open source, MIT license.
