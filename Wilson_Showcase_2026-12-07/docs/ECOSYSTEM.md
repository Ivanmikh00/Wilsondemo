# Wilson — Ecosystem and Cross-Device Plan

The goal is bigger than one tablet: **one context, any device**.

Wilson starts as an Android wall-panel hub. The long-term product is an ecosystem
where the same assistant, memory and context follow the user across a tablet, phone,
watch, PC and web — with the right permissions on each surface.

This document is a plan, not a shipped feature. Only the Android tablet and the PC
bridge exist today.

---

## 1. One context, many surfaces

| Surface | Role | Status |
|---|---|---|
| **Android tablet** | Home hub: voice, devices, tasks, bots, wall panel | Live / beta |
| **PC (Codync Host)** | Bot/compute host: research, specs, code review, artifacts | Beta |
| **Android phone** | Remote: voice, approvals, notifications, device control | Planned |
| **iPhone / iPad** | Remote: voice, approvals, notifications, device control | Planned |
| **Wear OS** | Glance: timers, reminders, approvals, quick commands | Planned |
| **Apple Watch** | Glance: timers, reminders, approvals, quick commands | Planned |
| **Fitness bands** | Health signals: steps, sleep, heart rate, workouts | Planned |
| **Web dashboard** | Management: memory, devices, bots, family, audit | Planned |

The tablet remains the **home hub** because it has the microphone, screen and local
device network. Phones and watches are **remotes and context sensors**, not
replacements for the hub.

---

## 2. Architecture

```mermaid
flowchart TB
    subgraph Home["Home"]
        Tablet[Android tablet hub]
        Devices[Lights / TV / speaker / sensors]
    end

    subgraph Personal["Personal devices"]
        Phone[Android / iOS phone]
        Watch[Wear OS / Apple Watch]
        Band[Fitness band]
    end

    subgraph Compute["Compute"]
        PC[PC — Codync Host]
        Cloud[Optional cloud model]
    end

    subgraph Control["Management"]
        Web[Web dashboard]
    end

    Tablet <--> Devices
    Tablet <--> PC
    Phone <--> Tablet
    Watch <--> Phone
    Band <--> Phone
    Phone <--> Cloud
    Tablet <--> Cloud
    Web <--> Tablet
```

Design rules:

- **Hub-and-spoke, not a mesh of microphones.** The tablet owns the home microphone;
  phones/watches are explicit remotes.
- **One identity, per-device permissions.** A watch may approve a timer but not unlock
  a door.
- **Local first.** Device control and voice stay on the local network where possible.
- **Conflict handling.** Memory and task updates need timestamps and a single owner
  decision; offline edits are merged, not silently overwritten.
- **Opt-in sync.** Health and presence data are explicit, scoped and revocable.

---

## 3. Health and wearables

Planned integrations:

| Source | Data | Platform | Mode |
|---|---|---|---|
| Health Connect | Steps, sleep, heart rate, workouts | Android | Read-only |
| HealthKit | Steps, sleep, heart rate, workouts | iOS | Read-only |
| Vendor apps | Band/watch sync to Health Connect/HealthKit | Android/iOS | Via platform |
| BLE vendor SDKs | Device-specific data | Per vendor | Only where allowed |

Rules:

- **Read-only health data.** Wilson does not diagnose, prescribe or give medical
  advice. It can remind, summarize and correlate with routines.
- **Consent per data type.** The user chooses what to share and can revoke it.
- **No silent health profiling.** Insights are suggestions, not conclusions.
- **No medical claims.** A doctor-facing feature would need a separate review.

Scenarios:

- “You slept badly; keep the morning briefing short.”
- “You walked 8k steps; the evening walk reminder is already satisfied.”
- “Your workout is at 19:00; dim the lights and set a recovery reminder.”
- “Your band has not synced for two days; want to reconnect?”

All of these are **planned**, not shipped.

---

## 4. Cross-device scenarios

| Scenario | Surface | Status |
|---|---|---|
| “Dim the kitchen light” at home | Tablet | Live |
| Approve a bot artifact while away | Phone | Planned |
| See a timer on the wrist | Watch | Planned |
| Ask for a briefing from the phone | Phone | Planned |
| Hand a research task to the PC | Tablet → PC | Beta |
| Review family memory on the web | Web | Planned |
| “I left home” → home check | Phone + tablet | Planned |
| Health-aware morning briefing | Band + tablet | Planned |

---

## 5. Identity, sync and privacy

The ecosystem needs a real identity model:

- one account per household;
- roles: owner, adult, child, guest;
- device pairing and revocation;
- per-device permissions;
- encrypted transport;
- audit of sensitive actions;
- data export and deletion.

This is **not implemented** beyond the current single-owner prototype. It is a
prerequisite for phones, watches and a web dashboard, not an afterthought.

---

## 6. Roadmap

| Step | Scope | Status |
|---|---|---|
| 1 | Android tablet hub and PC bridge | Live/beta |
| 2 | Android phone companion (voice, approvals, devices) | Planned |
| 3 | iOS client (native SwiftUI; shared protocol) | Planned |
| 4 | Wear OS / Apple Watch glance and approvals | Planned |
| 5 | Health Connect / HealthKit read-only | Planned |
| 6 | Web dashboard (memory, devices, bots, audit) | Planned |
| 7 | Family roles, presence, cross-device sync | Planned |
| 8 | Any-device control with per-device permissions | Vision |

No dates are promised. The order is driven by trust and context, not by platform
count.

---

## 7. Dependencies and risks

| Risk | Why it matters | Mitigation |
|---|---|---|
| iOS is a separate native client | Kotlin/Compose does not run on iOS | SwiftUI client + shared protocol, not a port |
| Health permissions | Sensitive data, platform review | Read-only, consent, no medical claims |
| Vendor SDKs | Bands/watches vary | Prefer Health Connect/HealthKit; BLE only where allowed |
| Sync conflicts | Multiple devices edit memory/tasks | Single-owner rules, timestamps, audit |
| Identity/auth | Multi-user security | Build before adding surfaces |
| App Store review | Health/voice apps get scrutiny | Clear privacy policy, minimal permissions |
| Cost | Cloud voice/models on many surfaces | Local fallback, per-device quotas |

---

## 8. What this means for the product

Wilson is not trying to be “an app on every platform”. The goal is a **single
context** that is available wherever the user is:

- the tablet is the home brain;
- the phone is the remote;
- the watch is the glance;
- the PC is the workshop;
- the web is the control room;
- the band is a context signal.

That is the ecosystem: one assistant, many surfaces, explicit permissions.
