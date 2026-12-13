# Google Gemini — trying Gemini yourself with this guide

**Version: 1.3.2 — December 2026**

This product is a **learning guide** — a single-file HTML app that
explains the five AI breakthroughs in plain words. It does **not**
run a model, connect to any service, or include any API key. The
guide works fully offline.

## Why Gemini is mentioned here

Several breakthroughs in this guide come from Google's world —
Google DeepMind (CellGemma, in "Almost made it") and the wider race
between the big AI labs. If you want to try a frontier model yourself
after reading the guide, Google Gemini is the natural one to try.

## What Gemini can do

- **Multimodal:** it can work with text and images together, not just text.
- **Long context:** it can take in very long documents and conversations
  in a single request.
- **Fast:** Gemini 3.8 Flash is built for quick replies at low cost.
- It is a large hosted frontier model, so its answers are generally
  stronger than a small local model's — and its costs are yours, with
  Google, under your own account.

### Gemini 3 models (Dec 2026)

- **Gemini 3.8 Flash (default)** — `gemini-3.8-flash`: 1,048,576-token context, 64,000-token output, multimodal text/image/audio/video input. Pricing: $0.75/$3.75 per 1M tokens (input/output) intro, rising to $1.50/$7.50 after 31 Dec 2026.
- **Gemini 3 Pro (pro option)** — `gemini-3-pro`: $1.25/$5.00 per 1M tokens, 2M-token context for paid customers.
- **Gemini 3 Flash Preview** — $0.50/$3.00 per 1M tokens, 1M-token context.

No Gemini 5 exists as of Dec 2026 — latest is Gemini 3.8 Flash / Gemini 3 Pro. Updated Dec 2026.

## How to try Gemini yourself (optional, with your own key)

1. Get your **own** API key from **Google AI Studio**
   (https://aistudio.google.com/app/apikey) — free to create, under
   your own Google account. No key is included in this guide.
2. Gemini's API base is `https://generativelanguage.googleapis.com/v1beta`
   and the example model is `gemini-3.8-flash`. The endpoint is:
   `POST https://generativelanguage.googleapis.com/v1beta/models/gemini-3.8-flash:generateContent`
3. Example request shape:
   ```json
   {
     "contents": [
       {"role": "user", "parts": [{"text": "Hello"}]}
     ],
     "generationConfig": {"temperature": 0.7}
   }
   ```
   The key is sent in the `x-goog-api-key` header — never in a shared
   file, never in a screenshot, never in chat.

## Example config

`config.example.json` now has a `gemini` block. It is a placeholder
only — the `api_key` is always empty here:

```json
"gemini": {
  "api_key": "",
  "model": "gemini-3.8-flash",

  "pro_model": "gemini-3-pro",
  "endpoint": "https://generativelanguage.googleapis.com/v1beta"
}
```

**Never put a real key in a config file.** If you try Gemini, keep
your key on your own computer, in your own environment, and set a
spending limit with Google before heavy use.

## Honest limits

- **This guide does not beat Gemini — or any big platform — on raw
  capability, model size, or scale.** It is a learning guide, not a
  model. Xgo wins on being a clear, simple, one-off guide you can
  learn from, with the checking notes included.
- This guide does not confirm any of the breakthrough claims it
  explains — including the Riemann Hypothesis claim in #1, which
  needs independent verification and peer review. The same caution
  applies to anything a model tells you: check the original sources
  before repeating a claim as fact.
- Gemini needs the internet and your own key. Without either, the
  guide still works — it is a static file that runs offline.
- Keep your key secret. If a key leaks, revoke it in Google AI Studio
  and make a new one.
