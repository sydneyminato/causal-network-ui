# Causal Network Visualizer (Prototype)

[日本語](./README.md) | English

A single-file HTML prototype that makes the hidden **causality behind everyday network glitches** (e.g., *"Why does Google load fine while other sites don't?"*) visible and audible.

## Live Demo (GitHub Pages)

- **URL:** `https://[your-username].github.io/[repository-name]/`
- *Note: Due to browser autoplay policies, audio starts automatically after your first click or tap anywhere on the page.*

## Key Features

- **Progressive 3-Stage → 6-Layer View**
  - Starts with three high-level zones: **1. Inside Home**, **2. Outside Route**, and **3. Target Site**.
  - Click **"View Details"** on any card to expand its underlying 6-layer architecture.
- **Plain Language / Technical Mode Toggle**
  - Switch instantly between everyday explanations and technical terms (ISP, DNS, OS negative cache, TTL).
- **Ambient UI (LED Flow Meter & Peak Hold)**
  - Green LEDs flow left-to-right during normal traffic.
  - When a brief glitch happens, a **red peak-hold dot** stays lit in the OS cache until the TTL expires—showing why failures linger even after the ISP recovers.
- **Web Audio API Feedback**
  - **IPv6 Direct (New Route):** Clean, transparent sine wave (Left → Right)
  - **IPv4 Translation (Old Route):** Warmer, rounded triangle wave with a low-pass filter
  - **Stalled (Negative Cache):** A 146Hz triangle-wave pulse repeating on the left channel (tuned to remain audible on small speakers)
- **Built-in FAQ**
  - A collapsible *"Why doesn't Google stumble?"* section at the bottom that adapts to the selected display mode.

## How to Try

1. Select a domain tab (**Google** / **Amazon** / **Quora** / **Apple Auth**).
2. Click the button to trigger a brief ISP glitch—only IPv4-routed sites retain the red peak-hold marker.
3. Click the green reset button inside **1. Inside Home** (or inside the expanded **OS Cache** node) to flush that domain's failure cache locally.
4. Use **Pause / Resume** to freeze the animation and audio pulses at any time.

## Files

- `index.html` — Standalone single-file app (no external libraries or build step required)

## License

MIT License — feel free to explore, modify, and share.