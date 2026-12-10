# Garland AI Engineer Roadmap — Become an AI Engineer (2026)

**Version:** v1.3.2
**Price:** US$49 one-off
**What it is:** A single-file HTML guide and roadmap app for becoming an AI engineer in 2026. Original guidance, inspired by Code Head's video "A Practical Guide To Becoming An AI Engineer (2026)" — not a copy of its script or text.

**What's new in v1.3.2 (Dec 2026):** Google Gemini (hosted) added to `API.md` and `config.example.json` — the correct `generateContent` API, `gemini-3.8-flash`, base `https://generativelanguage.googleapis.com/v1beta`, with an empty placeholder key only. Gemini 3 update: default model `gemini-3.8-flash`, pro option `gemini-3-pro`. Live use needs the buyer's own `GEMINI_API_KEY` from Google AI Studio. The guide itself still works offline and connects to nothing.

**Included:** `ai-engineer-roadmap.html` + `README.md` + `API.md` + `config.example.json`

## What is inside

- **Home** — what an AI engineer does, how long it takes (about 6 months at 10–15 hours a week), and your progress at a glance.
- **Roadmap** — 8 stages: Python, ML basics, LLMs, RAG, agents, APIs, deployment, portfolio & interviews. Each stage has plain-language guidance and a "done when you can" check.
- **Week-by-week plan** — a 26-week plan with a build project for each block, plus a week picker.
- **Skills checklist** — 25 skills to tick off as you can do them (not just read about them), with a progress bar. Nothing is saved — it is for your own use, on your own computer.
- **Projects** — 5 projects in order: FAQ chatbot, document search (RAG), agent with one tool, API service, deployed app.
- **Interviews** — 3 practice questions with good example answers, plus a before-the-interview checklist.
- **Help** — how to use the guide, and what it is and is not.

## Google Gemini — the hosted option (v1.3.2)

Google Gemini is a hosted frontier model. A learner following this
roadmap will meet it: multimodal text and image understanding, long
context, and fast replies (`gemini-3.8-flash`; pro option `gemini-3-pro`).
This guide itself
does not run Gemini — it documents the correct API so the learner
can try it with **their own** key from Google AI Studio, through the
`generateContent` endpoint at
`https://generativelanguage.googleapis.com/v1beta`. Full details are
in `API.md`; example settings are in `config.example.json` under
`api.gemini` (empty placeholder key only).

**Gemini 3 models (Dec 2026):** default `gemini-3.8-flash` — 1,048,576-token context, 64,000-token output, multimodal text/image/audio/video input, $0.75/$3.75 per 1M tokens intro, rising to $1.50/$7.50 after 31 Dec 2026. Pro option `gemini-3-pro` — $1.25/$5.00 per 1M tokens, 2M-token context for paid customers. Gemini 3 Flash Preview — $0.50/$3.00 per 1M tokens, 1M-token context.

No Gemini 5 exists as of Dec 2026 — latest is Gemini 3.8 Flash / Gemini 3 Pro. Updated Dec 2026.

Honest limits: this guide does **not** beat Gemini on raw capability,
model size, or scale. It is a study plan, not a model. Garland wins
on being a clear, simple, one-off plan you can follow and tick off.
Live Gemini answers cost whatever Google charges under the buyer's
account, and they need the internet; the guide itself works offline.

## Buyer needs

A web browser. That is all, to use the guide. To follow the roadmap for real, the buyer needs their own computer, their own accounts with the LLM / hosting providers they choose, and their own API keys (kept on their own computer or server, never in a public page).

## Honest limits

- A study plan and checklist only. **Not a course, not a certificate, and not a job guarantee.** No guide can promise a job — only the buyer's work, portfolio, and the jobs available at the time can do that.
- **No claim to beat Scrimba, DataCamp, CodeCrafters, AlgoMonster, or any other course platform** on video lessons, scale, or capability. They are far bigger systems. This guide wins on being a clear, simple, one-off plan you can follow and tick off.
- Resource names are mentioned in general terms only (for example, Python's own documentation, scikit-learn's guides, and the documentation of the LLM provider the buyer chooses). No course is endorsed, and there are no affiliate links. Buyers must check any paid resource's price and terms themselves before paying.
- No API keys, models, accounts, hosting, or support are included. Times are a guide only — steady progress beats rushed progress.
- The guide explains engines and APIs; it does not run a model or connect to any service. The Local AI Engines product covers choosing a local engine.

## How to use it

1. Open `ai-engineer-roadmap.html` in a browser.
2. Start on Home, read the Roadmap, then follow the week-by-week plan.
3. Tick skills as you can do them. Build the five projects in order.
4. Use Interviews when you are ready to apply.

## Speed

Single file, no external requests, no delays. Opens instantly and works offline.
