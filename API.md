# API.md — Garland Top 5 AI Breakthroughs of December

**Version:** v1.3.2

This product is a learning guide. It does **not** connect to any API by itself, and it includes no API keys.

## APIs the buyer will meet while reading this guide

These are the correct real APIs behind the breakthroughs this guide
explains, with what auth they need. The buyer supplies their own
account and key, entered on their own computer, never in a public
page or in chat.

| Use | API | Base URL | Auth |
|---|---|---|---|
| Trying a frontier model yourself | Google Gemini API — `generateContent` | `https://generativelanguage.googleapis.com/v1beta` | Buyer's own key from Google AI Studio, sent in the `x-goog-api-key` header. Example model: `gemini-3.8-flash`. Endpoint: `POST /v1beta/models/gemini-3.8-flash:generateContent`. Pro option: `gemini-3-pro`. No key is included. See `GEMINI.md`. |
| Trying a local model | Ollama | `http://localhost:11434` | No key — local only. See the Garland Local AI Engines product for `GET /api/tags` and `POST /api/generate` |
| Trying another hosted model | OpenAI API (or any OpenAI-compatible API) | `https://api.openai.com/v1` | Buyer's own API key, server-side only |

## Google Gemini — the hosted option

Gemini is Google's hosted model — it runs on Google's servers, not on
the reader's computer. It is listed here because several breakthroughs
in this guide come from Google's world (Google DeepMind, CellGemma),
and a reader who wants to try a frontier model after reading will
meet it first.

- Base URL: `https://generativelanguage.googleapis.com/v1beta`
- API: `POST /v1beta/models/gemini-3.8-flash:generateContent`
- Auth: the buyer's own API key from **Google AI Studio**
  (https://aistudio.google.com/app/apikey), sent in the
  `x-goog-api-key` header. No key is included in this guide.
- Example settings are in `config.example.json` under `gemini`
  (empty placeholder key only).
- Pro option: `gemini-3-pro` (Gemini 3 Pro — $1.25/$5.00 per 1M
  tokens, 2M-token context for paid customers).

### Gemini 3 models (Dec 2026)

- **Gemini 3.8 Flash (default)** — `gemini-3.8-flash`: 1,048,576-token context, 64,000-token output, multimodal text/image/audio/video input. Pricing: $0.75/$3.75 per 1M tokens (input/output) intro, rising to $1.50/$7.50 after 31 Dec 2026.
- **Gemini 3 Pro (pro option)** — `gemini-3-pro`: $1.25/$5.00 per 1M tokens, 2M-token context for paid customers.
- **Gemini 3 Flash Preview** — $0.50/$3.00 per 1M tokens, 1M-token context.

No Gemini 5 exists as of Dec 2026 — latest is Gemini 3.8 Flash / Gemini 3 Pro. Updated Dec 2026.

## What is NOT included

- No API keys, no accounts, no hosting, no model files.
- No live connection from this guide to any provider.
- No confirmation of the breakthrough claims this guide explains —
  including the Riemann Hypothesis claim in #1, which needs
  independent verification and peer review before it counts as
  settled. The same caution applies to anything a model tells you:
  check the original sources before repeating a claim as fact.

## Safety

- Never put an API key in a public page, a shared file, or a screenshot.
- Set a spending limit with your provider before you start calling a paid API.
- Check anything an AI says before you rely on it — models can invent facts.
