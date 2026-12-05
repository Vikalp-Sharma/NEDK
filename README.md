<div align="center">

```text
███╗   ██╗███████╗ ██████╗ ███╗   ██╗
████╗  ██║██╔════╝██╔═══██╗████╗  ██║
██╔██╗ ██║█████╗  ██║   ██║██╔██╗ ██║
██║╚██╗██║██╔══╝  ██║   ██║██║╚██╗██║
██║ ╚████║███████╗╚██████╔╝██║ ╚████║
╚═╝  ╚═══╝╚══════╝ ╚═════╝ ╚═╝  ╚═══╝
██████╗ ██╗   ██╗███╗   ██╗███╗   ██╗███████╗██████╗
██╔══██╗██║   ██║████╗  ██║████╗  ██║██╔════╝██╔══██╗
██████╔╝██║   ██║██╔██╗ ██║██╔██╗ ██║█████╗  ██████╔╝
██╔══██╗██║   ██║██║╚██╗██║██║╚██╗██║██╔══╝  ██╔══██╗
██║  ██║╚██████╔╝██║ ╚████║██║ ╚████║███████╗██║  ██║
╚═╝  ╚═╝ ╚═════╝ ╚═╝  ╚═══╝╚═╝  ╚═══╝╚══════╝╚═╝  ╚═╝
```

# NEDK — Neon Runner

*Single-file procedural **60 FPS arcade endless runner** tuned specifically for a **3.2" (`320 × 180`) Raspberry Pi touchscreen**.*

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)](nedk.py)
[![Pygame](https://img.shields.io/badge/Pygame-2.x-05EAD1?style=for-the-badge&logo=pygame)](requirements.txt)
[![Target](https://img.shields.io/badge/Display-320x180%20Touchscreen-C51A4A?style=for-the-badge&logo=raspberrypi&logoColor=white)](#quickstart)
[![License](https://img.shields.io/badge/License-All%20Rights%20Reserved-red?style=for-the-badge)](LICENSE)

[TL;DR](#tldr) • [Features](#features) • [Game Architecture](#game-architecture) • [Hazards](#hazard-types) • [Controls](#controls) • [Quickstart](#quickstart) • [License](#license)

</div>

---

## TL;DR

**Neon Runner (`nedk.py`)** packs 4 animated runners, 5 hazard archetypes, synth sound/particles, and responsive touch lane switching into **one standalone Python script** with zero image or audio asset files.

- **Pi Touchscreen Native**: Locks cleanly to `320 × 180` (`SDL_MOUSE_TOUCH_EVENTS=0` disables OS mouse-touch double-jumps) and switches to borderless fullscreen automatically when launched outside X11/Wayland.
- **Fair Procedural Spawner**: Validates `o.safe` lane overlap and missile overtake clearances before spawning hazards, with fair laser telegraph warmups (`beam=False` initially).
- **One dependency**: Install `pygame` from [`requirements.txt`](requirements.txt) and run `python3 nedk.py`.

---

## Features

- **4 Procedural Runners**: Duck, Frog, Robot, and Cat with dynamic run, jump, dodge, and death frames rendered via vector primitives
- **Fair Lane-Safe Hazard Generator**: Checks open lane paths (`safe`) and missile closure rates before placing obstacles
- **Telegraphed Laser Gates**: `OBS_LASER` always spawns inactive with a visual warning telegraph (`beam=False`) before firing
- **Touch + Desktop Play**: Dedicated `FINGERDOWN`/`FINGERUP` gesture tracking plus arrow keys & mouse fallback during desktop development
- **Zero External Assets**: Procedural neon city skyline parallax, glows, screen shake, particle sparks, and floating dodge popups

---

## Game Architecture

```mermaid
flowchart LR
    Input["Touch (FINGERDOWN) / Keyboard (Up/Down/Esc)"] --> State{"Game State"}
    State -->|"ST_MENU"| Sel["4-Character Carousel + High Score"]
    State -->|"ST_PLAYING"| Loop["3-Lane Physics + Procedural Hazard Validator"]
    Loop -->|"Clean Avoid"| Score["+Dodge Popups & Speed Scaling"]
    Loop -->|"Collision"| Over["ST_GAMEOVER + Runner & Particle FX"]
```

---

## Hazard Types

| Hazard | Behavior & Fairness Guard |
| :--- | :--- |
| **Ground Spike** | Blocks bottom lane; cleared by shifting/jumping upward |
| **Ceiling Spike** | Blocks upper lane; cleared by shifting/ducking downward |
| **Gap Pillar** | Requires timing a specific lane opening |
| **Laser Gate (`OBS_LASER`)** | Spawns in telegraph-off state (`beam=False`) with clamped emitters before pulse activates |
| **Lane Missile** | Fast-moving horizontal hazard; spawner blocks impossible multi-lane overtakes |

---

## Controls

| Input | Zone / Key | Action |
| :--- | :--- | :--- |
| **Touchscreen** | Tap / swipe upper half | Move up one lane (**Jump**) |
| **Touchscreen** | Tap / swipe lower half | Move down one lane (**Duck**) |
| **Keyboard** | `↑` / `↓` Arrows | Switch lanes during `ST_PLAYING` |
| **Keyboard** | `Esc` | Return cleanly to menu |
| **Menu / Select** | Tap card or tap outside | Pick character or dismiss selector |

---

## Quickstart

```bash
git clone https://github.com/Vikalp-Sharma/NEDK.git
cd NEDK
python3 -m pip install -r requirements.txt
python3 nedk.py
```

When launched directly on a Raspberry Pi console without `DISPLAY` or `WAYLAND_DISPLAY`, `nedk.py` automatically targets borderless fullscreen at `320 × 180`.

---

## Repository Structure

```text
NEDK/
├── nedk.py            # Complete procedural game, renderer, SFX & touch input loop
├── requirements.txt   # Pygame runtime requirement
├── README.md          # Documentation
└── LICENSE            # Proprietary All-Rights-Reserved license
```

---

## License

Copyright (c) 2026 Vikalp Sharma. **All Rights Reserved.**  
Strict No-Copy Proprietary License — copying, redistribution, modification, or derivative use is strictly prohibited without prior written permission. See [`LICENSE`](LICENSE).
