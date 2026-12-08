# Neon Harbor City

Every city has that one evening walk you never forget — down to the water,
past the lit windows, somebody's radio drifting out of a doorway. Neon Harbor
City is my attempt to bottle that walk. It's a small procedurally generated
3D city you can wander on foot or drift over in fly mode, built with a
hand-rolled WebGL renderer in a single HTML file. No libraries, no downloads:
open it and you're standing on the promenade.

It was made for the make.fun bounty *"Build the best 3D city explorer"*, and
the brief I set myself was simple: make it feel like a place, not a tech demo.
So the streets have names for their neighborhoods, the museum has a foghorn,
and the station clock is never late.

## Taking the tour

Open `index.html` in a browser (or serve the folder — see below) and press
**Start Exploring**. You begin on the waterfront promenade with the whole
skyline in front of you. From there, follow the ★ markers on the minimap.
There are six landmarks worth finding:

| Landmark | Where you'll find it |
|---|---|
| ★ Central Tower | Downtown — you can't miss the spire |
| ★ Harbor Museum | Old Town, northwest |
| ★ Union Station | Uptown, northeast |
| ★ Skyline Arena | Harbor District, southeast |
| ★ Willow Park | Garden District, west |
| ★ Neon Harbor | The waterfront, south — right where you started |

Walk up to one (or press **E** nearby) and you'll get its little guidebook
card. The HUD keeps track of which district you're in and which way you're
facing, and the discovery counter quietly keeps score: 6/6 means you've seen
the whole town.

My personal recommendation: find the tower first while it's light, then hit
**N** somewhere up high and watch the windows come on.

## Controls

| Input | Action |
|---|---|
| **W A S D** / arrow keys | Move |
| **Mouse** (pointer lock) | Look around |
| **Shift** | Sprint |
| **F** | Toggle fly mode |
| **Space / C** | Fly up / down |
| **E** or click | Read a nearby landmark |
| **N** | Day / night — the windows light up after dark |
| **M** | Ambient city sound on/off |
| Touch: left stick | Move |
| Touch: drag right side | Look around |
| On-screen buttons | Fly, Night, Sound |

## How the city is put together

The city is generated from a seed, so it's the same town every visit: a 9×9
grid of blocks, 130-odd buildings that grow taller toward downtown and taper
off toward the edges, four parks with trees, street lamps along the avenues,
a harbor to the south, and 26 cars actually driving the streets. Walk into a
building and you'll stop — collision is resolved properly, circle against
each building's footprint, so alleys and sidewalks behave. Fly mode lifts you
over the rooftops when you want the postcard view.

Under the hood it's a small custom WebGL engine. The whole city is merged
into a single draw call, and the windows are procedural, drawn in the
fragment shader with a per-building pattern so no two facades light up quite
the same way at night. Roads, sidewalks, and dashed center lines live in the
ground shader. There's distance fog, simple Lambert lighting, a capped pixel
ratio so phones don't melt, and a gentle WebAudio city hum if you turn the
sound on (it only ever starts after you ask it to).

## Running it locally

```bash
cd city-explorer
python3 -m http.server 8000
# open http://localhost:8000
```

Or just open `index.html` directly — everything is inline.

## Tests

The core logic (city generation, collision, movement, traffic, landmarks)
lives in a DOM-free script block, so the test suite loads the actual shipped
code out of `index.html` and exercises it headlessly:

```bash
node tests/sim-test.js      # 17 tests of the shipped core logic
node tests/render-shot.js   # software-renders a proof frame to tests/screenshot.png
```

The suite checks generation determinism, that no two buildings overlap,
collision push-out, walk/sprint/fly math, traffic wrapping, and landmark
proximity — including an 8,000-step random-walk simulation proving the
player can never end up inside a building. That last test caught a real
corner-case bug during development, which is exactly what it's for.

## License

Original code, written for this bounty. MIT-style use is fine. If you build
your own town with it, send a postcard.
