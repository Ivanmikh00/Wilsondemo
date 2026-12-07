# Wilson — Context Agent System (CAS)

The long-term vision is a **personal assistant for the family** that knows people,
home and time — and acts with consent.

This document describes the vision. It is not a claim that everything is shipped.

---

## 1. One sentence

> A family assistant that knows each person’s context and the state of the home,
> helps across daily life, and treats data with care.

---

## 2. Three pillars of context

### People

- Who is speaking, who is at home, who is away.
- Each person has preferences, reminders, routines and boundaries.
- Memory about people is built only from approved facts.
- Roles: owner, adult, child, guest *(planned)*.

### Home

- Rooms, devices, scenes, climate, energy, security.
- “Turn on the light here” depends on where the tablet is.
- The tablet moves; presence is not the same as device location.
- Hidden devices are invisible to the assistant.

### Time and work

- Timers, reminders, tasks, shopping lists, cooking.
- Background tasks with reports.
- Bots doing long work and returning artifacts.
- Learning and training *(planned)*.

---

## 3. Proactivity

The goal is not a notification firehose. The goal is **calm, relevant help**:

- morning briefing: weather, plan, energy, pending items;
- “you left the home” checks: doors, lights, devices;
- purchase cycles: replenishment reminders;
- email/repo/news digests;
- routines: “when I say movie night, dim the lights and turn on the TV”;
- suggestions from repeated behaviour, always owner-approved.

What exists now: the logic and data for briefing/heartbeat/energy; some UI cards;
memory and routines foundations. What is missing: the scheduler, presence signals,
family profiles and the full proactivity policy.

---

## 4. Presence and family context

The tablet is mobile, so “where is the user?” cannot be inferred from the device
alone. The vision uses multiple signals:

- phone location or home Wi-Fi;
- home sensors;
- calendar;
- explicit check-ins;
- voice identity (identification, not authentication).

Family context is scoped: a child does not see adult reminders; a guest does not see
private devices; the owner can audit and revoke.

Status: **planned**. The current prototype has one owner and a family-oriented
memory model, but not full multi-user roles.

---

## 4.1. One context, any device

The assistant should not be trapped on one tablet. The long-term ecosystem:

| Surface | Role |
|---|---|
| Android tablet | Home hub: voice, devices, tasks, bots |
| Android / iOS phone | Remote: voice, approvals, notifications, control |
| Wear OS / Apple Watch | Glance: timers, reminders, approvals |
| Fitness band | Context signal: sleep, steps, heart rate, workouts |
| PC | Bot/workshop: research, specs, code, artifacts |
| Web | Control room: memory, devices, bots, family, audit |

The tablet remains the home hub. Phones and watches are explicit remotes; they do not
own the home microphone. Health data is read-only, consented and never used for
medical advice.

Status: **planned**. See [ECOSYSTEM.md](ECOSYSTEM.md).

---

## 5. External actions

The vision includes purchases, bookings and deliveries. These are deliberately
later:

- they require platform APIs and legal review;
- they are irreversible or high-impact;
- they need explicit confirmation and a spending policy;
- they must never be silent.

Current status: **not shipped**. No payments or bookings.

---

## 6. Privacy model

- Voice processing stays on-device.
- Cloud models receive text, not raw audio, and only when needed.
- Memory writes require owner approval.
- Devices can be hidden.
- External text is treated as data, not instructions.
- Every tool call is audited.
- No cameras in bedrooms or children’s rooms.

---

## 7. Phases

| Phase | Scope | Status |
|---|---|---|
| 1. One home | Voice, devices, tasks, bots, memory | Mostly live/beta |
| 2. Family | Profiles, roles, presence, proactivity | Planned |
| 3. External world | Purchases, bookings, deliveries | Long-term |

The order is deliberate: trust and context first, transactions later.

---

## 8. What would make it real

- Presence signals that are reliable and privacy-preserving.
- A proactive policy the owner can inspect and tune.
- Family roles with real boundaries.
- A memory model that is useful without being creepy.
- A clear audit trail for every action.
- A product team to turn the prototype into a supported product.

This is the “depth” of Wilson: not one feature, but a coherent system of context,
action, memory and consent.
