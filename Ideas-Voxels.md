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
