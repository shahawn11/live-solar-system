# 🌌 Live 3D Solar System

A real-time 3D visualization of the solar system with accurate planetary positions computed from NASA JPL Keplerian orbital elements.

## Features

- **Real planetary positions** — Uses J2000 epoch Keplerian elements (accurate 1800–2050) to place all 8 planets and Earth's Moon at their true locations
- **NASA textures** — 2K equirectangular maps from Solar System Scope (CC BY 4.0)
- **Realistic lighting** — Sun-facing hemispheres are lit, dark sides stay dark
- **Real sidereal rotation** — Each planet rotates at its actual rate
- **Time controls** — Date picker to jump to any date, time warp slider (±365 days/sec)
- **Double-click to fly** — Double-click any planet to smoothly zoom in
- **Saturn's rings, Earth's Moon, correct axial tilts**

## Getting Started

```bash
# Any static file server works
python3 -m http.server 8080
# or
npx serve .
```

Then open `http://localhost:8080`.

## Controls

| Action | Input |
|--------|-------|
| Orbit | Left-drag |
| Pan | Right-drag / Ctrl+left-drag |
| Zoom | Scroll wheel |
| Fly to planet | Double-click |
| Change date | Date picker |
| Time warp | Slider (0 = frozen) |
| Reset to now | "Now" button |

## Data Sources

- **Orbital elements**: [NASA JPL — Approximate Positions of the Planets](https://ssd.jpl.nasa.gov/planets/approx_pos.html)
- **Textures**: [Solar System Scope](https://www.solarsystemscope.com/textures/) (CC BY 4.0)

## Tech

Single HTML file — Three.js loaded via CDN import map. No build step, no dependencies to install.

## License

MIT
