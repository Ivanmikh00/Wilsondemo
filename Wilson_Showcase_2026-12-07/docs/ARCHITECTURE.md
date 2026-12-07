# Wilson — Architecture

Wilson is a single Android application with a local agent, a voice pipeline, a
device layer, a task engine and a bridge to bots running on a PC.

The source is private. This document describes the system at the level needed to
review the product and the engineering decisions.

---

## 1. High level

```mermaid
flowchart TB
    subgraph Tablet["Android tablet / wall panel"]
        Voice[Voice pipeline]
        Fast[Deterministic fast path]
        Agent[LLM agent loop]
        Tools[Tool registry]
        Policy[Tool policy + approvals]
        Memory[Memory + skills]
        Tasks[Task engine]
        UI[Compose UI]
        Store[(Room / DataStore)]
    end

    subgraph PC["PC — Codync Host"]
        Host[E2E WebSocket host]
        Bots[Bots / groups]
        Artifacts[Artifacts / reports]
    end

    Voice --> Fast
    Voice --> Agent
    Fast --> Policy
    Agent --> Policy
    Policy --> Tools
    Tools --> Store
    Tools --> Devices[Tuya / Tapo / TV / Bluetooth]
    Agent --> Memory
    Agent --> Tasks
    Tasks --> Store
    UI --> Voice
    UI --> Agent
    UI --> Devices
    UI --> Tasks
    UI <--> Host
    Host <--> Bots
    Bots --> Artifacts
```

---

## 2. Voice pipeline

```mermaid
flowchart LR
    Mic[AudioRecord] --> Arbiter[Mic arbiter]
    Arbiter --> Wake[Wake word]
    Wake --> STT[Vosk streaming STT]
    STT --> Normalize[Transcript normalizer]
    Normalize --> Fast[Fast path]
    Normalize --> Agent[Agent]
    Agent --> TTS[System TTS]
    TTS --> Echo[Echo gate / AEC]
    Echo --> Arbiter
```

Design decisions:

- **One microphone owner.** A foreground service owns the microphone; call,
  enrolment, dictation and wake modes are arbitrated. This avoids Android’s
  concurrent-capture failures.
- **Local wake and STT.** Vosk runs on-device; the primary audio path stays local,
  and cloud models receive text, not audio.
- **Barge-in.** Stop words interrupt TTS; an echo gate and AEC prevent the assistant
  from hearing itself.
- **Follow-up window.** After an answer, the user can continue without repeating the
  wake word.

Known limits: wake is STT-based (not a dedicated acoustic KWS yet); VAD and latency
measurements are next.

---

## 3. Agent loop

```mermaid
sequenceDiagram
    participant U as User
    participant A as Agent
    participant P as Tool policy
    participant T as Tool executor
    participant R as Result

    U->>A: request
    A->>A: classify / plan
    A->>P: propose tool call
    P->>P: allow / ask / deny
    P->>T: execute
    T->>R: actual result
    R->>A: tool result
    A->>U: honest answer
```

- **One engine, two profiles.** Chat and background tasks use the same agent engine
  with different budgets and surfaces.
- **Tool registry.** A single source of truth for tool schemas; the model chooses
  from a validated list.
- **Policy.** Safe actions run; sensitive actions ask; dangerous actions are
  restricted. Every call is audited.
- **Honesty.** The answer is built from the tool result. A failure is reported as a
  failure.
- **Budget.** Five rounds for chat, with soft targets and wind-down; background tasks
  have their own budget.

---

## 4. Tool surface

| Group | Examples | Notes |
|---|---|---|
| Home | device control, thermostat, scenes | Capability-aware; hidden devices excluded |
| Time | timers, reminders | Exact alarms; honest duplicate rejection |
| Lists | shopping list | Local, de-duplicated |
| Memory | store/forget facts | Owner approval; injection hygiene |
| Web | search, read page, feeds | Budgeted; source-aware |
| Reports | report parts, submit report | Board-only tools |
| Apps | open app and search | Direct command only; gated |
| Recipes | library, cook, adapt | Cooking mode |

23 schemas total; 19 exposed in chat.

---

## 5. Memory and skills

- **Two buckets.** USER (stable facts) and MEMORY (episodic/context) with fixed
  character budgets; oldest entries evicted.
- **Staged writes.** The agent proposes a fact; the owner approves or rejects.
- **Hygiene.** Instruction-like entries are rejected to reduce prompt injection.
- **Lessons.** Corrections become compact “rule + why” lessons.
- **Skills.** A skill store and UI exist; prompt injection is in progress.

---

## 6. Tasks and scheduling

```mermaid
flowchart LR
    Create[Create task] --> Schedule[Schedule]
    Schedule --> Alarm[AlarmManager]
    Schedule --> Worker[WorkManager]
    Alarm --> Worker
    Worker --> Agent[Agent loop]
    Agent --> Report[Report]
    Report --> Notify[Notify / archive]
```

- Tasks have statuses, schedules, budgets, approval modes and reports.
- Exact alarms and WorkManager are combined for reliability.
- A daily background budget prevents runaway work.
- Reports include sections, tables, charts, sources and “not verified” notes.

---

## 7. Devices

| Protocol | Scope | Mode |
|---|---|---|
| Tuya | Lights, sockets, some sensors | Local, cloud and SDK paths |
| Tapo | Sockets, energy | Local KLAP |
| Android TV | Remote v2 | Local network, mTLS |
| Bluetooth | Audio (A2DP) | Android routing |

The device model is capability-based: light, climate, outlet, TV, lock, sensor,
speaker. The same model feeds the UI, the fast path and the agent tools. Devices can
be hidden from the assistant; hidden devices are invisible to the parser, the model
and the tools.

---

## 8. Bots and the PC bridge

```mermaid
sequenceDiagram
    participant W as Wilson agent
    participant L as Durable ledger
    participant H as Codync Host
    participant B as Bot

    W->>L: PREPARED (delegation id)
    W->>H: startThread / send
    H-->>W: host task id
    W->>L: HOST_ACCEPTED
    B->>H: progress / result
    H-->>W: event
    W->>L: RUNNING → SUCCEEDED/FAILED/UNKNOWN
    W-->>W: notify the origin session
```

- **E2E WebSocket.** Tablet and PC communicate through an encrypted channel.
- **Bot lifecycle.** Create, update, delete, groups; models and permissions.
- **Delegation.** Structured brief; start/status/cancel; one active run per bot;
  idempotent ids; anti-flood cooldown.
- **Durable ledger.** Survives restarts; never invents a terminal state.
- **Artifacts.** Bots return reports/documents; the UI shows producer, format, size.
- **Calls.** Device-mode voice calls from the bot menu; video calls are planned.

---

## 9. Storage

- **Room** for messages, tasks, runs, tool audit, memory facts, timers.
- **DataStore** for settings and secrets (encrypted on device).
- **WorkManager + AlarmManager** for background work and exact timing.
- **Hilt** for dependency injection.
- **Compose** for UI.

---

## 10. Design decisions

1. **Local first, cloud by consent.** Voice stays local; cloud models get text.
2. **Deterministic before generative.** Common commands do not need an LLM.
3. **One tool registry.** The model, policy, executor and audit share one schema.
4. **Honesty over polish.** A failed action is reported; no fake success.
5. **Owner-approved memory.** No silent learning.
6. **Delegation, not a bigger chat.** Bots do long work and return artifacts.
7. **Solo but documented.** Specs, checkpoints, audits and tests are part of the
   product.

---

## 11. What is intentionally absent

- No full source code in this repository.
- No secrets, keys, database dumps or personal chat logs.
- No claim of production readiness.
- No claim that Grok is integrated today.
