# Wilson — Design

Wilson is moving to a new light widget system. The main screen is already using it;
some surfaces are still on the previous dark theme. This is an active migration, not
a finished design system.

---

## 1. Design direction

The new Home is a **life dashboard**, not a device remote:

- voice capsule top-left;
- calendar and tasks on the left;
- a five-widget stack in the centre: music, bots, energy, delivery, artifact;
- weather and devices on the right;
- a compact top navigation and timer.

The goal is glanceability from 2–3 metres: large time, calm cards, one accent,
readable states.

Screenshots (current build):

- [Main screen — bots](../assets/screenshots/main-screen.png)
- [Artifacts](../assets/screenshots/artifacts.png)
- [Devices](../assets/screenshots/devices.png)
- [Calendar](../assets/screenshots/calendar.png)
- [Weather](../assets/screenshots/weather.png)
- [Agent working](../assets/screenshots/agent-working.png)
- [Honest failure](../assets/screenshots/honest-failure.png)

The full design-lab mockup is included:

- [`design/mockup-home-final-2026-11-30.html`](../design/mockup-home-final-2026-11-30.html)

---

## 2. What is migrated

| Surface | New light design | Status |
|---|---|---|
| Home | Voice, calendar, tasks, widget stack, weather, devices | In progress |
| Bots widget | Bot statuses, progress, “all bots” | Live |
| Artifacts | Producer, format, size, open/download | Live |
| Devices | Rooms, cards, control panel | Live |
| Calendar | Month grid, day details, add | Live |
| Weather | Current conditions and forecast | Live |
| Agent console | Chat, tool steps, honest answers | Dark, mid-migration |
| Extensions | ACP agents, MCP connectors, skills | Dark, mid-migration |
| Tasks / Cooking / Settings | Functional | Mixed |

The mixed state is intentional and visible: the product is in active development.

---

## 2.1. Palette and tokens

The site and documentation use the Home palette:

| Token | Value | Use |
|---|---|---|
| Background | `#0D0D0D` | App background |
| Surface | `#1A1A1A` / `#2B2B2F` | Cards, panels |
| Paper | `#F4F2EF` | Light device cards, calendar |
| Text | `#F4F2EF` | Primary text on dark |
| Muted | `#8A8A8E` / `#B8B5B2` | Secondary text |
| Action | `#FF8D28` | Selection, toggles, primary CTA |
| Live | `#7ED694` | Online, success, live status |
| Radius | 12 / 16 / 24 / 28 px | Cards, tiles, panels |
| Type | 64 / 28 / 18 / 16 / 13 px | Time, section, body, caption |

Orange is the action colour; green is the live/online colour. They are not
interchangeable. Text on paper is dark (`#2B2B2F`), not white.

---

## 3. Design principles

1. **Calm technology.** Thin outlines, low noise, no dashboard clutter.
2. **One accent.** Orange for action/selection; green for live/online; red for
   danger. The accent is not decoration.
3. **Readable states.** “Offline”, “not sent”, “waiting”, “done” are visible without
   opening a detail screen.
4. **Human language.** “Lamp C · No connection”, not an error code.
5. **Honest surfaces.** A failure is shown as a failure; the UI does not hide it.
6. **Accessible by default.** Labels, focus, reduced motion, large touch targets.
7. **Data-driven widgets.** The widget stack is a product surface, not a mockup.

---

## 4. Known design issues

These are tracked, not hidden:

| Issue | Impact | Next |
|---|---|---|
| Fixed 1920×1200 artboard | On 1280×800/1024×768 text and targets shrink | Responsive reflow or explicit device target |
| Accent contrast | Orange `#FF8D28` on white is ~2.3:1 | Darker accent for borders/focus (`#A85400`) |
| Touch targets | Some timer icons are small at scaled sizes | Minimum 48 dp targets |
| Placeholder content | Some cards show repeated devices or demo names | Replace with real, varied data |
| Dark/light mix | Agent console and extensions are still dark | Complete the migration |
| Motion | Some infinite animations on an always-on screen | Reduce or stop off-screen animations |
| Fonts | Mockup uses Google Fonts | Bundle local fonts for offline panels |

The design-lab review with measurements is in the private repo; this document
summarises the actionable findings.

---

## 5. Accessibility

What is already there:

- `aria-label` on icon buttons;
- `role=tablist/tabpanel` for widgets;
- `aria-modal` and `aria-hidden` for panels;
- `prefers-reduced-motion` in the mockup;
- keyboard focus styles;
- roving tabindex for the widget dots.

What needs work:

- ensure every focusable control has a visible focus ring;
- avoid tiny icon-only targets;
- test with TalkBack on the tablet;
- provide a skip path for the long dashboard;
- measure contrast for every accent use.

---

## 6. How to view the mockup

Open `design/mockup-home-final-2026-11-30.html` in a browser. It is a 1920×1200
artboard scaled to the viewport. Use a desktop browser at 1920×1200 for the intended
composition.

The mockup uses demo data. It is a design artifact, not the product source. The
public copy replaces third-party album art with a placeholder and removes personal
names.

---

## 7. Design as evidence

The design work is part of the project’s depth:

- multiple Home iterations;
- device cards and control panels;
- widget stack (music, bots, energy, delivery, artifact);
- calendar, tasks, weather and devices panels;
- accessibility and contrast reviews;
- a migration from dark to light, in progress.

The goal is not a pretty screenshot. The goal is a coherent surface for a complex
agent: voice, bots, artifacts, devices and honest states in one place.
