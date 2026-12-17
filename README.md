# Neon Bay Courier · 네온 베이 택배 · ネオンベイ・クーリエ

![Neon Bay Courier Cover](cover-en-1600x900.png)

An original single-file HTML5 open-world midnight coastal driving & courier action arcade game built for the **Starfield Labs Ultimate AI Game Hackathon** and `ggumul.com/games`.

- **Live Demo**: https://ggumul.com/games/neon-bay-courier/
- **Zero External Dependencies**: Pure offline single-file `index.html` (Canvas 2D + Web Audio API + native fonts)
- **Languages**: Instant live switching between **English (EN, default)**, **Korean (KO)**, and **Japanese (JA)**

---

## Gameplay Overview

Tear through **Neon Bay**, an original `3200 × 2400` midnight coastal city divided into four interconnected districts — **Mirage Downtown**, **Palm Promenade**, **Coral Docks**, and **Marina Causeway** — linked by glowing neon avenues, twin bay suspension bridges, and shortcut back-alleys.

- **5 Express Delivery Missions → Free Roam**: Complete 5 escalating urgent pickup-and-drop-off deliveries across the city to earn an **S / A / B Rank** and unlock endless **Free Roam** with optional bonus courier contracts.
- **Drift-to-Nitro Handling**: Hold `Space` through corners to kick out the rear, paint glowing neon tire ribbons, and fill the **Nitro** gauge — release to fire turbo afterburners and neon ghost trails.
- **Escalating Wanted ★1–★3 Pursuit**: Collisions and high-heat cargo trigger **Patrol Cruisers** (with red/blue strobes and obstacle-avoidance steering) and overhead **Searchlight Drones**.
- **Dual Evasion System**:
  - **Chroma Spray Bays (2 locations)**: Drive straight through to repaint your car's neon livery, repair hull integrity, and immediately clear all Wanted stars (`+500` bonus).
  - **Alleyway Cover & Outrun**: Duck into shaded shortcut alleys (reduced detection radius & accelerated cooldown) or outrun pursuers along coastal avenues (`+400` bonus).

![Neon Bay Courier Gameplay](gameplay-en.png)

---

## How to Run

### Option 1 — Instant Offline Play (Recommended)
1. Download `index.html` (or extract `NeonBayCourier.zip`).
2. Double-click `index.html` to open it directly in any modern browser (Chrome, Safari, Firefox, Edge). No build step, server, or internet connection required.

### Option 2 — Local Static Server
```bash
python3 -m http.server 8080
# Open http://localhost:8080/index.html
```

---

## Controls

| Action | Desktop Keyboard | Mobile / Touch |
|---|---|---|
| Drive & Steer | `W` `A` `S` `D` or Arrow Keys | Left Virtual Joystick |
| Drift / Nitro Boost | Hold `Space` in turns to drift & charge; release/tap to boost | `DRIFT BOOST` Button |
| Brake / Reverse | `S` or `Down Arrow` | `BRK` Button |
| Mute / Unmute Audio | `M` | `SFX ON` / `MUTE` Button |
| Switch Language | `L` (`EN` → `KO` → `JA`) | `EN` / `KO` / `JA` Button |
| Restart Campaign | `R` | `RST` Button |

---

## AI Tools, Models & Roles

| Contributor / Tool | Model / Role | Scope of Work |
|---|---|---|
| **Human Creator** | Creative Director | Original concept, coastal open-world neon driving vision, quality criteria, and final approval. |
| **Antigravity** | **Gemini 4 Neon** | Open-world city architecture & 5-mission campaign design, single-file HTML5 Canvas 2D 2.5D renderer, arcade driving & Wanted pursuit physics, Web Audio API 118 BPM synthwave synthesis, EN/KO/JA localization, Headless Chrome automated playthrough & visual QA, demo video capture, and pitch deck generation. |

---

## Asset Provenance & Originality

- **100% Original Code & IP**: Every line of HTML/CSS/JavaScript, city layout, mission storyline, and name (*Neon Bay*, *Mirage Downtown*, *Palm Promenade*, *Coral Docks*, *Marina Causeway*, *Chroma Spray Bay*) is an original creation with zero third-party trademarks or copyrighted franchise assets.
- **Procedural Graphics (0 External Image Files)**: All 2.5D extruded buildings, rooftop pools/helipads/signs, animated ocean waves, swaying palm trees, headlights, police strobes, and minimap graphics are drawn procedurally via HTML5 Canvas 2D.
- **Procedural Audio (0 External Audio Files)**: The 118 BPM synthwave bassline, arpeggio, percussion, engine hum, tire screech, patrol siren, and delivery chimes are synthesized in real time via the Web Audio API.
- **System Fonts (0 External CDNs)**: Uses native OS sans-serif and monospace stacks so the game loads cleanly completely offline.

---

## Repository / Submission Files

- `index.html` — Single offline playable HTML5 game
- `NeonBayCourier.zip` — Distributable archive containing `index.html` at root
- `cover-en-1600x900.png` — 16:9 representative cover screenshot
- `gameplay-en.png` — Live gameplay screenshot (Mission 5 Wanted ★★★ pursuit)
- `demo.mp4` — H.264 (`yuv420p`) real gameplay video capture
- `presentation.pdf` — 7-slide 16:9 pitch deck with architecture, AI disclosure, and QA evidence
- `ENTRY.md` — Official submission summary with verified QA metrics and SHA-256 checksums
