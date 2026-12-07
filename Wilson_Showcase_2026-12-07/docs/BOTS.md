# Wilson — Bots and the PC Bridge

Wilson’s local agent can delegate work to specialised bots running on a PC through
**Codync Host**. The tablet is the remote; the PC is the workshop.

---

## 1. Why bots

A wall-panel agent should not do everything in one chat turn. Some work is long,
multi-step and artifact-shaped:

- market and competitor research;
- technical specifications;
- code review;
- price analysis;
- course material and lesson plans *(planned)*;
- web research, purchases and bookings *(planned)*.

Bots are long-running workers with their own models, skills, connectors and working
directories. Wilson’s agent delegates a structured brief and reports back.

---

## 2. What exists today

| Capability | Behaviour | Status |
|---|---|---|
| Host connection | E2E WebSocket between tablet and PC | Beta |
| Bot lifecycle | Create, update, delete | Beta |
| Groups | Virtual rooms with members; no nested groups | Beta |
| Delegation | Start/status/cancel with a structured brief | Beta |
| Durable ledger | PREPARED → HOST_ACCEPTED → RUNNING → SUCCEEDED/FAILED/UNKNOWN | Live |
| One active run | One slot per bot; no mixed results | Live |
| Idempotency | Delegation ids; retries do not start a second task | Live |
| Anti-flood | Cooldown between delegations to the same bot | Live |
| Artifacts | Bot-produced reports/documents shown as cards | Beta |
| Bot work sheet | Progress, states and current work | Beta |
| Voice calls | Device-mode call from the bot menu | Beta |

The durable ledger is the important part: a host can be slow, a network can drop, an
app can restart. Wilson records what it *knows*: prepared, accepted with a host task
id, running, or unknown. It never turns “maybe” into “done”.

### 2.1. Bot data model

| Field | Meaning |
|---|---|
| `id`, `name` | Identity and display name; `@handle` is derived from the name |
| `kind` | `agent` or `group` |
| `description` | Role text and system prompt |
| `backend` | Host engine: OpenCode, Antigravity, Claude, Codex, Cursor, Grok Build, etc. |
| `model` | Exact model id accepted by the host |
| `cwd` | Working directory on the PC |
| `permission` | `ask` or `auto` |
| `skills`, `connectors` | Reusable procedures and MCP tools |
| `maxAgents` | Concurrent subagents |
| `fallbacks` | Fallback model chain |
| `notify` | Notify on completion |
| `status` | Idle / working / needs input |
| `members` | For a group: member ids; no nested groups |

### 2.2. Host RPC surface

| Area | Calls |
|---|---|
| Connection | `hello`, pairing, revision cursor, reconnect |
| Bots | snapshot, `createBot`, `updateBot`, `deleteBot` |
| Work | `startThread`, `send`, `stopWork`, `stopBot` |
| Chat | `send`, `history`, `newSession`, permission decisions |
| Extensions | installed connectors, skills, credentials |
| Calls | `startCall`, `callTool`, `callLines`, `callEntries`, `endCall` |

The tablet does not execute bot work; it sends a brief and tracks the host.

### 2.3. Ledger states

| State | Meaning |
|---|---|
| `PREPARED` | Local intent recorded before the RPC |
| `QUEUED` | Accepted locally, waiting for the host |
| `HOST_ACCEPTED` | Host returned a task id |
| `RUNNING` | Work in progress |
| `NEEDS_INPUT` | Bot is waiting for the owner |
| `SUCCEEDED` / `FAILED` / `CANCELED` | Proven terminal states |
| `UNKNOWN` | The outcome cannot be proven; it is not a success |

Transitions are monotonic: the first terminal event wins; a stale event cannot turn a
terminal state back into “running”.

---

## 3. Delegation flow

```mermaid
sequenceDiagram
    participant U as User
    participant A as Wilson agent
    participant L as Ledger
    participant H as Codync Host
    participant B as Bot

    U->>A: "Research this market"
    A->>L: PREPARED
    A->>H: startThread(brief)
    H-->>A: host task id
    A->>L: HOST_ACCEPTED
    B->>H: progress
    H-->>A: event
    A->>L: RUNNING
    B->>H: artifact + result
    H-->>A: completion
    A->>L: SUCCEEDED / FAILED / UNKNOWN
    A-->>U: notify the origin session
```

Safety rules:

- Delegation is opt-in; without owner consent, the task is not sent.
- One active run per bot.
- A repeated delegation id is rejected, not sent twice.
- A failed send is a FAILED, not a “maybe”.
- A host without task ids produces an UNKNOWN, not a fake success.
- Group composition is all-or-nothing; unknown members reject the whole group.

### 3.1. Failure modes

| Failure | Behaviour |
|---|---|
| Host offline | Honest refusal; no task is sent |
| `startThread` ambiguous | UNKNOWN; no retry that could start a second task |
| Host without task ids | ACCEPTED without an id; completion is unproven |
| Duplicate delegation | Rejected with the existing run id |
| Second task for a busy bot | Rejected; status/cancel offered |
| Bot not found | Rejected with the available names |
| Group has an unknown member | Whole group rejected |
| App restart | Ledger restores PREPARED/ACCEPTED/RUNNING; TTL frees stale slots |
| Notification delivery | Marked once; the origin session is preserved |

---

## 4. Bot management

The local agent can create, update and group bots through tools, and the owner can
do the same in the UI.

- **Create:** name, role/system prompt, backend, model, skills, connectors.
- **Update:** patch semantics; only provided fields change.
- **Group:** a virtual room with a list of existing single agents.
- **Permissions:** ask/auto modes; model validation against the host’s model list.
- **Workspace:** working directory, git repo flag, fallbacks, notifications.

The same operations exist in the UI, so the owner is not dependent on the model.

---

## 5. Artifacts

Bots return deliverables, not just chat text:

- research reports (PDF/HTML/Markdown);
- technical specifications (DOCX);
- code reviews (Markdown);
- price analyses (XLSX);
- charts and tables;
- links to source material.

The artifact card shows the producer, format and size, so the owner can see **which
bot did what**. This is the foundation for the training/education pipeline: a course
is an artifact family, produced by a team of bots.

### 5.1. UI surfaces

| Surface | What it shows |
|---|---|
| Bots widget on Home | Active bots, statuses, progress, “all bots” |
| Agent roster | Bot/group list, unread/waiting, create/group |
| Bot work sheet | Steps, current work, waiting state |
| Artifact card | Producer, format, size, open/download |
| Bot menu | Open chat, call, settings, permissions |
| Call capsule | Mute, interrupt, end, transcript |

### 5.2. Metrics to measure

| Metric | Why |
|---|---|
| Delegation success rate | Host reliability |
| Time to host task id | Feedback latency |
| Time to artifact | User expectation |
| UNKNOWN rate | Contract quality |
| Duplicate prevention | Cost and safety |
| Artifact open rate | Whether the result is useful |

---

## 6. What is next

| Feature | Why |
|---|---|
| Unified bot board | See all bot work, not only one bot’s sheet |
| Approvals on the board | Human-in-the-loop at the work level |
| Video calls | Bots in a call, not only voice |
| Routines | Scheduled/web/purchase/booking work |
| Course pipeline | Research → structure → lessons → video |
| Bot-to-bot handoff | Research bot → writer bot → reviewer bot |

---

## 7. Current limits

- A text-requested call needs a pending-confirmation path; the bot menu works.
- A unified board is not shipped; the work sheet is per bot.
- Video calls are not implemented.
- Routines, purchases and bookings are planned, not shipped.
- The host is a PC; there is no cloud-hosted bot runtime yet.

---

## 8. Why this matters

Most “agent” demos stop at a chat answer. Wilson’s bot layer shows the next step:
**delegation with evidence**. The agent does not pretend to do long work in one
turn; it hands a brief to a worker, tracks the run, and brings back an artifact.
That is the difference between a chat assistant and a personal operations system.
