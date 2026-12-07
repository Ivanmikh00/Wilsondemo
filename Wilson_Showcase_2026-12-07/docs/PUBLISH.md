# Publishing to GitHub

This folder is a ready-to-publish showcase. It contains no Wilson source code.

---

## 1. Create the repository

```bash
cd Wilson_Showcase_2026-12-07
git init -b main
git add .
git commit -m "Wilson showcase: product, architecture, design and roadmap"
```

Then create an empty GitHub repository (no README, no .gitignore) and push:

```bash
git remote add origin https://github.com/<owner>/<repo>.git
git push -u origin main
```

Or use GitHub Desktop / the GitHub CLI.

---

## 2. Enable GitHub Pages

1. Repository → **Settings → Pages**.
2. Source: **GitHub Actions**.
3. The included workflow `.github/workflows/pages.yml` deploys the site.
4. Wait for the workflow, then open `https://<owner>.github.io/<repo>/`.

The site entry point is `index.html`. The reviewer brief is `grok.html`.

---

## 3. Repository metadata

- **Description:** “A solo-built Android home agent: voice, 23 tools, real devices,
  bots and an honest failure path. Active R&D prototype.”
- **Topics:** `android`, `kotlin`, `compose`, `voice-assistant`, `llm`, `agents`,
  `smart-home`, `mcp`, `context-agent`, `grok`.
- **Social preview:** upload `assets/screenshots/main-screen.png`.
- **Discussions:** enable them; the collaboration CTA uses `[collaboration]` threads.
- **Security:** enable private vulnerability reporting.

---

## 4. Before publishing

- [ ] No source code, keys, `.env`, `.db`, `.apk`, `.aar`, `.jks`, `.p12`.
- [ ] No personal addresses, names, serial numbers or chat logs.
- [ ] Screenshots sanitized; the Extensions screenshot has no device serial.
- [ ] The design mockup uses the placeholder artwork, not third-party album art.
- [ ] All links resolve locally (README, docs, site).
- [ ] The site opens in an incognito window; images load.
- [ ] `git status` shows only the intended files.
- [ ] License and “not affiliated with xAI” notice are present.

---

## 5. Suggested first release

- Tag: `v0.1-showcase`.
- Title: “Wilson — public showcase”.
- Notes: link to the site, the Grok brief, the ecosystem plan and the roadmap.
- Do not attach an APK; this is a presentation repository.

---

## 6. Contact

Use GitHub Discussions with `[collaboration]` in the title. Do not publish a personal
email in the repository unless you are ready to receive public mail.
