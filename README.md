# PocketAGY v7.0 — Mobile IDE for Google Antigravity (Open Beta)

> **🚀 Try it right now in 3 seconds (Zero Install):** [**Launch Interactive Mobile IDE Sandbox in Browser →**](https://phanthanhdat270893-max.github.io/pocket-agy-mobile-docs/demo.html)
>
> **📦 Free Local Wi-Fi Beta (Mac / Windows / Linux):** [**Download PocketAGY_v7_Free_WiFi_Beta.zip (Release v7.0.0-beta) →**](https://github.com/phanthanhdat270893-max/pocket-agy-mobile-docs/releases/latest)
>
> **💬 Tested it? Roast it or request features:** [**Open a Feedback Issue →**](https://github.com/phanthanhdat270893-max/pocket-agy-mobile-docs/issues/new?title=Beta+Feedback:)

![PocketAGY v7.0 Mobile IDE](assets/pocketagy_v7_cover_hero.png)

![10-Second Offline QR Pairing Hub](assets/pocketagy_v7_cover_pair.png)

# PocketAGY v6.0 — Mobile IDE Companion for Google Antigravity

Control your desktop **Google Antigravity** agents, edit code, inspect colored Git diffs, view browser artifacts, and run terminal commands from **iPhone (Safari PWA)** or **Android (Universal Native APK)** — over **Wi-Fi, Tailscale, or 4G/5G Anywhere**.

---

## 10-Second Quickstart (Zero Config)

### 1. Start on Your Mac, Windows, or Linux PC
Run inside an Antigravity terminal (so live `ConversationService` credentials attach automatically), or double-click the launcher:

- **Windows:** Double-click `Start-Windows.bat` (or run `python -m pocket_agy.cli --open-pair --tunnel`)
- **macOS / Linux:** Run `./Start-Mac-Linux.command` (or `python3 -m pocket_agy.cli --open-pair --tunnel`)

Your browser automatically opens **`http://127.0.0.1:8787/pair`** with:
- **Offline SVG QR Code** (100% generated locally — tokens never leave your machine)
- **Quick 6-Digit PIN** (persisted in `~/.pocket-agy/config.json`, brute-force rate-limited)
- **1-Click Free 4G/5G HTTPS Tunnel** (automatic `cloudflared` quick tunnel or **Tailscale Funnel** auto-detection)

### 2. Connect Your Phone in Seconds
- **iPhone / iPad (iOS Safari PWA):**
  1. Scan the QR code on `http://127.0.0.1:8787/pair` with your Camera.
  2. Tap **Share → Add to Home Screen** for fullscreen standalone IDE mode.
- **Android (Native Universal APK):**
  1. Download `dist/PocketAGY-Universal.apk` (or click **Download Android APK** right on `/pair`).
  2. Open **PocketAGY** — it **auto-scans your Wi-Fi network** in `<2 seconds` and lists your PC!
  3. Tap your PC card + enter your **6-digit PIN** once (or tap **1-Tap Pair Android App** on `/pair`). The app automatically learns and saves your **Wi-Fi LAN**, **Tailscale**, and **4G/5G HTTPS** routes for seamless auto-failover everywhere.

---

## Key Features (v6.0 Commercial Edition)
- **Full Desktop Model Sync:** Auto-discovers all models active in your Antigravity Desktop (`Gemini 4 Neon`, `Gemini 4 Carbon`, `Gemini 4 Hydrogen`, `Gemini 3.8 Flash`, plus Auto Tiers) and matches the active session's model.
- **5-Tab Thumb-Friendly Mobile IDE:**
  - **Chat:** Grouped collapsible tool/thinking traces, live `update_steps` progress checklist, live focus status, clickable `file:///` workspace chips, and **`↳ Continue Context`** mode.
  - **Files & Code Editor:** Instant fuzzy search across your entire repo, line-numbered viewer, line-wrap toggle, and direct **Edit & Save** back to your PC workspace.
  - **Git Diff:** Branch status, modified file badges, and syntax-colored unified diffs (`+` / `-`).
  - **Terminal:** Persistent PowerShell / Bash command runner with ANSI cleanup and preset chips.
  - **Artifacts:** Full Markdown & screenshot viewer for Antigravity brain artifacts.
- **100% Self-Hosted & Private:** Zero cloud middleman, constant-time HMAC token verification, and strict IP rate-limiting (5 PIN attempts / 15 min).


## Free Beta vs Pro Edition ()
| Capability | Free Wi-Fi Beta ($0) | Pro Anywhere Edition ($24) |
| :--- | :---: | :---: |
| Local Wi-Fi Mobile IDE + 10-Sec QR Pairing | ✅ | ✅ |
| All Desktop Gemini 4 Models + @file Mentions | ✅ | ✅ |
| Mobile Code Editor + Colored Git Diff + Commit | ✅ | ✅ |
| **1-Click 4G/5G Anywhere HTTPS Auto-Tunnel** | — | ✅ |
| **Native Auto-Scan Universal Android APK** | — | ✅ |
| **Telegram Push Completion Alerts** | — | ✅ |

👉 [**Upgrade to PocketAGY v7.0 Pro () on Gumroad**](https://datphantom.gumroad.com/l/pocket-agy-mobile)
