Back to [Design](Design)

Design notes for [#79 Save / load Game](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/79) (milestone v1.0.0).

> Save/load using a 'snapshot' of the game. Store it in a format that is 'easy' readable; ie a JSON or INI format is fine. This will be superseded by an 'event' mechanism later.

This page is a first analysis of how a snapshot could be saved and loaded, based on the code as of October 2026. Nothing is implemented yet.

## Good news: the world is already "serializable-shaped"

- **Objects reference each other by index, not by pointer.** A unit stores `iAttackUnit`, `iAttackStructure`, `iCarryAll`, `iStructureID`, `willBePickedUpBy`, etc. as `int` ids into the unit and structure arrays. If a snapshot keeps every object in **the same array slot**, all cross-references survive a save/load without any fix-up.
- **Randomness goes through one place.** Almost all random calls use `RNG::rnd` and friends, backed by a `std::mt19937`. The generator state can be written to and read from a stream, so after loading the game continues with the same random sequence.
- **Static type data is not game state.** `cUnitInfos`, `cStructureInfos`, `cBulletInfos`, etc. come from `game.ini` and do not need to be saved, only identified (see Versioning).
- **The scenario INI already describes a world.** Scenario files define map, players, units and structures, and the existing loader builds a game from them. That gives a cheap first step (Phase 1 below).

## What a snapshot must contain

| Area | Where | What to save |
|---|---|---|
| Game / mission | `cGame` | game mode (campaign/skirmish), mission & region, house, win/lose conditions, game time, game speed, reinforcements still to come, mission stats |
| Map | `cMap`, `cCell` | per cell: terrain type and tile, spice amount, health / smudge, unit and structure ids, visibility / shroud **per player** |
| Players | `cPlayer` | house, team, credits, power, upgrade levels, statistics, notifications that still matter |
| Production | `cItemBuilder`, `cBuildingList(Item)`, `cOrderProcesser` | queue per factory: item, progress, times to build, paused, "place it" / "deploy it" state, starport orders and frigate timer |
| AI | `cPlayerBrainCampaign`, `cPlayerBrainSkirmish`, `cPlayerBrainSandworm`, `cPlayerBrainMission` | brain state + think state, economy state, base plan (`m_myBase`), build orders, missions with their state and assigned units, discovered enemy cells |
| Units | `cUnit` | type, player, cell + sub-cell position, hit points, facings, action / intent, targets (ids), goal cell, harvester credits, carry-all transfer state, experience, all `cTimer`s, group membership |
| Structures | `cAbstractStructure` + subclasses | type, player, cell, hit points, rally point, primary flag, animation frame, plus **subclass state** (refinery: harvester inside; repair facility: unit inside; palace: super weapon timer; turrets: facing / target; starport: frigate) |
| Bullets | `cBullets` | in-flight projectiles (type, owner, position, target), so a rocket in the air still lands |
| RNG | `RNG` | `std::mt19937` state |
| Camera (nice to have) | `cMapCamera` | position + zoom, viewport bookmarks |

### Safe to skip (rebuilt on load)

- **Particles** (smoke, explosions): cosmetic. Exception: particles bound to a unit (`boundParticleId`) must be cleared/re-created consistently.
- **Path caches**: set `bCalculateNewPath = true` and let units recalculate.
- **Mouse, selection, hover, UI state**, message bar, sounds playing.
- **Derived data** that can be recomputed from the world: sidebar list availability (from structures), power totals, unit/structure counters. Prefer recomputing over saving, so the two can never disagree.

## Format

Both formats from the ticket work; JSON is the better fit:

- **JSON**: nested data (a brain with missions with unit lists, a factory with a queue) maps naturally. Needs a library; [nlohmann/json](https://github.com/nlohmann/json) is header-only and C++-friendly. Human-readable, diff-able.
- **INI**: matches the existing scenario files, but `cIniFile` is read-only today and INI gets awkward for lists inside lists (missions, build queues, paths). Fine for Phase 1, not for a full snapshot.

Sketch of the shape:

```json
{
  "version": 1,
  "gameIniHash": "…",
  "game":    { "mode": "skirmish", "mission": 0, "timeMs": 754300, "rng": "…" },
  "map":     { "width": 64, "height": 64, "cells": [ … ] },
  "players": [ { "id": 0, "house": "ATREIDES", "credits": 1250, "brain": { … }, "builders": [ … ] } ],
  "units":   [ { "slot": 12, "type": "TANK", "player": 0, "cell": 1033, "hp": 180, "attackUnit": -1, "timers": { … } } ],
  "structures": [ { "slot": 3, "type": "REFINERY", "player": 0, "cell": 902, "hp": 450, "extra": { "unitInside": 7 } } ],
  "bullets": [ … ]
}
```

Note `"slot"`: objects are restored into the exact array index they had, which keeps all id references valid.

## How it would fit in the code

1. **Per-class save/load methods.** Each stateful class gets something like `void save(Json&) const` and `void load(const Json&)`. Structures are polymorphic: the base class saves the common fields and calls a virtual hook for subclass extras.
2. **One `SaveGame` (or `GameSnapshot`) class** that walks `cGame`'s members in a fixed order and writes the file; the reverse for loading. No `c` prefix (naming convention for new classes).
3. **Loading reuses mission setup.** Load = run the same initialisation as starting a mission (`missionInit()`, `setupPlayers()`) to get a clean world with all subsystems wired, then fill it from the snapshot instead of from a scenario, then recompute derived data, then switch to the playing state.
4. **UI**: Save / Load entries in the in-game options menu and main menu; files in a `saves/` folder next to `settings.ini`. Quick-save / quick-load keys via the key binding system (configurable in `settings.ini`, documented in `keys.md`).

## Versioning

- `version` field in every save; refuse (with a clear message) or migrate older versions.
- Store a hash of `game.ini` (and the scenario file for campaign). Loading a save made with different unit stats should at least warn, since ids and types could mean different things.

## Risks

- **Hidden state.** Statics, globals and "remember the last X" fields that nobody thinks of. Every missed field is a subtle bug after loading (a harvester that forgets its refinery, a carry-all stuck mid-delivery).
- **Maintenance.** Every new field on a game object needs adding to save/load, forever. Mitigated by the round-trip test below.
- **Carry-all / transfer logic** is the most stateful and was already flagged as tricky ([#584](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/584)); expect most bugs there.
- **AI brains** keep their own view of the world (base plan, missions, discovered cells). Saving these is necessary; otherwise the AI "forgets" its plans after loading.

## Testing: round-trip is the safety net

- **Round-trip test:** save → load → save again → the two files must be identical. Catches fields that are saved but not loaded (or vice versa). Cheap to automate, and a natural fit for the unit test initiative.
- **Determinism test (stretch):** save, run N ticks, save. Load the first save, run the same N ticks, save. Both must match. This proves no hidden state was missed. It requires the simulation to be deterministic for a fixed tick count; the headless mode in [#1471](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1471) would make this easy to run in CI.

## Suggested phases

| Phase | What | Result | Effort (rough) |
|---|---|---|---|
| 1. Save as scenario | Write the current world as a scenario-style INI (map, units, structures, credits) and load it through the existing scenario loader | Lossy but playable "checkpoint": production queues, AI plans, bullets and timers are reset | ~1 week |
| 2. Full snapshot | JSON snapshot of everything in the table above, slot-preserving ids, RNG state, round-trip test | Real save/load: the game continues exactly where it stopped | 3 to 5 weeks |
| 3. UI & polish | Menus, multiple slots, quick-save keys, versioning / migration | Player-facing feature | ~1 week |

Phase 1 is useful on its own (also for testing and bug reports: "here is my game state") and teaches where the hidden state lives before committing to Phase 2.

## Relation to the future event mechanism

The ticket says snapshots will later be superseded by an event mechanism. They complement each other: an event log alone means replaying a whole match from the start, which gets slow. The usual approach is **snapshot + events since the snapshot**: load the last snapshot, replay the remaining events. So the snapshot work is not thrown away; it becomes the checkpoint format.
