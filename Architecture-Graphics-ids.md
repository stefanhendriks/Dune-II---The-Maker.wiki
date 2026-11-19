Back to [Architecture](Architecture)

Origin: [#1771](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1771) (typed asset id migration for `Graphics`). Status: **done**, merged in PRs [#1772](https://github.com/stefanhendriks/Dune-II---The-Maker/pull/1772), [#1774](https://github.com/stefanhendriks/Dune-II---The-Maker/pull/1774), [#1775](https://github.com/stefanhendriks/Dune-II---The-Maker/pull/1775), [#1778](https://github.com/stefanhendriks/Dune-II---The-Maker/pull/1778) to [#1783](https://github.com/stefanhendriks/Dune-II---The-Maker/pull/1783).

## Why

Graphics used to be addressed by a bare `int` index into a `.dat` pack, with `constexpr int` constants from generated headers (`gfxdata.h` and friends). Any `int` could be passed by accident, and some code did arithmetic on indices (`PROGRESS001 + n`, `STAT12 - frame`).

## How it works now

- `SurfaceID` and `TextureID` are distinct typed ids, modelled on `AudioID`, with an `invalid` value.
- `Graphics::getTextureID("NAME")` / `getSurfaceID("NAME")` resolve a pack file name to an id once, the same way `AudioContext::indexOf` does for sound. The caller keeps the id and calls `getTexture(id)` / `getSurface(id)`.
- The code that asks for a graphic owns its name. There is no central names header.
- Animations use tables of ids instead of index arithmetic. Video frames go through `getFrameTexture(int frameNumber)`, the one remaining `int` on `Graphics`.
- Terrain types are plain game constants in `TerrainTypes.hpp`, not graphics ids.
- A missing name is logged at runtime ("not found in the graphics pack") and yields the `invalid` id.

## Checks

`test_GfxNameConstants` checks that every entry of the four packs resolves by its own name to its own index, and that the terrain constants match the terrain sprites.

## Trade-off

Names are strings at the call site, so a typo is a runtime log line, not a compile error. The pack test covers the pack, not the names in the code. A script that checks code names against the packs would close that gap (idea, no ticket).

## Rules

Coding rules live in the repo: [`.claude/rules/architecture-direction.md`](https://github.com/stefanhendriks/Dune-II---The-Maker/blob/master/.claude/rules/architecture-direction.md).
