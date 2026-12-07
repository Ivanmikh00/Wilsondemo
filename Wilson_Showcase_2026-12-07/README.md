<div align="center">

<img src="assets/logo.png" width="76" alt="Wilson" />

# Wilson

**A solo-built Context Agent System for the home.**
Voice-first on Android. Real devices. A fleet of bots. One developer.

[Overview](docs/PROJECT_OVERVIEW.md) ·
[Features](docs/FEATURES.md) ·
[Voice](docs/VOICE.md) ·
[LLM](docs/LLM.md) ·
[Architecture](docs/ARCHITECTURE.md) ·
[Bots](docs/BOTS.md) ·
[Ecosystem](docs/ECOSYSTEM.md) ·
[Roadmap](docs/ROADMAP.md) ·
[Timeline](docs/TIMELINE.md) ·
[Design](docs/DESIGN.md) ·
[Grok brief](docs/GROK_BRIEF.md)

</div>

![Wilson main screen — bots widget](assets/screenshots/main-screen.png)

> **Status: active R&D prototype.** The Home screen is being migrated to the new
> light widget design; some surfaces still use the previous dark theme. The source
> code is private. This repository is a presentation of the product, the ideas and
> the engineering — not the product itself.

---

## What is Wilson?

Wilson turns an Android tablet into an always-on home agent. It listens for a wake
word, transcribes speech on-device, handles common commands through a deterministic
fast path, and uses an LLM only where reasoning or tool use is actually needed.

The project goes far beyond “chat + smart home”. Wilson is a **Context Agent System**:
it combines voice, a tool-using agent, real device control, staged memory, a task
board, cooking mode, a PC bridge, and a fleet of autonomous bots that produce
artifacts. It is designed around one rule: **never claim success if the action did
not happen**.

Wilson is built and maintained by **one developer**, with AI agents used as
execution and review tools. Architecture, product decisions, prompts, safety rules
and verification remain author-owned.

---

## Why it matters

- **Voice should be local.** Wake word and speech recognition run on-device; cloud
  LLM calls receive text, not raw audio. The primary audio path stays local.
- **Most commands should not need an LLM.** Lights, scenes, timers, reminders and
  lists work through a fast path.
- **Agents must be honest.** A failed device call becomes “not available”, not “done”.
- **Actions in the physical world need consent.** High-impact tools require explicit
  confirmation and are audited.
- **Memory must be visible.** New facts are staged; the owner approves or rejects them.
- **A home assistant should be more than a remote control.** It should handle tasks,
  bots, artifacts, cooking, planning and, next, learning.

---

## At a glance

| | |
|---|---|
| **Product** | Android wall-panel / tablet home agent |
| **Stack** | Kotlin, Jetpack Compose, Hilt, Room, WorkManager, Vosk |
| **Codebase** | 200k+ lines of Kotlin, 1,100+ Kotlin files |
| **Tests** | 6,000+ tests; last local run: **6,087 tests, 0 failures, 3 skipped** |
| **Agent** | OpenAI-compatible chat completions, native tool calling, 23 tool schemas (19 in chat) |
| **Sections** | Home, Agent, Devices, Planning, Tasks, Cooking, Settings, Weather |
| **Devices** | Tuya (local/cloud/SDK), Tapo, Android TV, Bluetooth audio |
| **Bots** | Codync Host on a PC over an E2E WebSocket; groups, delegation, durable run ledger |
| **Design** | New light widget system; migration in progress across all surfaces |
| **Surfaces** | Android tablet hub + PC bridge now; iOS, phones, watches, bands and web planned |
| **Team** | 1 developer |

---

## What is live today

| Area | What works | Status |
|---|---|---|
| Voice input | On-device Vosk STT, wake-word matching, follow-up window, barge-in, AEC | Beta |
| Voice output | System TTS, short spoken replies, stop words | Beta |
| Fast path | Lights, scenes, timers, reminders, shopping lists, calculator, app launch | Live |
| Agent | Tool calling, 5-round chat budget, honest tool results, approvals, audit | Beta |
| Tools | 23 schemas: devices, timers, reminders, memory, web, recipes, reports, apps | Beta |
| Memory | USER/MEMORY buckets, evict-oldest, injection hygiene, owner approval | Live |
| Tasks | Agent task board, schedules, background worker, reports, approvals | Beta |
| Devices | Tuya, Tapo, Android TV, Bluetooth audio; hidden-device policy | Beta / hardware-dependent |
| Bots | Create/update/groups, delegate/status/cancel, one-active-run, anti-flood | Beta |
| Bot calls | Voice call from the bot menu (device mode) | Beta |
| PC bridge | Codync Host: sessions, bots, groups, artifacts, extensions, calls | Beta |
| UI | New light Home, bots, artifacts, devices; dark console/extensions mid-migration | In progress |
| Tests | 6,087 tests in the last local run; no CI yet | Green locally |

Wilson is a real system, not a mockup: it runs on a physical tablet and controls
physical devices. It is also an active prototype: some paths are still being
hardened, and the design migration is not finished.

---

## In progress

- **Home redesign.** The new light widget layout is landing in the app; the agent
  console and extensions still use the previous dark theme.
- **Voice hardening.** Acoustic wake word, VAD, latency/false-wake measurements.
- **Skills in the prompt.** The skills store and UI exist; prompt injection is next.
- **Proactive scheduler.** Heartbeat and morning-briefing logic exist; scheduling is
  not wired yet.
- **Bot work surface.** The durable run ledger and work sheet exist; a unified bot
  board is next.
- **Text-tool call confirmation.** Calls from the bot menu work; calls requested by
  text need a pending-confirmation path.
- **Release engineering.** R8, ABI splits, baseline profile, CI and signing.

---

## Planned

- **Training & learning.** A user asks for a course; the agent delegates research,
  structure and material preparation to bots; the user studies with the agent and
  builds projects through the PC bridge.
- **Full Context Agent System.** Family profiles, presence, routines, proactive
  suggestions, purchase cycles, home monitoring and reminders when the user is away.
- **Bot board, video calls and routines.** A unified board for bot work, bots in video
  calls, web research, purchases and bookings.
- **Cross-device ecosystem.** Android phone, iOS, Wear OS/Apple Watch, fitness bands
  via Health Connect/HealthKit, and a web dashboard — one context, any device.
- **Grok integration.** Grok as an optional cloud brain and voice layer, with a
  public 100-case Russian/English tool-calling eval and an honest case study.
- **Home Assistant / Matter.** Broader device coverage beyond the current native
  integrations.
- **Family roles and privacy.** Owner/adult/child/guest scopes and per-person context.

See [ROADMAP.md](docs/ROADMAP.md) for phases and [CONTEXT_AGENT_SYSTEM.md](docs/CONTEXT_AGENT_SYSTEM.md)
for the long-term product vision.

---

## Product tour

### Main screen — bots at a glance

![Main screen](assets/screenshots/main-screen.png)

The new Home is a life dashboard: voice, calendar, tasks, bots, weather and devices
in one view. The bots widget shows who is working, who is waiting for approval, and
what is ready.

### Bots produce artifacts

![Artifacts](assets/screenshots/artifacts.png)

Bots do real work and return deliverables: research reports, technical specs, code
reviews, price analyses. The artifact card shows the producer, format and size.

### Devices

![Devices](assets/screenshots/devices.png)

Rooms, devices, power, brightness, colour and state. The same capability model is
used by the UI, the voice fast path and the agent tools.

### Agent working (mid-migration)

![Agent working](assets/screenshots/agent-working.png)

The agent shows its reasoning/tool steps and answers from the actual tool result.
This surface still uses the previous dark theme while the light design migration
continues.

### Honest failure

![Honest failure](assets/screenshots/honest-failure.png)

When the model cannot compose a final answer, Wilson says so instead of inventing
one. This is a real failure from the current build, kept because it proves the
product rule: no fake success.

### ACP agent registry (mid-migration)

![Extensions](assets/screenshots/extensions-agents.png)

The extensions screen discovers ACP agents and MCP connectors. Grok Build already
appears in the agent registry; the next step is to make Grok a first-class model and
voice provider.

---

## Bots, artifacts and the PC bridge

Wilson’s local agent can delegate work to specialised bots running on a PC through
**Codync Host**:

```text
Tablet (Wilson)  ── E2E WebSocket ──  PC (Codync Host)
      │                                   │
      ├── bot_delegate: start/status/cancel
      ├── bot_manage: create/update/group
      ├── durable run ledger (PREPARED → … → SUCCEEDED/FAILED/UNKNOWN)
      └── bot calls: device-mode voice conversation
```

What is already there:

- Create, update and group bots; groups are virtual rooms, not separate agents.
- Delegate a structured brief; check status; cancel one task or all work.
- One active run per bot, idempotent delegation ids, anti-flood cooldown.
- A durable run ledger that survives app restarts and never invents a result.
- Bot work sheet with progress and states; artifact cards with the producer.
- Voice calls from the bot menu (beta).

What is next: a unified bot board, approvals on the board, video calls and routines.
See [BOTS.md](docs/BOTS.md).

---

## One context, any device (planned)

Wilson starts as an Android tablet hub with a PC bot bridge. The goal is an
ecosystem where the same context follows the user across devices:

| Surface | Role | Status |
|---|---|---|
| Android tablet | Home hub: voice, devices, tasks, bots | Live / beta |
| PC (Codync Host) | Bot/workshop: research, specs, code, artifacts | Beta |
| Android phone | Remote: voice, approvals, notifications, control | Planned |
| iPhone / iPad | Remote: voice, approvals, notifications, control | Planned |
| Wear OS / Apple Watch | Glance: timers, reminders, approvals | Planned |
| Fitness bands | Health signals: sleep, steps, heart rate | Planned |
| Web dashboard | Control room: memory, devices, bots, audit | Planned |

The tablet remains the home hub. Phones and watches are explicit remotes; the PC is
the workshop; the web is the control room; bands are context signals. Health data is
read-only, consented and never used for medical advice.

See [ECOSYSTEM.md](docs/ECOSYSTEM.md).

---

## Depth by the numbers

| Dimension | Evidence |
|---|---|
| **Code** | 200k+ lines of Kotlin, 1,100+ Kotlin files, 8 main sections |
| **Tests** | 6,087 tests in the last local run, 0 failures, 3 skipped; 573 test-result XML files |
| **Agent** | 23 tool schemas, 19 exposed in chat, 5-round chat budget, tool policy and audit |
| **Memory** | 2 buckets (USER 1,375 / MEMORY 2,200 chars), evict-oldest, injection hygiene |
| **Devices** | 3 native protocols (Tuya, Tapo, Android TV) + Bluetooth audio |
| **Bots** | Durable run ledger, one-active-run, groups, delegation, voice calls |
| **Docs** | 200+ design, research, audit and decision documents |
| **Team** | 1 developer |

This is the point of the showcase: a single person built a system with the surface
area of a small product team — voice, agent, tools, devices, bots, PC bridge, UI,
tests and documentation — and kept the hard parts honest.

---

## Architecture

```mermaid
flowchart LR
    Mic[Microphone] --> Wake[Wake word]
    Wake --> STT[Vosk on-device STT]
    STT --> Fast[Deterministic fast path]
    Fast -->|handled| Exec[Tool executor]
    Fast -->|needs reasoning| LLM[LLM agent loop]
    LLM --> Tools[Tool registry / JSON Schema]
    Tools --> Exec
    Exec --> Devices[Tuya / Tapo / TV / Bluetooth]
    Exec --> Local[Timers / reminders / lists / memory]
    Exec --> UI[Compose wall-panel UI]
    LLM --> Memory[Memory + skills]
    Memory --> UI
    UI --> Host[Codync Host on PC]
    Host --> Bots[Bots / groups / artifacts / calls]
```

See [ARCHITECTURE.md](docs/ARCHITECTURE.md) for the voice pipeline, agent loop,
tool policy, memory model, bot lifecycle and PC bridge.

---

## Design migration

The main screen is moving to the new light widget system shown in the screenshots:
voice capsule, calendar, tasks, a five-widget stack (music, bots, energy, delivery,
artifact), weather and devices. The design-lab mockup is part of this repository:

- [design/mockup-home-final-2026-11-30.html](design/mockup-home-final-2026-11-30.html)
- [DESIGN.md](docs/DESIGN.md)

The migration is intentionally visible: Home, bots, artifacts and devices already
use the new system; the agent console and extensions are still dark. This is an
active prototype, not a finished release. Known design work is tracked in
[DESIGN.md](docs/DESIGN.md): 1920×1200 scaling, accent contrast, touch targets and
placeholder content.

---

## How it was built (solo)

Wilson is not a weekend wrapper. It was built through repeated loops:

1. **Specs and decisions.** Agent spec, context vision, device architecture, task
   tracker, memory model, safety rules.
2. **Tests first.** Pure-Kotlin unit tests, Robolectric, screenshot tests and
   test-result artifacts; 6,000+ tests at the last run.
3. **Real hardware.** A physical tablet, real lights, a Bluetooth speaker, a TV and a
   PC host — not only emulators.
4. **Adversarial reviews.** EGM reviewers for comprehension, design, structure,
   performance, implementation readiness and edge cases.
5. **Honest checkpoints.** Known gaps, failed paths and open questions are written
   down instead of hidden.

AI agents helped execute and review; the author owned the architecture, product
decisions, prompts, safety model and verification. That is the “solo” claim: one
person, a very large surface area, and a paper trail.

---

## Timeline

| Date | Milestone |
|---|---|
| 2026-09-29 | First surviving UI/device audits; the product direction is set |
| 2026-10-01 | Device platform architecture and open-source landscape |
| 2026-10-19 | Agent specification: tools, tasks, memory, safety |
| 2026-10-24 | Context Agent System vision |
| 2026-10-29/30 | MVP demo plan; cooking, tasks and device checkpoints |
| 2026-11-26 | Agent/bots audit; fast-assistant checkpoint |
| 2026-11-29/30 | Codync calls, group chats/swarm, call checkpoint |
| 2026-12-01 | Device-control review; calendar/reminders audit |
| 2026-12-03 | Voice production assessment; voice orchestration plans |
| 2026-12-05 | Grok research and application strategy |
| 2026-12-07 | Public showcase repository |

The full, source-linked timeline is in [TIMELINE.md](docs/TIMELINE.md).

---

## Collaboration

Wilson is a personal prototype with a production-sized ambition. I am looking for a
team or company that can turn it into a product — not for a large open-source
community.

**I am looking for:**

- A product team: Android/Kotlin, voice/ML, smart-home integrations, design.
- A smart-home vendor or platform with real devices and distribution.
- An AI lab or model provider that wants a real Android wall-panel testbed for
  low-latency voice agents, with a provider-agnostic agent core.

**What I can offer:**

- A working prototype and a documented architecture, not slideware.
- Real-hardware testing, reproducible failure cases and a 6,000+ test suite.
- A clear list of what is production-ready and what is still a stub.
- An honest case study: what worked, what broke, and why physical-world actions need
  approval gates.

The source is private and can be shared under NDA for a serious collaboration.
See [COLLABORATION.md](docs/COLLABORATION.md) and [GROK_BRIEF.md](docs/GROK_BRIEF.md).

---

## What is not in this repository

- No Wilson source code, secrets, keys or device credentials.
- No personal data, chat logs or database dumps.
- No claim that Grok is integrated today. Grok is a planned integration; Grok Build
  already appears in the ACP agent registry.
- No claim of production readiness. This is an active R&D prototype.

Screenshots come from a personal device; names and data are demo/sanitized where
needed. The product UI is Russian-first; the documentation, site and captions are in
English. The design mockup is a design artifact, not the product source.

---

## Documentation map

| Group | Documents |
|---|---|
| Product | [Overview](docs/PROJECT_OVERVIEW.md) · [Features](docs/FEATURES.md) · [Roadmap](docs/ROADMAP.md) · [Timeline](docs/TIMELINE.md) |
| Engineering | [Architecture](docs/ARCHITECTURE.md) · [Voice](docs/VOICE.md) · [LLM](docs/LLM.md) · [Bots](docs/BOTS.md) · [Devices](docs/DEVICES.md) · [Design](docs/DESIGN.md) |
| Ecosystem | [Cross-device plan](docs/ECOSYSTEM.md) · [Context Agent System](docs/CONTEXT_AGENT_SYSTEM.md) · [Training](docs/TRAINING.md) |
| Program | [Grok brief](docs/GROK_BRIEF.md) · [Grok facts and unknowns](docs/GROK_FIT.md) · [Demo script](docs/DEMO_SCRIPT.md) · [Collaboration](docs/COLLABORATION.md) · [FAQ](docs/FAQ.md) |
| Trust | [Security and privacy](docs/SECURITY_PRIVACY.md) · [Media inventory](docs/MEDIA.md) · [Publishing](docs/PUBLISH.md) · [Docs index](docs/INDEX.md) |

---

## License

**All rights reserved.** This repository contains presentation materials only.
No source code is included. No part may be reproduced, redistributed or used
commercially without written permission. See [LICENSE](LICENSE).

Wilson is an independent project and is **not affiliated with or endorsed by xAI,
Grok, Tuya, Tapo or any other vendor** mentioned here.

---

## Contact

- GitHub Discussions: open a thread with `[collaboration]` in the title.
- For security reports, see [SECURITY.md](SECURITY.md).
