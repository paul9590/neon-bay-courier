# Neon Bay Courier — Open-World Midnight Coastal Driving Arcade

## Submission Metadata

- **Title (61 chars, ≤ 80)**: `Neon Bay Courier — Open-World Midnight Coastal Driving Arcade`
- **Summary (266 chars, ≤ 280)**: `Tear through Neon Bay in an original single-file HTML5 coastal driving arcade! Complete 5 urgent deliveries across neon avenues, palm beaches, marina bridges, and docks, drift to charge Nitro, and shake 1–3★ police & drone pursuits via Chroma Spray Bays or alleys.`
- **Target Event**: Starfield Labs Ultimate AI Game Hackathon & `ggumul.com/games`
- **Live Demo**: `https://ggumul.com/games/neon-bay-courier/`
- **Languages**: English (`EN`, default) · Korean (`KO`) · Japanese (`JA`) live switching
- **Platform**: Any modern desktop or mobile browser (offline single-file `index.html`, zero external dependencies)

---

## Detailed Description (English)

**Neon Bay Courier** is a 100% original single-file HTML5 top-down open-world driving and express-delivery action game set across **Neon Bay**, a vibrant `3200 × 2400` midnight coastal metropolis rendered entirely with procedural Canvas 2D graphics and powered by a real-time Web Audio API synthwave synthesizer.

Players pilot a neon-lit coastal sports car through four distinct, seamlessly connected districts: **Mirage Downtown** (2.5D perspective-extruded skyscrapers, helipads, glowing signage, and narrow stealth cross-alleys), **Palm Promenade** (oceanfront boulevard lined with swaying palm trees, beachfront resort pools, and animated glowing surf), **Coral Docks** (harbor piers, shipping warehouses, and wide drift aprons), and **Marina Causeway** (twin neon suspension bridges spanning the central bay lagoon with moored yachts).

The core campaign challenges players to complete **5 escalating urgent courier runs**—*Palm Promenade Express*, *Midnight Nitro Brew*, *Coral Harbor Blackbox*, *Starlight Gala Couture*, and *Neon Core Finale*—guided by an orbiting neon navigation arrow and real-time Canvas minimap. Holding `Space` in corners engages high-angle drifting that paints glowing tire ribbons and charges the **Nitro** bar; releasing launches a turbo flame boost with neon afterimage trails. Reckless collisions or high-heat cargo trigger a **Wanted ★1–★3 pursuit**, dispatching obstacle-avoiding **Patrol Cruisers** with alternating red/blue strobes and overhead **Searchlight Drones**. Players can shake pursuit either by blasting straight through one of two **Chroma Spray Bays** (instant neon livery repaint, hull repair, and Wanted reset) or by ducking into dark back alleys and outrunning the cordon. Clearing all five deliveries awards an **S / A / B Rank** and unlocks endless **Free Roam** with optional bonus courier contracts.

### 한국어 요약

**《네온 베이 택배 · Neon Bay Courier》**는 외부 CDN·이미지·폰트 의존성 0개의 단일 오프라인 HTML5 파일(`index.html`)로 제작된 야간 해안 오픈월드 탑다운 드라이빙·배달 액션 게임입니다. **미라지 다운타운**, **야자수 해변 대로**, **코럴 부두 구역**, **마리나 대교** 4개 구역을 자유롭게 누비며 5개의 연속 긴급 배달을 완수하고, 코너 드리프트로 니트로를 충전하며, 수배 ★1~3성 순찰차·드론 추격을 **크로마 도색소(Chroma Spray Bay)** 또는 골목 샛길 은신·이탈로 따돌리세요. 5개 미션 완주 후 등급(S/A/B) 평가와 함께 **자유 주행(Free Roam)**이 열립니다.

### 日本語概要

**『ネオンベイ・クーリエ · Neon Bay Courier』**は、外部アセット依存ゼロの単一オフラインHTML5ファイル（`index.html`）で動作する夜の海辺オープンワールド・トップダウン運転アクションゲームです。4つのエリアを駆け巡り、5連続の緊急配達ミッションを完遂。コーナーでのドリフト＆ニトロ加速、手配度★1〜3のパトカー＆探索ドローン追跡を**クロマ塗装ガレージ**や路地裏隠密で振り切り、完走後はS/A/B評価と**フリーローム**を解放できます。

---

## AI Usage Disclosure & Originality Compliance

| Contributor / Tool | Model / Role | Exact Scope |
|---|---|---|
| **Human Creator** | Creative Director | Original concept, midnight coastal driving creative direction, gameplay & QA standards, final release approval. |
| **Antigravity** | **Gemini 4 Neon** | Open-world city architecture, 5-mission campaign design, single-file Canvas 2D 2.5D renderer, arcade drift & Wanted pursuit physics, Web Audio API 118 BPM synthwave synthesizer, EN/KO/JA localization, Headless Chrome automated playthrough & visual QA, H.264 demo capture, and pitch deck authoring. |

- **100% Originality**: All code, procedural Canvas 2D visuals, real-time Web Audio waveforms, and city/district/garage/mission names are original creations with zero external assets, zero third-party CDNs, and zero copyrighted trademarks or franchise IP.

---

## Automated Verification & Visual QA Results

Executed in Headless Google Chrome (`/Applications/Google Chrome.app/Contents/MacOS/Google Chrome`) directly against the real fixed-timestep (`1/60s`) physics loop and real keyboard inputs of `index.html`:

| Mission | Route | Key Mechanics Verified | Cumulative Score | Elapsed Time | Result |
|---:|---|---|---:|---:|:---:|
| 1 | Sunset Arcade → Palm Beach Club | Pickup, Neon Drift, Nitro Boost, Drop-off | 1,871 | 8.55s | PASS |
| 2 | Boardwalk Roasters → Marina West Plaza | Marina Causeway Neon Bridge Crossing | 3,901 | 13.77s | PASS |
| 3 | Coral Docks Pier 4 → Skyline Tower 88 | **Wanted ★1 triggered** (1 cruiser) → **Chroma Spray Bay** respray cleared Wanted (`liveryChanged=true`) | 6,815 | 35.48s | PASS |
| 4 | Promenade Boutique → Lighthouse Yacht Club | Coastal Ocean Drive sprint & traffic weave | 9,365 | 58.93s | PASS |
| 5 | West Dock Warehouse → Grand Neon Spire | **Wanted ★3 triggered** (3 cruisers + 2 drones) → **Outrun evasion cleared** (`totalEscapes=4`) → **Grade S** + **Free Roam unlocked** | 12,165 | 98.52s | PASS |

- **Console / Page Errors**: `0` console errors, `0` uncaught page errors.
- **Desktop Layout (`1600×900`)**: Cover modal `cardInBounds=true`, `overflowX=false`, `overflowY=false`; Gameplay HUD `overlaps=[]`, `clipped=[]`.
- **Mobile Portrait Layout (`430×932`)**: Cover modal `cardInBounds=true`, `overflowX=false`, `overflowY=false`; Gameplay HUD + virtual joystick & touch buttons `overlaps=[]`, `clipped=[]`.
- **Multilingual Live Switch**: Verified `EN` → `KO` → `JA` → `EN` live DOM/HUD updates with zero clipping.
- **Direct Visual QA**: Inspected rendered `cover-en-1600x900.png`, `gameplay-en.png`, `mobile-en-430x932.png`, `mobile-cover-430x932.png`, and all 7 slides of `presentation.pdf` directly via image/PDF vision inspection — readability, neon contrast, HUD legibility, and zero overlap confirmed.
- **Demo Video**: `demo.mp4` verified via FFmpeg (`H.264 High`, `yuv420p`, `1280×720`, `20 fps`, `36.00s` duration).

---

## Deliverable Inventory & Checksums

| File | Bytes | SHA-256 (first 12) | Description |
|---|---:|---|---|
| `index.html` | 125,347 | `1a9514687a65` | Single offline HTML5 playable build (0 external dependencies) |
| `NeonBayCourier.zip` | 32,792 | `3c7c4eee44bb` | Distributable ZIP containing root `index.html` only |
| `cover-en-1600x900.png` | 694,266 | `a4fd0f03bddc` | 16:9 representative cover screenshot (`1600×900`) |
| `gameplay-en.png` | 531,760 | `cd6e513deca7` | Real gameplay screenshot (Mission 5 Wanted ★★★ chase) |
| `demo.mp4` | 11,662,044 | `3a8906543521` | 36.00s H.264 (`yuv420p`) `1280×720` real gameplay video |
| `presentation.pdf` | 3,487,933 | `de4994696f7a` | 7-slide 16:9 pitch deck PDF (3.3 MB, ≤ 50 MB) |
| `README.md` | 4,994 | `5bbc2c2d4705` | Public GitHub README with live demo URL, AI roles & provenance |
| `ENTRY.md` | *(this file)* | *(reported in final manifest)* | Official submission entry document |
