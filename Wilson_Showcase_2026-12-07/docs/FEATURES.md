# Wilson — Feature Matrix

Status legend: **Live** (implemented, tested or used on device) · **Beta** (works but
environment-dependent) · **In progress** (active migration/hardening) · **Planned**
(specified, not shipped).

The source is private; this matrix describes behaviour, not code paths.

---

## 1. Voice

| Feature | Behaviour | Status |
|---|---|---|
| Wake word | Listens for the Russian pronunciation variants of “Wilson”; follow-up window | Beta |
| Speech recognition | Vosk small-ru, streaming, on-device, single microphone owner | Beta |
| TTS | System Russian voice, short spoken replies | Beta |
| Barge-in | Stop words interrupt speech; echo gate and AEC | Beta |
| Speaker identification | Local Vosk speaker embeddings; identification, not authentication | Beta |
| Voice calls with bots | Device-mode call from the bot menu; transcript and controls | Beta |
| Acoustic wake word / VAD | Dedicated KWS and VAD are next; current wake is STT-based | Planned |

---

## 2. Fast path

| Feature | Behaviour | Status |
|---|---|---|
| Lights | On/off, brightness, colour, colour temperature | Live |
| Scenes | One phrase activates a scene; user scenes supported | Live |
| Timers | Named timers, multiple at once, pause/stop/+1 min | Live |
| Reminders | Time or time-of-day, recurrence, duplicate rejection | Live |
| Shopping list | Add, view, clear, de-duplicate | Live |
| Calculator | Safe expression parser, no eval | Live |
| App launch | Only direct commands; gated allow-list | Live |
| Hidden devices | Hidden devices are invisible to parser, agent and tools | Live |

---

## 3. Agent and tools

| Feature | Behaviour | Status |
|---|---|---|
| LLM provider | OpenAI-compatible chat completions; GLM/DeepSeek today | Live |
| Tool calling | Native function calling, JSON schemas, validated execution | Live |
| Tool surface | 23 schemas; 19 exposed in chat; board-only tools in background | Live |
| Loop budget | 5 rounds for chat; soft target and wind-down | Live |
| Honest results | Tool result drives the answer; failures are surfaced | Live |
| Confirmations | Safe → run; sensitive → ask; dangerous → restricted | Live |
| Audit | Every tool call is recorded with status | Live |
| Web search / read page | Search budget, page reader, source-aware answers | Beta |
| Feeds | Hacker News, GitHub releases, RSS digest | Beta |
| Reports | Structured sections, tables, charts, export | Beta |
| Skills | Store + UI; prompt injection is next | In progress |

---

## 4. Memory and learning

| Feature | Behaviour | Status |
|---|---|---|
| Two buckets | USER 1,375 / MEMORY 2,200 characters | Live |
| Eviction | Oldest entries evicted when full | Live |
| Owner approval | New facts are staged; approve/reject | Live |
| Injection hygiene | Rejects instruction-like memory entries | Live |
| Lessons | Corrections become compact rule + why lessons | Beta |
| Family profiles | Per-person context and roles | Planned |

---

## 5. Tasks and planning

| Feature | Behaviour | Status |
|---|---|---|
| Agent board | Scheduled/running/done/failed/paused, report per task | Beta |
| Background worker | WorkManager, daily budget, retries, interruption handling | Beta |
| Approvals | Task can ask the owner and wait for an answer | Beta |
| Reports | Sections, tables, charts, sources, “not verified” | Beta |
| Bot work sheet | Bot progress and states in a sheet | Beta |
| Unified bot board | One board for bot work, approvals and artifacts | Planned |
| Learning tasks | Course/lesson pipeline through bots | Planned |

---

## 6. Devices

| Feature | Behaviour | Status |
|---|---|---|
| Tuya | Local protocol, cloud OpenAPI, Thing SDK; lights, sockets | Beta |
| Tapo | Local KLAP v1/v2, discovery, energy read | Beta |
| Android TV | Remote Protocol v2, pairing, buttons, apps, volume | Beta |
| Bluetooth audio | A2DP discovery, routing, media controls | Beta |
| Capability model | Light, climate, outlet, TV, lock, sensor, speaker | Beta |
| Scenes | Whole-home and per-room scenes | Live |
| Energy report | Honest report from actual device states | Beta |
| Home Assistant / Matter | Broader coverage | Planned |
| Generic HTTP device | WLED, Tasmota, ESPHome, Shelly | Planned |

---

## 7. Bots and PC bridge

| Feature | Behaviour | Status |
|---|---|---|
| Codync Host | E2E WebSocket between tablet and PC | Beta |
| Bot lifecycle | Create, update, delete, groups | Beta |
| Delegation | Start/status/cancel with a structured brief | Beta |
| Durable ledger | PREPARED → HOST_ACCEPTED → RUNNING → terminal/UNKNOWN | Live |
| One active run | One slot per bot; idempotent delegation ids | Live |
| Anti-flood | Cooldown between delegations to the same bot | Live |
| Groups | Virtual rooms; members; no nested groups | Beta |
| Artifacts | Bot-produced documents shown as artifact cards | Beta |
| Voice calls | Device-mode call from the bot menu | Beta |
| Video calls | Bots in video calls | Planned |
| Routines | Scheduled/web/purchase/booking routines | Planned |

---

## 8. UI and design

| Feature | Behaviour | Status |
|---|---|---|
| New Home | Voice capsule, calendar, tasks, widget stack, weather, devices | In progress |
| Widgets | Music, bots, energy, delivery, artifact | In progress |
| Devices | Rooms, device cards, control panel | Live |
| Calendar | Month grid, day details, add event | Live |
| Chat / agent | Tool steps, honest answers, retry | Live |
| Tasks | Board, reports, archive | Beta |
| Cooking | Recipes, steps, timers | Beta |
| Settings | Memory, skills, exposure, diagnostics | Beta |
| Extensions | ACP agents, MCP connectors, skills | In progress |
| Dark surfaces | Agent console and extensions still use the previous theme | In progress |

---

## 9. Quality and evidence

| Metric | Value |
|---|---|
| Kotlin | 200k+ lines, 1,100+ Kotlin files |
| Tests | 6,087 tests in the last local run; 0 failures, 3 skipped |
| Test result files | 573 XML files |
| Main sections | 8 |
| Tool schemas | 23 (19 in chat) |
| Device protocols | Tuya, Tapo, Android TV + Bluetooth |
| Design/research docs | 200+ |
| Team | 1 developer |

**Honest caveats:** there is no CI yet; the last full run is local; some paths are
hardware-dependent; the design migration is not finished; release hardening (R8,
ABI splits, signing) is planned.

---

## 10. Platforms, health and ecosystem

| Feature | Behaviour | Status |
|---|---|---|
| Android tablet hub | Voice, devices, tasks, bots, wall panel | Live / beta |
| PC bridge | Codync Host, bots, artifacts, calls | Beta |
| Android phone companion | Voice, approvals, notifications, device control | Planned |
| iOS client | Native SwiftUI client; shared protocol | Planned |
| Wear OS | Timers, reminders, approvals, quick commands | Planned |
| Apple Watch | Timers, reminders, approvals, quick commands | Planned |
| Health Connect | Read-only steps, sleep, heart rate, workouts | Planned |
| HealthKit | Read-only steps, sleep, heart rate, workouts | Planned |
| Fitness bands | Health data via Health Connect/HealthKit or vendor SDK | Planned |
| Web dashboard | Memory, devices, bots, family, audit | Planned |
| Cross-device identity/sync | One account, per-device permissions, conflict handling | Planned |
| Any-device control | The right surface for the right task | Vision |

The tablet remains the home hub. Phones and watches are remotes and context sensors;
the PC is the workshop; the web is the control room.

See [ECOSYSTEM.md](ECOSYSTEM.md).

---

## 11. Known gaps

- Acoustic wake word and VAD are not shipped; wake is STT-based.
- Skills exist but are not yet injected into the agent prompt.
- Heartbeat and morning briefing logic exists; scheduling is not wired.
- Bot work is shown in a sheet; a unified board is next.
- A call requested by text needs a pending-confirmation path; the bot menu works.
- Home Assistant and Matter are not implemented.
- No public release build, CI or signed APK yet.
- Some design-lab screens use fixed 1920×1200 scaling; smaller tablets need reflow.
