# Wilson — Roadmap

No dates are promised. The order is deliberate: trust and context first, scale later.

---

## Phase 0 — Core prototype (mostly done)

- Voice pipeline: wake, Vosk STT, TTS, barge-in.
- Deterministic fast path: lights, scenes, timers, reminders, lists.
- Agent with tool calling, approvals and audit.
- Memory with owner approval.
- Device control: Tuya, Tapo, Android TV, Bluetooth.
- Task board with background worker and reports.
- Bots: delegation, groups, durable ledger, voice calls.
- New light Home design.

Status: **live/beta**, with known gaps.

---

## Phase 1 — Harden and finish the migration (now)

- Complete the light design migration (agent console, extensions, tasks).
- Acoustic wake word, VAD, latency and false-wake measurements.
- Inject skills into the agent prompt.
- Wire the proactive scheduler (heartbeat, morning briefing).
- Unified bot board with approvals.
- Pending-confirmation path for text-requested calls.
- Release engineering: CI, R8, ABI splits, baseline profile, signing.
- Public 100-case Russian/English tool-calling eval.

Status: **in progress**.

---

## Phase 2 — Context and learning (next)

- Family profiles and roles (owner/adult/child/guest).
- Presence signals and “user left home” checks.
- Routines and proactive suggestions with owner approval.
- Training section: course schema, research → curriculum → lessons, study sessions.
- PC bridge project work for learning.
- Grok API/Voice as an optional cloud brain and voice layer.
- Home Assistant and Matter adapters.
- Generic HTTP device (WLED, Tasmota, ESPHome, Shelly).

Status: **planned**.

---

## Phase 2b — Cross-device ecosystem (next)

- Android phone companion: voice, approvals, notifications, device control.
- iOS client: native SwiftUI, shared protocol.
- Wear OS / Apple Watch: timers, reminders, approvals, quick commands.
- Health Connect / HealthKit: read-only steps, sleep, heart rate, workouts.
- Fitness bands: via platform health stores or vendor SDKs.
- Web dashboard: memory, devices, bots, family, audit.
- Identity, pairing, per-device permissions and sync conflicts.

Status: **planned**. Depends on identity and sync, not only on UI work.
See [ECOSYSTEM.md](ECOSYSTEM.md).

---

## Phase 3 — Full CAS and ecosystem (vision)

- Full family context across people, home and time.
- Purchase cycles, email/repo/news digests.
- Home monitoring and reminders when the user is away.
- Bot video calls and routines.
- External actions with strict consent and spending policy.
- Multi-user privacy and audit.
- Any-device control: the right surface for the right task.

Status: **vision**.

---

## Success criteria

| Area | Criterion |
|---|---|
| Voice | False-wake and latency measured on real hardware; local fallback works |
| Agent | Tool-call success and honest failure measured on a 100-case eval |
| Bots | Every delegated run has a provable terminal state |
| Design | New Home readable at 1280×800 and 1920×1200; contrast/focus pass |
| Release | Signed build, CI green, no secrets, reproducible |
| Learning | A course can be generated, studied and reviewed end-to-end |
| Ecosystem | One account, pairing, per-device permissions; iOS/phone/watch/web prototypes |
| Health | Read-only Health Connect/HealthKit with consent and no medical claims |

---

## Dependencies and risks

| Dependency / risk | Why it matters | Mitigation |
|---|---|---|
| Identity, pairing, per-device permissions | Multi-device without this is unsafe | Build before phones/watches/web |
| Sync conflicts | Memory/tasks can diverge across devices | Single-owner rules, timestamps, audit |
| iOS is a native client | Kotlin/Compose does not run on iOS | SwiftUI client + shared protocol |
| Health data consent | Sensitive data; platform review | Read-only, per-type consent, no medical advice |
| Vendor SDKs for bands | Fragmentation | Prefer Health Connect/HealthKit |
| Grok API/Voice eligibility | Access and region may differ | Verify before claiming; keep provider fallback |
| Release engineering | No CI/signing today | CI, R8, ABI splits, baseline profile |
| Proprietary device SDKs | Tuya/AAR licensing | Keep them out of any public build |
| Cloud cost | Voice/models on many devices | Local fallback, quotas, per-device budgets |

---

## Order of work

1. Finish the light design migration and release engineering.
2. Make identity/pairing/permissions real.
3. Add the Android phone companion.
4. Add the iOS client.
5. Add watch glance surfaces.
6. Add Health Connect/HealthKit read-only.
7. Add the web dashboard.
8. Add family roles, presence and cross-device sync.
9. Reach any-device control with per-device permissions.

The order is deliberate: **identity and trust before surface count**.

---

## What we will not do

- No silent learning about family members.
- No payments/bookings without a separate legal and safety review.
- No claim of production readiness before the release criteria are met.
- No “AI magic” that hides failures.
