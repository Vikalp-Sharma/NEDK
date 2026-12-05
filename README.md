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

### An Endless Runner for a 3.2" Raspberry Pi Touchscreen (`nedk.py`)

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Pygame](https://img.shields.io/badge/Pygame-2.x-05EAD1?style=for-the-badge&logo=pygame)](https://www.pygame.org/)
[![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-320x180%20Touch-C51A4A?style=for-the-badge&logo=raspberrypi)](https://www.raspberrypi.com/)
[![License](https://img.shields.io/badge/License-All%20Rights%20Reserved-red?style=for-the-badge)](LICENSE)

</div>

---

## Overview

**Neon Runner** (`nedk.py`) is a self-contained single-file endless runner engineered for a `320 × 180` touchscreen attached to a Raspberry Pi (and desktop play during development). Everything — runners, animations, glowing obstacles, city skyline parallax, and particle bursts — is drawn procedurally in Pygame with zero external image or sprite assets.

---

## Features

- **4 Playable Characters**: Duck, Frog, Robot, and Cat with procedural idle/run/death animations
- **5 Hazard Types**: Ground spikes, ceiling spikes, gap pillars, pulsing laser gates (with warning telegraph phase), and high-speed lane missiles
- **Guaranteed Passable Spawns**: Safe-lane overlap validator ensures at least one navigable lane stays open
- **Touch & Dev Controls**: Dedicated `FINGERDOWN`/`FINGERUP` touch handling (SDL mouse-touch synthesis disabled to prevent double jumps), plus keyboard/mouse fallback
- **Zero External Assets**: Procedural vector graphics, glowing neon effects, particles, and floating popups

---

## Controls

| Input | Zone | Action |
|---|---|---|
| Tap / swipe up | Upper half | **Jump** (move up one lane) |
| Tap / swipe down | Lower half | **Duck** (move down one lane) |
| `↑` Arrow | Keyboard | Jump |
| `↓` Arrow | Keyboard | Duck |
| `Esc` | Keyboard | Return to main menu |
| Character Select | Tap item / outside | Select runner or tap outside cards to return |

---

## Quickstart

```bash
pip install -r requirements.txt
python3 nedk.py
```

When neither `DISPLAY` nor `WAYLAND_DISPLAY` is set on Linux (e.g., direct Pi framebuffer/KMS console boot), `nedk.py` automatically launches fullscreen borderless at `320 × 180`.

---

## License

Copyright (c) 2026 Vikalp Sharma. **All Rights Reserved.**  
Strict No-Copy Proprietary License — copying, redistribution, modification, or derivative use is strictly prohibited without prior written permission. See [`LICENSE`](LICENSE).
