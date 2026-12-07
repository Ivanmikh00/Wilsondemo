# Wilson — FAQ

**Is Wilson open source?**
No. The source is private. This repository is a presentation of the product, the
architecture and the ideas. Source access is possible under NDA for a serious
collaboration.

**Is it production-ready?**
No. It is an active R&D prototype that runs on real hardware. Some features are
live, some are beta, some are in progress, some are planned. The design migration is
not finished.

**Why is the project so large if it is one developer?**
Because it combines voice, an agent, tools, memory, devices, tasks, bots, a PC bridge,
a design system and tests. The author used AI agents as execution/review tools, but
owned the architecture, product decisions, prompts, safety model and verification.

**What works today?**
Voice input/output, fast path, agent tool calling, memory approval, tasks, device
control (Tuya/Tapo/TV/Bluetooth), bots on a PC, bot voice calls and the new Home
design. See [FEATURES.md](FEATURES.md).

**What does not work yet?**
Acoustic wake word, full VAD, skills in the prompt, scheduled heartbeat/briefing,
a unified bot board, video calls, training/courses, Home Assistant/Matter, Grok
integration, release-hardened CI/signing.

**Is Grok integrated?**
No. Grok Build already appears in the ACP agent registry, and Grok is a planned
provider/voice integration. Do not read this repository as “Grok-powered”.

**Why does the design look different in some screenshots?**
The Home screen is being migrated to a new light widget system. Home, bots, artifacts
and devices already use it; the agent console and extensions are still dark. This is
visible and intentional.

**Why is the source private?**
Because it contains a personal prototype, device integrations and IP. The public
showcase provides enough evidence to evaluate the product and the engineering; the
source is available under NDA.

**Can I contribute code?**
Not through this repository. It is a showcase, not an open-source project. Feedback
and collaboration discussions are welcome.

**Can I see a demo?**
The screenshots in this repository are from the current build. A live demo/video is
available on request for a serious collaboration.

**What is the business model?**
None yet. The project is personal and pre-commercial. A production partnership or
licensing discussion is possible.

**Will Wilson run on iOS, phones and watches?**
That is the ecosystem plan: an Android phone companion, a native iOS client, Wear OS
and Apple Watch glance surfaces, fitness bands via Health Connect/HealthKit, and a web
dashboard. Only the Android tablet and the PC bridge exist today. See
[ECOSYSTEM.md](ECOSYSTEM.md).

**Does Wilson use health data?**
Planned, read-only, with consent: steps, sleep, heart rate and workouts from Health
Connect/HealthKit. No diagnoses, no medical advice, no silent health profiling.

**Is the author affiliated with xAI, Tuya, Tapo or Android TV vendors?**
No. Wilson is an independent project. Vendor names are used only to describe
integrations.

**How can I contact you?**
Open a GitHub Discussion with `[collaboration]` in the title, or use the contact in
[COLLABORATION.md](COLLABORATION.md).
