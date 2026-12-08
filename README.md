# Neon Harbor City — 3D City Explorer

A procedurally generated 3D city you can walk, fly and explore in the browser.
Built with a **hand-rolled WebGL renderer** (no libraries) in a **single
`index.html`** with **zero external dependencies** — it runs offline and from
any static host.

## How to explore

Open `index.html` in a browser (or serve the folder, see below) and press
**Start Exploring**. You begin on the waterfront promenade. Wander the streets,
follow the ★ markers on the minimap, and find all **6 landmarks**:

| Landmark | Where |
|---|---|
| ★ Central Tower | Downtown — the tallest spire |
| ★ Harbor Museum | Old Town (northwest) |
| ★ Union Station | Uptown (northeast) |
| ★ Skyline Arena | Harbor District (southeast) |
| ★ Willow Park | Garden District (west) |
| ★ Neon Harbor | The waterfront (south) |

Walk up to a landmark (or press **E** / click near one) to read its info card.
The HUD shows your current district and compass heading as you move.

## Controls

| Input | Action |
|---|---|
| **W A S D** / arrow keys | Move |
| **Mouse** (pointer lock) | Look around |
| **Shift** | Sprint |
| **F** | Toggle fly mode |
| **Space / C** | Fly up / down |
| **E** or click | Read a nearby landmark |
| **N** | Day / night toggle (windows light up at night) |
| **M** | Ambient city sound on/off |
| Touch: left stick | Move |
| Touch: drag right side | Look around |
| On-screen buttons | Fly, Night, Sound |

## Features

- **Procedural city** — seeded generation: 9×9 block grid, 130+ buildings with
  varied heights/colors, downtown towers that taper toward the suburbs,
  4 parks with trees, street lamps, a harbor waterfront, and moving traffic
  (26 cars on real avenues).
- **Custom WebGL engine** — merged static geometry (one draw call for the whole
  city), procedural window grids in the fragment shader with per-building
  lit-window patterns at night, distance fog, Lambert lighting, road markings
  and sidewalks drawn in the ground shader, capped pixel ratio, resize-safe.
- **Day/night cycle** — smooth transitions: sky, fog, sun/moon light, and
  glowing windows + lamps after dark.
- **Real collision** — circle-vs-AABB resolution (multi-pass) so you can walk
  streets and alleys without clipping through buildings; fly mode lifts you
  over the rooftops.
- **Exploration HUD** — live minimap with landmark stars and player arrow,
  compass with heading degrees, district names (Downtown, Old Town, Uptown,
  Garden District, Harbor District, Waterfront), landmark info cards with a
  6-landmark discovery counter.
- **Ambient audio** — gentle WebAudio city hum (starts only after you press
  the sound button; mutable).
- **Mobile friendly** — virtual joystick + drag-look touch controls.

## Run locally

```bash
cd city-explorer
python3 -m http.server 8000
# open http://localhost:8000
```

Or simply open `index.html` directly in a browser — everything is inline.

## Tests

```bash
node tests/sim-test.js      # 17 headless tests of the shipped core logic
node tests/render-shot.js   # software-renders a proof frame to tests/screenshot.png
```

The tests load the actual core code out of `index.html` and verify city
generation determinism, non-overlapping buildings, collision, movement math,
fly mode, traffic, landmark proximity, and zero external dependencies —
including an 8,000-step random-walk simulation proving the player can never
penetrate a building.
