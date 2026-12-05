# PocketAGY — Unofficial Mobile Companion PWA & Secure Remote Bridge for Google Antigravity

Control and monitor your desktop **Google Antigravity (AGY)** agents directly from **iPhone (Safari PWA)** or **Android (Chrome PWA)** over Wi-Fi or Tailscale — zero App Store wait, zero cloud middleman, 100% self-hosted on your own machine.

## Key Features
- **Installable Native-Feel Mobile PWA:** Dark obsidian UI with bottom tab bar (`Sessions`, `New Task`, `Status`) — tap *Add to Home Screen* on iOS or Android.
- **Built on Official Documented Antigravity Interfaces:**
  - Connects to the local `product.v1.ConversationService` (`Connect-Protocol-Version: 1`) to list active sessions (`RUNNING` / `IDLE`), inspect state, pin/star/archive, and remotely launch new tasks (`flash`, `pro`, `flash_lite`).
  - Reads local Antigravity transcripts (`~/.gemini/antigravity/brain/<id>/.system_generated/logs/transcript.jsonl`) so you can follow tool calls and outputs live from your phone.
- **Zero-Trust Token Pairing:** Auto-generates a cryptographic 192-bit pairing token (`hmac.compare_digest` constant-time verification) on startup — never exposes unauthenticated access.
- **Instant Demo Mode (`--demo`):** Test the entire mobile UI in 10 seconds before pairing with your live workspace.

## Quick Start
```bash
pip install -e .
pytest
pocket-agy --host 0.0.0.0 --port 8787
# Or preview immediately with sample sessions:
pocket-agy --demo
```
Open the printed `Mobile LAN URL` on your phone (over same Wi-Fi or [Tailscale](https://tailscale.com) when away from home) -> tap **Share -> Add to Home Screen**.

> *Disclaimer: PocketAGY is an independent, unofficial third-party companion tool and is not affiliated with or endorsed by Google.*

---
**[Download Full Source Code + Installable iOS/Android PWA + Tests ( One-Time on Gumroad) ->](https://datphantom.gumroad.com/l/pocket-agy-mobile)**
