# Wilson × Grok — Fit, Facts and Unknowns

This document separates **verified facts**, **assumptions** and **things to verify**
before the proposal claims them.

> Wilson is independent. It is not affiliated with or endorsed by xAI. Grok is not
> integrated today.

---

## 1. Program facts

| Fact | Status | Source |
|---|---|---|
| Program: **Grok for Builders** | Verified | `https://grok.com/builders` |
| Launch: 4 December 2026, rolling applications | Verified by coverage and announcement | Official page + launch posts |
| Audience: developers and open-source maintainers building with Grok | Verified | Official page |
| Benefits: early access, Ultra, direct line to the team | Verified | Official page |
| Ultra includes Grok Build, Grok API, Grok, Grok Bot, X | Verified | Official page |
| Public acceptance rubric, deadline, seat count | **Not published** | Official page |
| Exact API quota/tokens included | **Not published** | Official page/announcement |

The program is a subscription/early-access program, not a partnership or grant
program. Do not present it as an acquisition or “official partner” path.

---

## 2. Grok API facts

| Fact | Status | Source |
|---|---|---|
| OpenAI-compatible API | Verified | xAI docs |
| Base URL `https://api.x.ai/v1` | Verified | xAI docs |
| Chat completions endpoint `/v1/chat/completions` | Verified | xAI docs |
| Models include `grok-4.7`, `grok-4.6`, `grok-4.5` | Verified | xAI models page |
| 500k context on current text models | Verified | xAI models page |
| Native tool calling / structured outputs | Verified | xAI docs |
| Web/X search as server-side tools | Verified | xAI docs |
| API is prepaid; separate from the chat subscription | Verified | xAI docs/pricing |
| Exact model access depends on account/region | Verified | xAI docs |

Pricing snapshot (text, per 1M tokens): `grok-4.7` about $2 input / $6 output for
prompts under 200k tokens. Prices change; check the official page before budgeting.

---

## 3. Grok Voice facts

| Fact | Status | Source |
|---|---|---|
| Realtime speech-to-speech API | Verified | xAI docs / Voice API |
| WebSocket endpoint `wss://api.x.ai/v1/realtime` | Verified | xAI docs |
| OpenAI Realtime-compatible event schema | Verified | xAI docs/coverage |
| Model `grok-voice-3.0` / `grok-voice-latest` | Verified | xAI docs/coverage |
| Price about $0.08 per minute of audio | Verified | xAI pricing |
| 20+ languages claimed; Russian listed | Reported | xAI Voice materials; verify in eval |
| Ephemeral tokens recommended for client apps | Verified | xAI docs |
| Region/account availability may differ | Reported | xAI docs/terms |

Wilson’s plan: opt-in cloud voice mode with local Vosk fallback. Not a replacement for
on-device wake.

---

## 4. Grok Build facts

| Fact | Status | Source |
|---|---|---|
| Terminal coding agent / CLI with plan mode, subagents, MCP | Verified | xAI Grok Build page/docs |
| Reads `AGENTS.md`, skills, MCP servers | Verified | Grok Build docs |
| Open-source repository | Verified | `github.com/xai-org/grok-build` |
| Listed in Wilson’s ACP agent registry (not installed in the screenshot) | Verified in the app screenshot | `assets/screenshots/extensions-agents.png` |

Grok Build is a **coding agent**, not a home agent. Wilson’s fit is the **API and
Voice** layers; Grok Build is a useful ecosystem hook and a possible development tool.

---

## 5. Grok Bot vs Wilson

| | Grok Bot | Wilson |
|---|---|---|
| Runtime | Persistent cloud computer | Android tablet + local devices |
| Primary work | Browser, files, terminal, apps | Voice, home devices, tools, bots |
| Identity | Named bots on a shared cloud VM | One local agent + PC-hosted bots |
| Strength | General knowledge work | Physical-world actions, local voice, home context |
| Relationship | Complementary | Not an “analog” |

Do not call Wilson a Grok Bot alternative. It is a home/edge agent that can use Grok
as a cloud brain.

---

## 6. What Wilson can offer Grok

- A **real Android wall-panel testbed** for tool calling and low-latency voice.
- A **physical-world safety model**: confirmations, audit, honest failures.
- A **provider-agnostic agent core** that can add Grok without a rewrite.
- A **100-case RU/EN eval** with reproducible results.
- An honest case study: where Grok wins, where it fails, what Android needs.

---

## 7. What to ask for

- Ultra/API access to run the eval and add a Grok provider.
- A technical contact for feedback on tool calling and Voice.
- Early access to Voice features, if available.

Not: a grant, an acquisition, a partnership announcement, an “official” badge.

---

## 8. What must be verified before claiming

- [ ] Exact model IDs available to the account.
- [ ] Tool-calling compatibility with Wilson’s schemas and `tool_choice`.
- [ ] Streaming/SSE differences.
- [ ] Web search support and pricing.
- [ ] Grok Voice Russian quality and latency on the tablet.
- [ ] Ephemeral token flow for a client app.
- [ ] Region/account eligibility.
- [ ] Current pricing and quota.

Until these are checked, the correct phrase is **“planned integration”**, not
“Grok-powered”.

---

## 9. Sources

- Grok for Builders — https://grok.com/builders
- xAI models and pricing — https://docs.x.ai/docs/models
- xAI API docs — https://docs.x.ai
- Grok Build — https://x.ai/cli and https://github.com/xai-org/grok-build
- xAI Terms of Service — https://x.ai/legal/terms-of-service
- Grok Voice API — xAI docs / Voice API pages
- Local evidence — Wilson screenshots and tests, summarised in this repository

Facts were checked on **5–7 December 2026**. The AI platform moves fast; re-check
before submitting an application or quoting a price.
