# Solar System — Interactive 3D Explorer

An interactive 3D solar system visualization built with Three.js, featuring real NASA textures, smooth camera controls, and detailed scientific data for all planets and their moons.

## Live Demo

**[https://anup0022.github.io/solar-system-3d/](https://anup0022.github.io/solar-system-3d/)**

## Features

- Real NASA texture maps for all planets, moons, and the Sun
- Smooth orbital camera with inertia and touch support
- Click any planet to fly in and view detailed info
- Scientific data: mass, diameter, gravity, temperature, orbital period, and more
- Detailed moon information with discoverer, scientific names, and key facts
- Saturn rings, Earth cloud layer, and atmospheric glow effects
- Sun bloom/glow using UnrealBloomPass post-processing
- Orbit lines and planet/moon labels
- Speed control slider (0x – 5x)
- Fully responsive: desktop, tablet, and mobile
- Keyboard shortcuts (1–9 for planets, Escape to reset, Space to pause)

## Tech Stack

- Three.js (r160) with ES module imports
- EffectComposer with UnrealBloomPass and ACES Filmic tone mapping
- Pure HTML/CSS/JS — no build tools required
- GitHub Pages for hosting

## Controls

| Action | Desktop | Mobile |
|--------|---------|--------|
| Orbit | Drag | Swipe |
| Zoom | Scroll | Pinch |
| Select planet | Click | Tap |
| Reset view | Escape / Reset button | Reset button |
| Pause/Play | Spacebar | Speed slider |

## Run Locally

```bash
# Clone the repo
git clone https://github.com/anup0022/solar-system-3d.git
cd solar-system-3d

# Serve with any static server
python3 -m http.server 8765

# Open http://localhost:8765
```

## License

MIT
