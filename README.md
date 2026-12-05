# GateZero

A minimalist browser-based arcade game where you route "data" packets through a rotating central gate while avoiding "malware" packets. Entirely standalone — 100% offline, no external dependencies, no CDNs, single file 11.2 KB.

## Project Name & Overview

**GateZero** is a minimalist HTML5 Canvas game about filtering incoming packets. The player controls a rotating gate at the center of the screen, directing data packets through the opening while steering malware away from the core. The game tracks score, multiplier streaks, best score, and survival time. Built as a single `index.html` file weighing 11.2 KB, it runs entirely offline with zero network requests.

**Problem it solves**: Demonstrates how a complete, playable game can be delivered as a single self-contained HTML file with no external resources — ideal for environments with restricted connectivity, strict size constraints (under 100 KB), or no internet access.

## Key Features

Concrete features found directly in the codebase:

- **Canvas rendering**: All visuals rendered via HTML5 Canvas 2D API (`getContext('2d')`) — no CSS animations, no image assets, no WebGL. All drawings are procedural (arcs, lines, rectangles, text).
- **Web Audio API sound**: Procedural sound synthesis using `AudioContext`, `OscillatorNode` (triangle/square/sawtooth waveforms), and `GainNode` with exponential decay envelopes. Haptic feedback via `navigator.vibrate(70)` on malware core hit.
- **Three game states**: Menu → Play → Game Over, with clear state transitions in the code.
- **Score system**: +2 points per data packet delivered; multiplier streaks increase score geometrically; peak x multiplier displayed in HUD.
- **Lives system**: 3 lives; game over when core is hit with no lives remaining.
- **Best score persistence**: `localStorage.sv` saves the highest score across sessions (line 16: `try{best=+localStorage.sv||0}catch(e){}`).
- **HUD display**: Throughput, score, multiplier x-core, uptime (minutes:seconds), best score, gate angle in degrees.
- **Responsive canvas**: Scales to viewport via `devicePixelRatio` clamped to max 2; `touch-action:none` and `user-select:none` for mobile.
- **Keyboard & touch controls**: Space/Enter to start/rebound; A/D or arrow keys to aim; pointer events for touch/mouse.

## Tech Stack

Languages, frameworks, libraries, and tools used, as found directly in the codebase:

| Layer | Technology |
|---|---|
| **Markup** | HTML5 |
| **Styling** | Inline CSS within `<style>` tag (no external stylesheets, no CSS frameworks) |
| **Logic** | Vanilla JavaScript ES6+ (no modules, no bundler, no framework). Features: `const`, `let`, arrow functions, template literals, `Math.PI*2` as TAU, `localStorage`, `Blob.size` for self-measuring file size |
| **Rendering** | HTML5 Canvas 2D API |
| **Audio** | Web Audio API (`AudioContext`, `OscillatorNode`, `GainNode`) |
| **Dependencies** | **None** — zero external CDNs, frameworks, or libraries |
| **Size** | 11,241 bytes (11.2 KB) — well under 100 KB / 102,400 byte hackathon limit |

## Getting Started (Installation & Setup)

Exact steps to clone, configure, and run the project, grounded in the actual repository:

### Prerequisites

- A modern web browser (Chrome, Firefox, Safari, Edge — all support Canvas 2D and Web Audio API)
- No installation required — the project is a single standalone HTML file

### Installation & Setup

1. **Clone the repository** (or download the file):
   ```bash
   git clone https://github.com/iffaattar-07/GateZero.git
   ```
   Or download `index.html` directly from the GitHub repository.

2. **Navigate to the project directory**:
   ```bash
   cd GateZero
   ```

3. **Open `index.html` in a browser**:
   - Double-click `index.html` to open in your default browser, OR
   ```bash
   open index.html      # macOS
   xdg-open index.html  # Linux
   start index.html     # Windows PowerShell
   ```

4. **Start playing**:
   - Click or tap the canvas, or press **Space** or **Enter** to begin
   - Use **A/D** keys or **Arrow Left/Right** to aim the gate
   - Guide "data" packets through the gate; avoid "malware" packets

### Configuration

No configuration files or environment variables are required. The game is fully self-contained in `index.html`. If you wish to customize:

- Change colors by editing the hex values in the `<style>` tag (e.g., `BG='#0a2260'`, `LN='#cfe3ff'`)
- Adjust difficulty by modifying `RR=.42` (ring radius) or `CR=.1` (core radius) in the `<script>` tag
- Change key bindings by editing the `keydown`/`keyup` event listeners (lines 126-129 of `index.html`)

## Usage

Practical examples, commands, and workflows grounded in the actual code:

### Controls

| Action | Control |
|---|---|
| Start / Reboot game | Click / tap canvas, or press **Space** or **Enter** |
| Aim gate left | Press **A** or **Arrow Left** |
| Aim gate right | Press **D** or **Arrow Right** |
| Haptic vibration (on hit) | Automatically enabled; uses `navigator.vibrate(70)` (line 51 of `index.html`) |

### Gameplay Walkthrough

1. **Menu state**: Read the instructions — "let the data in. keep the malware out." Three options are shown: **data**, **malware**, **key**. Press Space/Enter to "boot" the game.
2. **Play state**: Drag/move to aim the gate. Data packets (cyan/AMB color) must pass through the gap. Malware packets (pink/MAL color) must be avoided. Delivering packets increases your score and multiplier.
3. **Game Over state**: Your score, packets delivered, and peak multiplier are displayed. Press Space/Enter or tap to reboot.

### Score Breakdown (as coded)

- **Data packets** (k=0): +2 points each, contributes to multiplier
- **Malware packets** (k=1): Lose 1 life; core hit when lives reach 0 triggers game over
- **Core recovery** (k=2): Restores 1 life, +50 points
- **Multiplier**: Increases with streak; displayed as "xN" in HUD
- **Uptime**: Survival time in minutes:seconds format (displayed via `tm` timer)
- **Best score**: Persisted in `localStorage`, updated when new high score is achieved (line 16)

### Live Demo URL

Open `index.html` directly from the repository — no deployment, no server, no build step required. The file runs identically whether opened via `file://` protocol or served over HTTP. Zero external network requests at any time.

## Folder Structure

A clean overview of the main files and directories in the repository:

```
GateZero/
├── index.html         # Full game: HTML5 + inline CSS + inline JavaScript (11.2 KB)
├── README.md          # Project documentation
├── LICENSE            # MIT license
└── .gitignore         # OS/editor/temp file exclusions
```

**No subdirectories**, no `assets/` folder, no `build/` output, no `node_modules/`, no configuration files. The entire project consists of four files in the repository root.

## Status / Roadmap & Contributing

### Current State

- **Completed** — fully playable minimalist game within 100 KB hackathon constraint
- **Constraint met**: 11.2 KB total size (well under 102.4 KB limit); 100% offline; zero external network/API/CDN requests
- **Platform**: Tested in modern browsers with Canvas 2D and Web Audio API support

### Roadmap

No further development planned for the base game — the project meets the hackathon requirements as a single standalone 11.2 KB offline game. Potential within-constraint enhancements (if desired):

- Additional sound wave types (sine wave)
- Color palette variations (edit hex values in the `<style>` tag)
- Minor UI tweaks
- New particle types or visual effects (must stay within 102,400 byte limit)

**Do not add external frameworks (React, Vue, Three.js, etc.), external fonts, or online API calls — these would violate the 100 KB offline constraint.**

### Contributing

Since this is a minimal hackathon submission focused on the 100 KB constraint:

1. Fork the repository
2. Make changes that stay within the 102,400 byte total limit (measure with `wc -c index.html`)
3. Ensure zero external CDN/API dependencies are added
4. Submit a pull request with a clear description of the change

**Ideas for within-constraint enhancements**:
- Additional sound wave types (sine, custom waveforms)
- Color palette variations (edit hex values)
- Minor UI tweaks
- New particle types or visual effects

All contributions must respect the core constraint: the entire packaged product (HTML + CSS + JS combined) must weigh under 100 KB and run 100% offline with zero external network/API/CDN requests.

## License

MIT License

Copyright (c) 2026 GateZero

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
