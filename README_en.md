# Causal Network Visualizer (Prototype)

[日本語](./README.md) | English

A single-file HTML prototype that makes the hidden **causality behind everyday network glitches** (e.g., *"Why do Google and YouTube load fine while other sites don't?"*) visible and audible.

## Live Demo (GitHub Pages)

- **URL:** [https://sydneyminato.github.io/causal-network-ui/](https://sydneyminato.github.io/causal-network-ui/)
- *Note: Due to browser autoplay policies, audio starts automatically after your first click or tap anywhere on the page.*

## Key Features

- **Progressive 3-Stage → 6-Layer View**
  - Starts with three high-level zones: **1. Inside Home**, **2. Outside Route**, and **3. Target Site**.
  - Click **Details** on any card to expand its underlying 6-layer architecture.
- **JP / EN Language Switch**
  - Toggle instantly between Japanese and English via the **JP / EN** button in the top-right corner (defaults to your browser language).
- **Plain Mode / Technical Mode Toggle**
  - Switch between everyday explanations and technical terminology (ISP, DNS, OS negative cache, TTL, Layers 1–6).
- **Asymmetric Recovery Behavior by Domain**
  - **Google / YouTube (IPv6 Direct):** Bypass ISP translation gateways and remain unaffected by transient glitches.
  - **Amazon (IPv4 Translated / Early L3 Recovery):** Shorter TTL allows early recovery just by rebooting the router (Layer 3 session refresh).
  - **Quora / Apple Auth (L2 OS Cache Persistence):** Longer negative cache entries keep failures stuck even after a router reboot, requiring a local OS cache flush.
- **Ambient UI (LED Flow Meter & Peak Hold)**
  - Green LEDs flow left-to-right during normal traffic.
  - After a brief glitch, a **red peak-hold dot** stays lit in the OS cache until the TTL expires or is cleared.
- **Web Audio API Feedback**
  - **IPv6 Direct (Google / YouTube):** Clean, transparent sine wave (Left → Right)
  - **IPv4 Translated (Amazon / Quora):** Warmer, rounded triangle wave with a low-pass filter
  - **IPv4/v6 Mixed (Apple Auth):** Pure sine on the left, warm tone on the right
  - **Stalled (Negative Cache):** A 146Hz triangle-wave pulse repeating on the left channel (tuned to remain audible on small speakers)
- **Built-in FAQ**
  - A collapsible *"Why don't Google and YouTube stumble?"* section at the bottom that adapts to both language and display mode.

## How to Try

1. Select a domain tab (**Google** / **YouTube** / **Amazon** / **Quora** / **Apple Auth**).
2. Click **Cause a brief hiccup at Provider** (or **Trigger brief ISP glitch**) — only IPv4-routed and mixed domains retain the red peak-hold marker.
3. Click **Reboot Router (Fixes Amazon only)** to clear the red peak dot for **Amazon**, which has a shorter TTL and recovers via a Layer 3 session refresh.
4. **Quora** and **Apple Auth** retain negative cache entries longer in the OS layer, so rebooting the router won't fix them — use the green button inside **1. Inside Home** (or the expanded **OS Cache** node) to flush them locally.
5. Use **Pause / Resume** to freeze the animation and audio pulses at any time.

## Files

- `index.html` — Standalone single-file app (no external libraries or build step required)
- `README.md` — Japanese documentation
- `README_en.md` — English documentation
- `LICENSE` — MIT License

## License

MIT License — feel free to explore, modify, and share.