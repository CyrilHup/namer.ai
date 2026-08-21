<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://github.com/user-attachments/assets/0aa67016-6eaf-458a-adb2-6e31a0763ed6" />
</div>

# Namer.ai — Brand Brainstormer

An AI-powered web app that helps you brainstorm brand names and instantly checks domain availability. Describe what you need (e.g. "10 short .ai names for a fintech startup") and Namer.ai proposes candidates, checks which domains are free, and shows only the available ones.

Originally built with [AI Studio](https://ai.studio/apps/drive/1mZVZ0OjmYQ4ni7d_fSRarEiG6G-A2y-K).

## Features

- 💬 **AI brainstorming chat** powered by the Mistral API (tool-calling enabled)
- 🌐 **Automatic domain availability checks** triggered by the model via a `checkDomains` tool call
- 🏷️ **TLD selection** with presets (Popular, Tech, All) or a custom set (`.com`, `.io`, `.ai`, `.dev`, `.cloud`, …)
- 🔢 **Exact-count requests**: ask for a specific number of names (English or French phrasing) and the app keeps generating until enough are available
- 📋 **Domain cards** with availability status, one-click copy, and a registrar search link
- 🌗 **Light/dark theme** toggle (persisted, respects system preference)
- 📝 Markdown-formatted responses
- ℹ️ Built-in explanation of the naming workflow

## How It Works

1. The browser sends the conversation to `POST /api/chat`.
2. A Node backend forwards it to the Mistral API (`mistral-small-latest` by default) with the `checkDomains` function tool exposed. Missing tool calls are automatically executed server-side.
3. For each candidate name, the browser checks DNS records via Google's DNS-over-HTTPS API (`dns.google`): an `NXDOMAIN` response is treated as *available*.
   > ⚠️ This is an approximation based on public DNS data — not a WHOIS/RDAP lookup. Always confirm with a registrar before purchasing.
4. Only available domains are surfaced in the results.

Your API key stays on the server: the browser never receives it.

## Tech Stack

- **Frontend**: React 19, TypeScript, Vite, Tailwind CSS 4, lucide-react, react-markdown (+ remark-gfm)
- **Backend**: Node.js API endpoints (`api/chat.ts`, `api/health.ts`) plus a Vite dev-server middleware implementing the same routes locally (`vite.config.ts`)
- **AI**: [Mistral API](https://docs.mistral.ai/) chat completions with function/tool calling
- **Domain checks**: Google DNS-over-HTTPS (`https://dns.google/resolve`)

## Run Locally

**Prerequisites:** Node.js


1. Install dependencies:
   `npm install`
2. Set `MISTRAL_API_KEY` in `.env.local` (recommended) to your Mistral API key
   - Optional: set `MISTRAL_MODEL` (defaults to `mistral-small-latest`)
3. Run the app:
   `npm run dev`

The dev server starts on http://localhost:3000.

### Notes

- The browser never receives your API key. Calls go to `/api/chat`.
- You can verify server configuration via `GET /api/health`.

## Configuration

| Variable | Required | Description |
| --- | --- | --- |
| `MISTRAL_API_KEY` | Yes | Your Mistral API key (server-side only) |
| `MISTRAL_MODEL` | No | Model to use (defaults to `mistral-small-latest`) |

## Project Structure

```
├── App.tsx                  # Main UI: chat, theme, TLD state
├── api/
│   ├── chat.ts              # POST /api/chat (serverless handler)
│   └── health.ts            # GET /api/health
├── components/              # ChatMessage, DomainCard, Sidebar, SettingsPanel…
├── services/
│   ├── chatService.ts       # Client calls to /api/chat
│   └── domainService.ts     # DNS-over-HTTPS availability checks
├── server/
│   ├── mistralChat.ts       # Mistral request building + tool handling
│   └── domainTooling.ts     # Candidate/TLD extraction from model output
├── types.ts                 # Shared types + AVAILABLE_TLDS list
└── vite.config.ts           # Dev middleware mirroring the API routes
```
