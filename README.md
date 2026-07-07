# DANGER ZONE

A single-file homage to Atari's 1980 vector-graphics arcade tank game, built
with HTML5 and Three.js. Everything — geometry, HUD, and synthesized WebAudio
sound — lives in one `index.html`.

**[▶ Play it now](https://thoracle.github.io/danger-zone/)**

![Danger Zone gameplay — enemy tank in the sights](screenshot.png)

## Controls

| Input | Action |
|---|---|
| `W` / `↑` | Forward |
| `S` / `↓` | Reverse |
| `A` `D` / `←` `→` | Rotate |
| `Space` or click | Fire |
| `Enter` | Start / restart |

## Features

- Green phosphor wireframe vector look with CRT scanlines and vignette
- Jagged mountain horizon, erupting volcano, crescent moon
- Sweep radar with enemy blips and direction warnings
- Tanks (1000), missiles (2000), supertanks (3000), off-radar saucers (5000)
- Missiles attack head-on; saucers announce themselves with a warble
- Distance depth-cueing (nearer objects render brighter, as in the original)
- Enemy tanks delivered by dropship — a nod to Battlezone II (1999)
- All sound effects synthesized live with WebAudio; no assets, no build step
- Bonus life at 15,000 points; high score persists in localStorage

## Running locally

Open `index.html` in a browser (internet needed for the Three.js CDN import),
or serve the folder: `python3 -m http.server`.
