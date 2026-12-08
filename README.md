# Neon Harbor City

Every city has that one evening walk you never forget — down to the water,
past the lit windows, somebody's radio drifting out of a doorway. Neon Harbor
City is my attempt to bottle that walk.

I laid this little town out street by street, and I tried to give every
neighborhood its own character, the way real towns do. The Old Town is brick
and terracotta, all pitched roofs, chimneys, and shop awnings, with market
stalls along the sidewalk. Downtown is glass — towers with setbacks and gold
crowns, festival banners on the lamp posts, planters on the corners. Out by
the water it's warehouses with sawtooth roofs, stacked containers in five
colors, and two orange cranes, one of them forever mid-lift. The Garden
District keeps things low and leafy: hedges, blossom trees, and a gazebo in
Willow Park where the chess club hides from the rain. And at the east end of
the promenade there's a lighthouse — red and white bands, a keeper's cottage
next door. Come back after dark and its beam sweeps the whole bay.

It's one HTML file with a small WebGL renderer I wrote by hand. No libraries,
no downloads. Open it and you're standing on Harbor Avenue at the quay end,
the wide road running north to the tower, fishing boats bobbing behind you.

I built it for the make.fun bounty *"Build the best 3D city explorer"*, and
the brief I set myself was simple: make it feel like a place, not a demo.
So the museum has columns and a foghorn, the station clock is never late,
and there's one famous bench in Willow Park that couples fight over at
sunset.

## Taking the tour

Open `index.html` in a browser (or serve the folder — see below) and press
**Start Exploring**. You start on Harbor Avenue — follow it north past the
traffic lights at Central Avenue, or take the Harbor Ring Road around the
edge of town. The minimap draws the whole road network, and the ★ markers
lead to six landmarks tucked around town:

| Landmark | Where you'll find it |
|---|---|
| ★ Central Tower | Downtown — 64 metres, gold spire, you can't miss it |
| ★ Harbor Museum | Old Town, northwest — look for the columns |
| ★ Union Station | Uptown, northeast — arched roof, clock tower |
| ★ Skyline Arena | Harbor District, southeast — the oval ring |
| ★ Willow Park | Garden District, west — paths, blossom trees, gazebo |
| ★ Neon Harbor | The waterfront — walk east for the lighthouse |

Walk up to one (or press **E** nearby) and you'll get its little guidebook
card. The HUD keeps track of your district and heading, and the counter
quietly keeps score: 6/6 means you've seen the whole town.

My recommendation: find the tower while it's light, wander the Old Town
market stalls, then press **N** somewhere up high. The shopfronts glow, the
windows come on one by one, and the lighthouse starts its slow sweep.

## Controls

| Input | Action |
|---|---|
| **W A S D** / arrow keys | Move |
| **Mouse** (pointer lock) | Look around |
| **Shift** | Sprint |
| **F** | Toggle fly mode |
| **Space / C** | Fly up / down |
| **E** or click | Read a nearby landmark |
| **N** | Day / night — windows, shopfronts, and the lighthouse beam |
| **M** | Ambient city sound on/off |
| Touch: left stick | Move |
| Touch: drag right side | Look around |
| On-screen buttons | Fly, Night, Sound |

## How the town is put together

The layout is fixed by a seed, so it's the same town on every visit — the
same crooked corner in the Old Town, the same twin towers downtown holding
hands across a skybridge. A 9×9 grid of blocks holds 160-odd buildings,
each standing on its own foundation slab with a plinth band and front
steps, so nothing floats. Footprints wobble a little, the way hand-placed
things do: some buildings grow an L-shaped wing, downtown pairs share a
crown, and rooftops collect water towers, AC boxes, and antennas.

The town stands on real ground, too. A stone quay wall and a sandy shore
run along the harbor edge where the land meets the water, low grassy hills
rise beyond the ring road, and the surfaces change as you walk — sidewalk
slabs with seams, tiled plazas by the tower and the station, packed dirt
in the harbor yard, grass in the four parks. Block interiors are grass
and warm earth between the buildings, and the colors stay true in the
browser — the ground is lit neutrally so nothing washes out to sky blue.
Walking stops at the shore (the lighthouse pier and the ring causeway
stay walkable); only flying takes you out over the water.

And it has proper roads now. Harbor Avenue and Central Avenue cross near
the tower — four lanes each, planted medians with refuge islands where the zebra
crossings pass through, raised sidewalks, gutters, grass verges, street-name signs, and
shopfronts turned to face the avenue. The Harbor Ring Road loops around
the edge with guardrails, overhead sign gantries, sloped ramps, and a
causeway stretch over the harbor water on stone piers. Thirty-six cars
drive on the right — quick on the ring, steady on the avenues, ambling on
the side streets — and the traffic lights at the avenue crossings run a
14-second cycle that the cars genuinely obey: they brake to a stop on red
and pull away on green. Seven boats drift and bob on the harbor swell,
and clouds slide slowly over the rooftops.

Walk into a wall and you'll stop — collision is resolved properly, circle
against each building's footprint, so alleys and sidewalks behave. Fly mode
lifts you over the rooftops when you want the postcard view.

Under the hood, the whole static town — every roof, awning, bench, container,
and crane — is merged into a single draw call. Windows are drawn in the
fragment shader, and each district gets its own rhythm: tight glass grids
downtown, smaller warm panes in the Old Town, sparse high windows on the
warehouses. Ground floors get shopfront glass and a stripe of sign color
that glows after dark. The ground shader paints the surfaces — slabs,
plazas, dirt, quay stone, sand, street asphalt, boardwalk planks — while
the avenues, ring road, medians, crossings, guardrails, and signs are
merged geometry on top. Traffic lights are drawn per frame so their lamps
follow the cycle — bigger discs facing each approach, with a soft halo
on the active color — and the lighthouse beam is a warm additive cone
that fades along its length, and car headlights glow after dark. There's distance fog, simple
Lambert lighting, a capped pixel ratio so phones don't melt, and a gentle
WebAudio city hum if you turn the sound on (it only ever starts after you
ask it to).

## Running it locally

```bash
cd city-explorer
python3 -m http.server 8000
# open http://localhost:8000
```

Or just open `index.html` directly — everything is inline.

## Tests

The town layout, movement, collision, traffic, and boats live in a DOM-free
script block, so the test suite loads the actual shipped code out of
`index.html` and exercises it headlessly:

```bash
node tests/sim-test.js      # 39 tests of the shipped core logic
node tests/render-shot.js   # software-renders a proof frame to tests/screenshot.png
```

The suite checks that the layout is stable for a given seed, that no two
buildings overlap (L wings and twin towers included), collision push-out,
walk/sprint/fly math, traffic and boat wrapping, landmark proximity, and an
8,000-step random-walk simulation proving the player can never end up inside
a building. The roads and ground get their own checks: the avenue lane
counts, the ring loop closing on itself, proof that no building intrudes on
the avenue or ring corridors, a car braking to a stop at a red light and
pulling away on green, highway cars outpacing avenue and street cars, the
shoreline/quay/hills data, a foundation under every building, and the
minimap's road data. It also checks the things that make the town feel like a town:
downtown really does tower over the Old Town, the brick palette really is
redder than the glass, every landmark has its own silhouette, and the
benches, stalls, hedges, and cranes are all where they should be. That
random-walk test caught a real corner-case bug during development, which is
exactly what it's for.

## License

Original code, written for this bounty. MIT-style use is fine. If you build
your own town with it, send a postcard.
