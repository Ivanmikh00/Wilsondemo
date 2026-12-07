# Wilson — Project Overview

> A solo-built Context Agent System for the home.
> Voice-first on Android, with real devices, a tool-using agent, a fleet of bots,
> staged memory and an honest failure path.

---

## 1. The problem

Home assistants today sit at two extremes:

- **Cloud-first assistants** understand a lot, but they are slow, chat-centric and
  send far more context to the cloud than a home should.
- **Rule-based hubs** are fast and local, but they only automate devices. They do not
  plan, research, write, delegate or remember.

Neither extreme is trustworthy when an assistant changes something in the physical
world. A home agent must be fast for the common case, honest when something fails,
private by default, and explicit before dangerous actions.

Wilson is a prototype of that middle path.

---

## 2. The thesis

Wilson is built around five ideas:

1. **Local first for voice.** Wake word and speech recognition run on-device. The
   primary audio path stays local; cloud models receive text, not raw audio.
2. **Deterministic fast path.** Lights, scenes, timers, reminders and lists do not
   need an LLM round-trip.
3. **LLM for ambiguity, not for everything.** The agent handles planning, research
   and tool use; every tool result drives the answer.
4. **Trust is a product feature.** High-impact tools require confirmation, every
   call is audited, and a failed action becomes an honest “not available”.
5. **Delegation beats a single chat.** Bots on a PC can research, write, review code
   and return artifacts. The tablet is the remote; the PC is the workshop.

---

## 3. Who it is for

The first user is the author’s own family. Wilson runs on a tablet in the home:
kitchen, living room, wall. The long-term product is a **family Context Agent
System** that knows people, home and time — with privacy and consent built in.

Primary scenarios:

- “Dim the kitchen light to 40%.”
- “Set a timer for the pasta.”
- “Remind me to water the flowers at 19:00.”
- “What is new on the dashboard?”
- “Research this market and bring me a report.”
- “Prepare a course on this topic and study it with me.” *(planned)*
- “When I leave, watch the home and tell me if something is wrong.” *(planned)*

---

## 4. What Wilson is

Wilson is a single Android application with several layers:

| Layer | Responsibility |
|---|---|
| **Voice** | Wake word, Vosk STT, TTS, barge-in, follow-up |
| **Fast path** | Deterministic commands for lights, scenes, timers, reminders, lists |
| **Agent** | OpenAI-compatible LLM, native tool calling, 23 schemas, 5-round budget |
| **Tools** | Devices, timers, reminders, memory, web, recipes, reports, apps |
| **Memory** | USER/MEMORY buckets, evict-oldest, injection hygiene, owner approval |
| **Devices** | Tuya, Tapo, Android TV, Bluetooth audio; capability model |
| **Bots** | Codync Host on PC: create/update/groups, delegate/status/cancel |
| **Tasks** | Agent task board, schedules, background worker, reports |
| **UI** | Eight sections; new light Home design; dark surfaces mid-migration |
| **PC bridge** | E2E WebSocket: sessions, bots, groups, artifacts, calls |

---

## 5. What makes it different

### 5.1. Honest actions

The agent is not allowed to claim success without a tool result. If a device is
offline, the answer says so. If the model cannot compose a final answer, the screen
says “could not compose an answer” instead of inventing one. This is tested and
visible in the UI.

### 5.2. Staged memory

New facts are proposals, not silent writes. The owner approves or rejects them.
Memory is bounded, evicts the oldest entries, and checks for prompt-injection
patterns.

### 5.3. Physical-world safety

Tools carry risk tiers and a policy: safe actions run, sensitive actions ask,
dangerous actions are restricted. Every call is written to an audit table. Devices
can be hidden from the agent entirely.

### 5.4. Bots as a second brain

The local agent can delegate to specialised bots on a PC. A durable run ledger
tracks PREPARED → HOST_ACCEPTED → RUNNING → SUCCEEDED/FAILED/UNKNOWN, survives app
restarts, enforces one active run per bot and never invents a result.

### 5.5. A real wall-panel UI

The new Home is a life dashboard: voice, calendar, tasks, bots, artifacts, energy,
delivery, weather and devices. It is designed to be read from across the room, not
from a phone in your hand.

---

## 6. What is live, in progress, planned

| Stage | What it means |
|---|---|
| **Live** | Implemented in the prototype and covered by tests or real-device use |
| **Beta** | Works, but depends on hardware, host or provider |
| **In progress** | Active migration/hardening; not finished |
| **Planned** | Designed or specified; not shipped |

Highlights:

- **Live:** fast path, memory approval, tasks, device control, bot delegation,
  durable run ledger, new Home design.
- **Beta:** voice pipeline, bot voice calls, Tuya/Tapo/TV/Bluetooth integrations.
- **In progress:** light design migration, acoustic wake word, skills in prompt,
  proactive scheduler, bot board, release engineering.
- **Planned:** training/education, full CAS, family roles, Home Assistant/Matter,
  Grok API/Voice integration and a public eval.

See [FEATURES.md](FEATURES.md) for the detailed matrix.

---

## 7. Scope map

| Area | Now | Next | Vision |
|---|---|---|---|
| Voice | Vosk STT, TTS, barge-in | Acoustic KWS, VAD, latency metrics | Fully local dialogue |
| Agent | 23 tools, 5-round loop | Skills injection, eval | Context-aware planner |
| Home | Tuya/Tapo/TV/Bluetooth | HA/Matter, generic HTTP | Whole-home context |
| Bots | Delegation, groups, calls | Board, video calls, routines | Bot workforce |
| Tasks | Agent board, reports | Bot board, cross-device | Personal operations |
| Learning | — | Course pipeline | Study with the agent |
| CAS | Memory/proactivity foundations | Family profiles, presence | Full life assistant |
| Platforms | Android tablet + PC bridge | Android phone, iOS, watches | Any-device ecosystem |
| Health | — | Health Connect / HealthKit | Health-aware context |

---

## 8. Platforms and the ecosystem goal

The long-term goal is **one context, any device**:

- the **Android tablet** is the home hub;
- the **PC** is the bot/workshop;
- an **Android phone** and **iPhone/iPad** are remotes and context sensors;
- **Wear OS / Apple Watch** are glance surfaces for timers, reminders and approvals;
- **fitness bands** provide read-only health signals;
- a **web dashboard** manages memory, devices, bots and audit.

Only the tablet and the PC bridge exist today. iOS, phones, watches, health
integrations and the web dashboard are **planned**. They require identity, per-device
permissions and sync — prerequisites, not afterthoughts.

See [ECOSYSTEM.md](ECOSYSTEM.md).

---

## 9. Non-goals (for now)

- No money transfers or payments.
- No medical advice or diagnoses.
- No cameras in bedrooms or children’s rooms.
- No silent learning about family members.
- No claim of production readiness.

---

## 10. Status

Wilson is an **active R&D prototype**. The source is private. This repository is a
presentation of the product, the engineering and the ideas. The design migration is
visible: Home, bots, artifacts and devices use the new light system; the agent
console and extensions still use the previous dark theme.

The goal of this showcase is not to look finished. The goal is to show **depth**:
a large, coherent system built by one developer, with real hardware, real tests and
a clear map of what is still missing.
