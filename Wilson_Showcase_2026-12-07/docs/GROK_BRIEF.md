# Wilson — Grok Reviewer Brief

A two-minute read for a developer-program reviewer.

> Wilson is an independent project. It is **not affiliated with or endorsed by xAI**.
> Grok is **not integrated yet**; this brief describes the planned integration and
> the evidence behind it.

---

## 0. Two-minute path

1. **Main screen** — voice, calendar, tasks, bots, devices in one view.
2. **Bots widget** — who is working, who is waiting, what is ready.
3. **Artifacts** — a bot-produced research report with producer and format.
4. **Agent working / honest failure** — tool steps, real results, no fake success.
5. **Architecture** — one tool registry, one policy, one durable bot ledger.
6. **Planned Grok** — provider, Voice mode, 100-case eval, case study.

---

## 1. What Wilson is

A solo-built Android home agent with:

- on-device wake word and Vosk speech recognition;
- a deterministic fast path for lights, scenes, timers, reminders and lists;
- an LLM agent with **23 tool schemas** (19 in chat), native tool calling and a
  5-round budget;
- staged memory approved by the owner;
- real device control: Tuya, Tapo, Android TV, Bluetooth audio;
- **bots on a PC** through Codync Host: create/update/groups, delegate/status/cancel,
  a durable run ledger, one active run per bot and artifact delivery;
- a new light Home design with bots, artifacts, energy, delivery and device widgets;
- 6,000+ tests; last local run: **6,087 tests, 0 failures, 3 skipped**.

The source is private. This repository is the public presentation.

---

## 2. What is live

| Area | Evidence |
|---|---|
| Voice | On-device Vosk STT, TTS, barge-in, follow-up; the primary audio path stays local, a system fallback may use the platform provider |
| Fast path | Lights, scenes, timers, reminders, lists |
| Agent | Tool calling, approvals, audit, honest failures |
| Memory | Staged owner-approved facts |
| Devices | Tuya, Tapo, Android TV, Bluetooth |
| Bots | Delegation, groups, durable ledger, voice calls |
| Design | New light Home, bots/artifacts/devices widgets |
| Tests | 6,087 tests in the last local run |

---

## 3. What is planned

- **Grok as an optional cloud brain.** Add Grok as a provider in the existing
  OpenAI-compatible agent loop, with tool-calling tests.
- **Grok Voice mode.** Optional speech-to-speech with local Vosk fallback.
- **A 100-case Russian/English tool-calling eval.** Measure tool selection, argument
  accuracy, refusal on dangerous actions, latency and cost across Grok and the
  current providers.
- **A public case study.** Where Grok wins, where it fails, what an Android wall panel
  actually needs.
- **Training/education.** Bots produce a course; the user studies with the agent.
- **Cross-device ecosystem.** Android phone, iOS, watches, fitness bands and a web
  dashboard — one context, any device.

---

## 4. Why Grok

- **Grok Build is already listed in the ACP agent registry** shown in Wilson’s
  extensions screen. The next step is to make Grok a first-class model and voice
  provider.
- Wilson is a **physical-world agent**: real devices, confirmations, audit and honest
  failures. That is a useful testbed for tool calling beyond code generation.
- The project can produce **reproducible feedback** on Russian/English commands,
  far-field voice, latency and failure handling on Android.
- Wilson is **provider-agnostic**; Grok would not be a lock-in, it would be a
  measurable option.

---

## 5. What I am asking for

- Ultra / API access to run the eval and add a Grok provider.
- A technical contact for feedback on tool calling and Voice.
- Early access to Voice features, if available.

Not asking for: a grant, an acquisition, a partnership announcement, or an
“official” badge.

---

## 6. What I can give back

- A minimal, public Grok Android client with streaming and tool calling.
- A 100-case eval harness and an honest report.
- Real-hardware testing: tablet, lights, speaker, TV, Russian/English voice.
- Reproducible bug reports and upstream fixes.
- A public case study and a demo.

---

## 7. Honest gaps

- Grok is not integrated today; the current providers are GLM/DeepSeek.
- The core is private; the public proof would be a sample plus an eval.
- The design migration is in progress; some screens are still dark.
- No production release, CI or signed build yet.
- The core is private; public proof would be a sample plus an eval.

---

## 8. Links

- [Project overview](PROJECT_OVERVIEW.md)
- [Features](FEATURES.md)
- [Voice](VOICE.md)
- [LLM](LLM.md)
- [Architecture](ARCHITECTURE.md)
- [Bots](BOTS.md)
- [Ecosystem](ECOSYSTEM.md)
- [Roadmap](ROADMAP.md)
- [Collaboration](COLLABORATION.md)
- [Grok facts and unknowns](GROK_FIT.md)
- [90-second demo script](DEMO_SCRIPT.md)

---

## 9. One-line summary

> A solo developer built a real Android home agent with voice, tools, devices, memory,
> honest failures and a fleet of bots. Give it Grok and a public eval; it will return
> reproducible feedback and a credible Android reference.
