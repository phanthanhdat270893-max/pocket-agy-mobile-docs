# PocketAGY v7.2 — Self-Hosted Mobile IDE for Google Antigravity

![PocketAGY v7.2 Showcase](assets/pocketagy_v7_cover_hero.png)

> **Try Instantly (Zero Install):** [**Launch Interactive Mobile IDE Sandbox →**](https://phanthanhdat270893-max.github.io/pocket-agy-mobile-docs/demo.html)
>
> **Free Wi-Fi Open Beta (`v7.2`):** [**Download `PocketAGY_v7_Free_WiFi_Beta.zip` →**](https://github.com/phanthanhdat270893-max/pocket-agy-mobile-docs/releases/tag/v7.0.0-beta)
>
> **Pro Edition (`$24` One-Time — 4G/5G Auto-Tunnel, Tailscale Funnel, Multi-Project & Telegram Push Alerts):** [**Get PocketAGY Pro on Gumroad →**](https://datphantom.gumroad.com/l/pocket-agy-mobile)

---

## Why PocketAGY?
When running long `/goal` or multi-agent workflows on **Google Antigravity Desktop**, walking away from your desk leaves you blind. **PocketAGY** turns any iPhone (Safari PWA) or Android phone (Universal Native APK) into a **60fps self-hosted Mobile IDE** connected directly to your own PC/Mac — **zero cloud middleman, zero telemetry**.

### What's New in `v7.2.0`
- **60fps Flicker-Free Chat Engine (`2.8ms` Delta Sync):** Sub-`250ms` multi-segment SSE streaming + FNV-1a slot reconciliation (`reconcileSlots`) + dual-container optimistic outbox (`pendingOutbox` — messages never blink or vanish mid-send).
- **8x Faster Mobile Continuations:** Pre-hydrated `<RECENT_CONTEXT>` digest cuts follow-up reply latency from ~40s down to **3–5s** while keeping mobile bubbles clean.
- **10-Second Offline QR & 6-Digit PIN Pairing (`http://127.0.0.1:8787/pair`):** Pure-Python ISO/IEC 18004 SVG QR code + 32-thread `/24` Wi-Fi auto-discovery in the Universal Android APK.
- **5-Tab Thumb-Friendly IDE:** `Chat` (`@file` mentions, camera upload, voice dictation) · `Files` (fuzzy search + line-numbered mobile code editor) · `Git Diff` (colored unified diff + 1-tap Commit/Push/Discard) · `Terminal` (persistent PC shell) · `Artifacts` (screenshots & markdown reports).

![Zero-Config QR Pairing Hub](assets/pocketagy_v7_cover_pair.png)

## Quick Start (Free Open Beta)
1. Download [`PocketAGY_v7_Free_WiFi_Beta.zip`](https://github.com/phanthanhdat270893-max/pocket-agy-mobile-docs/releases/tag/v7.0.0-beta) and extract on your Windows, Mac, or Linux PC.
2. Double-click **`Start-Windows.bat`** (or **`Start-Mac-Linux.command`**) from an Antigravity terminal.
3. Scan the QR code that opens at `http://127.0.0.1:8787/pair` with your phone (or install `dist/PocketAGY-Universal.apk` on Android).

## Open Beta Feedback Bounty
Found a bug, UX friction, or architectural critique? [**Open a GitHub Issue**](https://github.com/phanthanhdat270893-max/pocket-agy-mobile-docs/issues/new?title=Feedback:) — sharpest technical critiques & bug reports receive a **free lifetime PocketAGY Pro ECDSA license**!
