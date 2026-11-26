# Distribution & Launch Plan — Manus Studio on Linux

## GitHub Topics (done ✅)
`manus`, `manus-studio`, `linux`, `electron`, `desktop-app`, `linux-app`

## Asset Kit (needed before Product Hunt)
- [ ] Logo: SVG + PNG (512px) — reuse Manus logo (check permissions)
- [ ] Screenshots: 3× PNG 1280×800 (app running on Linux)
- [ ] Demo video: 30–60s MP4 (install + launch + sign-in)
- [ ] Tagline: "Run the official Manus Studio desktop app on Linux"
- [ ] Short description (60 char): "Manus Studio on Linux — run the official app, one command install"
- [ ] Long description: from README.md

## Product Hunt

**Name:** Manus Studio on Linux
**Tagline:** Run the official Manus Studio desktop app on Linux
**Description:**
Manus Studio ships for macOS and Windows only — no Linux build exists. This community wrapper downloads the official macOS package from Manus's own servers, extracts the app payload, and runs it on the matching Linux Electron runtime. One command install. No app files hosted; everything fetched from Manus's CDN.

**First comment:**
> Made this because Manus has no Linux build. The wrapper downloads the official payload, runs it on Electron 43.6.0, and registers the manuslocal:// protocol handler. My Computer (local device control) is not available — the official package ships helpers for macOS/Windows only. Feedback welcome!

**Gallery:** 3 screenshots + 1 video (30s)
**Launch day:** Tuesday or Wednesday, 00:01 PST
**Supporters:** 5–10 friends to upvote in first hour

## Hacker News (Show HN)

**Title:** Show HN: Manus Studio on Linux — run the official Manus Studio desktop app on Linux
**Body:**
Manus ships Studio for macOS and Windows only. This wrapper downloads the official macOS package from Manus's own servers (download.manus.im), extracts the app.asar payload, and runs it on Electron 43.6.0 for Linux x86_64. No application files are hosted in the repo — everything is fetched at install time. One command: `bash <(curl -fsSL https://raw.githubusercontent.com/Mokh911/manus-studio-linux/main/install.sh)`. GitHub: https://github.com/Mokh911/manus-studio-linux

## Reddit

### r/linux
**Title:** Manus Studio on Linux — run the official Manus Studio desktop app on Linux
**Body:**
I built a wrapper to run the official Manus Studio desktop app on Linux since Manus doesn't ship a Linux build. It downloads the official macOS package, extracts the app, and runs it on Electron 43.6.0. One command install. GitHub: https://github.com/Mokh911/manus-studio-linux. Feedback welcome!

### r/linuxapps
**Title:** [App] Manus Studio on Linux — run the official Manus Studio desktop app
**Body:**
Manus Studio has no Linux build. This wrapper runs the official app on Linux via Electron. Install: `bash <(curl -fsSL https://raw.githubusercontent.com/Mokh911/manus-studio-linux/main/install.sh)`. GitHub: https://github.com/Mokh911/manus-studio-linux

### r/ManusAI (if exists)
**Title:** Manus Studio on Linux — community wrapper
**Body:**
Since Manus doesn't ship a Linux build, I created a wrapper that runs the official Manus Studio desktop app on Linux. It downloads the official package and runs it on Electron 43.6.0. GitHub: https://github.com/Mokh911/manus-studio-linux

## AlternativeTo
- **Name:** Manus Studio on Linux
- **Category:** AI Agent / Productivity
- **Description:** Run the official Manus Studio desktop app on Linux. Community wrapper that downloads the official macOS package and runs it on Electron.
- **License:** MIT (wrapper only)
- **Platform:** Linux
- **Link:** https://github.com/Mokh911/manus-studio-linux

## Dev.to / Hashnode Article
**Title:** How I ran the official Manus Studio desktop app on Linux
**Outline:**
1. Manus has no Linux build
2. The approach: extract app.asar from official macOS DMG, run on Linux Electron
3. The challenges: protocol handlers, GPU rendering, computer-use helpers (darwin-only)
4. The result: one-command install
5. GitHub link

## Lobsters
**Title:** Manus Studio on Linux — run the official desktop app on Linux
**Body:** (invite-only, need invite from existing member)

## X / LinkedIn
**Post:** Built a Linux wrapper for Manus Studio since they don't ship a Linux build. One command: `bash <(curl -fsSL https://raw.githubusercontent.com/Mokh911/manus-studio-linux/main/install.sh)`. GitHub: https://github.com/Mokh911/manus-studio-linux

## Tracking

| Target | Status | Link | Date | Notes |
|--------|--------|------|------|-------|
| GitHub | ✅ Done | https://github.com/Mokh911/manus-studio-linux | done | Topics added |
| Product Hunt | ⏳ Pending | — | — | Need assets (screenshots, video) |
| Hacker News | ⏳ Pending | — | — | Ready to post |
| Reddit (r/linux) | ⏳ Pending | — | — | Ready to post |
| Reddit (r/linuxapps) | ⏳ Pending | — | — | Ready to post |
| AlternativeTo | ⏳ Pending | — | — | Ready to submit |
| Dev.to | ⏳ Pending | — | — | Need article draft |
| Lobsters | ⏳ Pending | — | — | Need invite |
| X / LinkedIn | ⏳ Pending | — | — | Ready to post |

## Kill Criteria
- If Product Hunt launch gets < 50 upvotes in 24h → pivot to content/SEO instead of directory spam
- If Reddit posts get < 10 upvotes → focus on HN and GitHub only
