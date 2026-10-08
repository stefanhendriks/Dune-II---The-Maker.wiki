Back to [Ideas](Ideas)

## The idea

Transform the game to voxels: every pixel becomes a voxel, giving "true 3D" in a pixel-like world. From the default camera it should look exactly like the game does now. The effect shows when you start rotating (impossible now) or zooming.

**Verdict:** feasible, but a big project. "Every pixel becomes a voxel" does not give you 3D on its own; that is where the real work is.

## What works in our favour

- **All drawing goes through one place.** The actual `SDL_RenderTexture` calls live in `SDLDrawer.cpp` (plus 2 in `cGame_logic.cpp`). The ~30 drawers talk to that layer, not to SDL directly, so a different renderer could be put behind it.
- **Zoom already exists** in `cMapCamera`, `cMapDrawer` and `cUnitDrawer`.
- **Game logic is independent of rendering.** The map is a flat cell grid and units have positions; the simulation would stay untouched.

## The core problem: sprites contain no depth

A Dune II sprite is a picture of a 3D object seen from one fixed angle. Turning each pixel into a voxel gives a **cardboard cutout**: one voxel thick, standing in a 3D world. Identical from the default angle (which is what we want), but rotate the camera 30 degrees and it is obviously flat.

Units make it worse: they are drawn as **8 (or more) pre-rendered facings**. A voxel tank must be **one model that rotates**, not 8 cutouts. So real 3D models cannot be derived from the existing sprites; someone has to build them.

## Options, cheapest first

| Option | Effort | Result |
|---|---|---|
| **A. Fake it:** map as a tilted 3D plane, sprites as camera-facing billboards (Doom style) | Weeks | Free zoom and camera tilt; units still look 2D. Most "wow" per effort |
| **B. Extruded terrain:** voxelize terrain tiles with height per terrain type (rock high, sand low, spice flat). Units/buildings stay billboards | 1 to 3 months | Arrakis gets real relief. The terrain tile set is small and repetitive, so doable |
| **C. Full voxel:** hand-made voxel models (e.g. MagicaVoxel) for every unit, building and turret, plus a new renderer | 6+ months, mostly art | The true version of the idea. Art is the bottleneck, not code |

## Technical hurdles (all options)

- **SDL's 2D renderer cannot do this.** It needs OpenGL, Vulkan or SDL_GPU with a real 3D pipeline: a new renderer behind the `SDLDrawer` interface. UI (sidebar, menus, mentat) can stay 2D on top.
- **Mouse picking** currently converts screen coordinates to cells in 2D. With a rotatable camera this becomes ray casting.
- **Performance:** a 64x64 map at 32x32 px per cell is ~4M voxels for terrain alone. Needs greedy meshing or a raymarching shader, not a naive cube per pixel.
- **Effects** such as fog of war, shroud, particles, bullets and screen shake all assume 2D and each need converting.

## Suggested next step

A **spike of option A or B**: render only the map in 3D in a separate experimental game state, with heightmapped terrain and a tiltable camera. In 1 to 2 weeks this shows whether the effect is as cool as hoped, without touching the rest of the game. If it is, grow towards C step by step.

## Can we voxelize the existing gfx?

Research done together with the data repo (`Dune-II---The-Maker-Data`), read-only.

**Short answer:** partly automatic, partly hand work. Terrain is easy to automate, units can be carved roughly from their facings, structures need a human. Effects stay flat.

### What we have

All 170 in-world sprites in `data/` are 8-bit PNGs. Base tile is 32x32 px.

| Category | Files | Format | Views |
|---|---|---|---|
| Terrain | 9 files (`TERRAIN_*`), 104 tile variants (16-variant autotiling for rock/hill/spice/wall, 17 for mountain) | truecolor + alpha | top-down, painted shading |
| Units | ~22 active (+ ~9 pending) | indexed (palette swap for house colour) | 8 facings x N frames |
| Infantry | 7 files, all 256x128 | indexed | 8 facings x 4 pose frames, 32x32 |
| Turrets on units | only Tank and Siege Tank have a separate body + top | indexed | 8 facings |
| Structures | 16 types | indexed | **one fixed view**; extra frames are animation (e.g. Starport 24, Heavy Factory 22) |
| Defense turrets | `BUILD_TURRET`, `BUILD_RTURRET` | indexed | 8 facings (real rotation) |
| Effects | ~36 files (explosions, smoke, bullets) | truecolor + alpha | one view, 3 to 24 frames |
| Shadows | separate `*_SHADOW.png` files | truecolor + alpha | per sprite; none for infantry and sandworm |

**No depth information anywhere:** no height maps, no source 3D models, no side views. Hills and mountains are flat tiles with painted shading.

Helpful for voxels:
- **House colour is a palette swap**, not separate sprites. A voxel can keep its palette index, so recolouring keeps working the same way.
- **Shadows are separate layers.** In 3D we would drop them and let the renderer cast real shadows.
- **Facings are views from several angles.** That is exactly the input a visual-hull carver needs.

### Approach per category

**Terrain: automatic, easy.**
Give each terrain type a height (sand 0, spice 0, rock low, hill mid, mountain high) and extrude. Use the existing autotile bitmask (which neighbours are the same type) to slope the edges instead of making hard steps. Optionally add detail from the painted shading (luminance as a small height offset).
*Effort: days.* A Python script that turns the 104 tiles into voxel chunks.

**Units and infantry: semi-automatic, medium.**
**Visual-hull carving:** start with a solid block of voxels and, for each of the 8 facings, remove every voxel that falls outside the sprite's silhouette when seen from that angle. What remains is a 3D shape consistent with all 8 views; colour each voxel from the view that sees it best.
- 8 views from the same elevation is sparse, so expect blocky results. Concave parts (e.g. the space under a gun barrel) are not carved away, and thin parts can disappear.
- Tank and Siege Tank: carve body and turret separately, so the turret can still rotate.
- Infantry: 32x32 and tiny, so carving gives a few voxels' worth of soldier. Probably better hand-made, or kept as billboards.
- Animation frames (infantry walking, harvester) need a carve per frame or a different animation approach.
- Sandworm does not fit the facing grid and needs its own solution.
*Effort: 1 to 2 weeks* for the carver tool, then a manual clean-up pass per unit (e.g. in MagicaVoxel).

**Structures: manual, the most work.**
Only one fixed view, so carving is impossible. Options:
- Height from luminance/shading as a starting point, then hand-finish. Fast to start but looks like a relief, not a building.
- Hand-author 16 buildings in a voxel editor, using the sprite as a reference on the top face.
- Animated buildings (factories, starport, refinery, windtrap) complicate this: voxelize the idle frame and redo the animation as moving voxel parts or shader effects.
*Effort: weeks, mostly art.*

**Effects and bullets: don't voxelize.** Keep them as billboards/decals; they are flat by nature.

### Overall

| Category | Automatic? | Quality | Effort |
|---|---|---|---|
| Terrain | yes | good | days |
| Vehicles | carve + touch-up | rough to OK | 1 to 2 weeks tool + per-unit polish |
| Infantry | poor (too small) | billboards or hand-made | small, if billboards |
| Structures | no | needs a human | weeks of art |
| Effects | not needed | billboards | none |

This fits option **B** above nicely: voxel terrain is the cheap, automatic part and gives the biggest visual change. Units and buildings can start as billboards and be upgraded one by one.

### Possible next step

A small proof of concept outside the game: a Python script that (1) extrudes the terrain tiles and (2) visual-hull carves `UNIT_TANKBASE` from its 8 facings, exporting to `.vox` to inspect in MagicaVoxel. That answers "does carving look good enough?" in a day or two, before any engine work.
