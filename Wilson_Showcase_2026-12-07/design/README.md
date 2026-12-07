# Design Mockup — Wilson Home

This folder contains the full design-lab mockup of Wilson’s new Home screen:

- `mockup-home-final-2026-11-30.html` — the interactive mockup;
- `assets/` — images used by the mockup.

Open the HTML in a desktop browser at **1920×1200** for the intended composition.
The artboard scales to the viewport.

---

## What is inside

The Home is a life dashboard with:

- a voice capsule;
- calendar and tasks;
- a five-widget stack: **music, bots, energy, delivery, artifact**;
- weather and devices;
- top navigation and timer;
- expandable devices, weather, calendar and tasks panels;
- a device control card.

The **bots** and **artifact** widgets are the most important for the project story:
they show the agent delegating work to bots and bots returning deliverables.

---

## Status

This is the **current design direction for Home**, and the app is being migrated to
it. The main screen, bots, artifacts and devices already use the new light system.
The agent console and extensions still use the previous dark theme.

The mockup is a design artifact, not the product source. It contains demo data.

---

## Public-copy changes

For public distribution, this copy:

- replaces third-party album art with `assets/album-placeholder.svg`;
- removes personal demo names from the courier and voice copy;
- replaces the demo playlist with generic track names.

The UI language is Russian because the product is Russian-first. The documentation
and captions are in English.

The images in `assets/` are demo assets from the design lab, used to show layout and
material. Verify rights before any commercial reuse; replace them with owned or
licensed assets for a public product launch.

---

## Known design issues

- Fixed 1920×1200 artboard; smaller tablets need reflow.
- Orange accent contrast on white is below 3:1 for UI borders/focus.
- Some touch targets are small at scaled sizes.
- Placeholder content (repeated devices, demo names) should be replaced for a demo.
- Google Fonts are used in the mockup; a production build should bundle fonts.

See [../docs/DESIGN.md](../docs/DESIGN.md) for the full design review.
