Back to [Design](Design)

Origin: request to change the maximum number of units and structures without recompiling. Related tickets: [#1428](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1428) (set unit and harvester limits before the match), [#1622](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1622) / PR [#1623](https://github.com/stefanhendriks/Dune-II---The-Maker/pull/1623) (production waits for a free unit slot), [#1607](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1607) (structure limit uses a running count), [#1624](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1624) (per-type caps), [#1625](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1625) (food / army-size cap), [#1626](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1626) (skirmish setup fields), [#651](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/651), [#933](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/933). Status: **draft**. Analysed against `origin/master` c0eece28.

## The need

The engine has no real hard limit in theory: the maximum is whatever memory and CPU allow. Gameplay-wise a higher limit may not make sense, and that differs per game. Limits can also be artificial: original Dune II caps units per side (we do not cap that now), and other RTS games use resource-based caps (supply in StarCraft and Warcraft).

**Core need: be able to set a limit regardless of what the engine can hold**, so the "limit reached" case of any gameplay mechanic (AI waiting for a free slot in #1623, the sidebar "Max built" overlay, placement refusal) can be tested without recompiling.

Scope in steps:

- **Now**: all players share one pool of units and one of structures. Making that single maximum flexible is enough.
- **Later**: maximums per player, per resource type (supply, food) or by other means.

Two roles hide in today's single number, and the options differ in how they treat them:

1. **Pool capacity**: how many slots exist in memory (technical).
2. **Gameplay limit**: how many a side may build (design). It must be at most the capacity.

## Today

| Pool | Cap | Defined at | Storage |
|---|---|---|---|
| Units | 300 | `src/gameobjects/units/cUnits.h:150` (`MAX_UNITS_CAPACITY`) | `std::array<cUnit, 300>` by value in `cUnits` |
| Structures | 200 | `src/include/definitions.h:68` (`#define MAX_STRUCTURES`) | `std::array<cAbstractStructure*, 200>`, objects on the heap |
| Bullets, particles | 300, 600 | `cBullets.h:56`, `cParticles.h:82` | arrays, out of scope here |

- **Units** are well encapsulated: the constant is only used inside `cUnits` and exposed through `capacity()` / `size()`. PR #1623 adds `hasFreeSlots()` / `isUnitLimitReached()` on top.
- **Structures**: `MAX_STRUCTURES` has 29 references in 15 files. `cStructures::size()` exists, so most loops can switch to it mechanically. `cStructureFactory::isStructureLimitReached()` scans the array (#1607 wants a running count).
- **Creation order**: the pools are built in the `cGame` constructor (`cGame_logic.cpp:194`), before `settings.ini` and the command line are applied (`main.cpp`). A runtime value read from them needs the pools built later.
- **Scenario INI**: 89 of the 92 campaign files already contain `MaxUnit=` per house (for example `scena001.ini`: Atreides 25, Ordos 16), but the `[HOUSE]` parser (`IniParsing.cpp`) only reads `Credits`, `Quota` and `Brain`. There is no structure limit key.
- **Command line and settings**: flags fill `InitialGameSettings` (`cHandleArgument`); `settings.ini` is read first and the command line overrides it. `game.ini` can be swapped with `-game <file>`.
- **Save games** do not exist yet ([#79](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/79), [Save and load game](Design-Save-and-load-game)); ids are slot indices, so a save must store the capacity if it can vary.

## Options for now (one shared maximum)

### A. CMake constant

`-DD2TM_MAX_UNITS=600`. Still a rebuild per value, so it does not meet the need. Useful only as the source of the built-in default.

### B. Runtime-sized pools, fixed per process

Replace `std::array` by `std::vector` (or `unique_ptr<T[]>`) sized once from `-maxunits` / `-maxstructures` and `settings.ini` (command line, then settings.ini, then default; clamped to a minimum such as 25 and a maximum such as 2000 units and 1000 structures, with a warning). Built after `applySettings()`; no growth API, so pointers to `cUnit` stay valid and slot ids stay stable.

- Pros: meets the need and raises the physical cap without a rebuild; same object identity as today.
- Cons: construction order changes; `sizeof(cUnit)` is not measured (log capacity times size at startup); per-frame scans cost more with big values, so running counts (#1607 and a unit equivalent) become a prerequisite; a save must store the capacity.

### C. Dynamically growing pools

Rejected: growth invalidates pointers into the pool, and an unbounded pool removes the guard against runaway production (AI loops, bugs) that #1622 relies on.

### D. Per-mission pool capacity

Rejected: ties memory to content and complicates saves. Set the limit per mission instead (E).

### E. Fixed array at the engine maximum, the scenario sets a lower limit

Keep `std::array` at a fixed engine maximum (for example 300 units). The array size is the hard physical cap, chosen so the game never slows down; very large maps (512x512) are already heavy on the CPU, and "50.000 units for fun" is not a goal. The scenario (mission file) sets a lower limit, for example 50, which may never exceed the array size. The scenario defines the limit, not the program. The maximum is revisited with each yearly release, and raising it then is the intended way to change it.

- Pros: smallest change (parse `MaxUnit=` plus a new structure key, clamp to the array size); no change to pool construction; performance predictable at one tested size; matches the 89 existing `MaxUnit=` keys; no save impact; meets the need by lowering the limit (for example to 25) in a test scenario.
- Cons: a command line flag can only lower the limit, never raise the maximum (by design); `MAX_STRUCTURES` is still in 15 files unless swapped for `size()` (worth doing anyway); skirmish has no scenario file for the limit today, so it needs a setup field or a `game.ini` default (#1626), though skirmish is expected to gain this possibility in the near future.

### Comparison

| | A: CMake constant | B: runtime capacity | E: fixed array, scenario limit |
|---|---|---|---|
| Meets the core need (set a limit, no recompile) | no | yes | yes |
| Change size | tiny | medium | small |
| Maximum | build constant | runtime, bounded | fixed, revisited yearly (intended) |
| Performance risk from big values | none | real, needs running counts | none by design |
| Save game impact | none | store capacity | none |
| Path to per-player / per-resource limits | none | via limit layer | via limit layer |

B and E combine: E is the gameplay-limit half of B. Starting with E does not block B; the array size would just become a runtime value. If the fixed maximum is the intended design, E is enough.

Where the limit comes from (E, and the limit layer of B): scenario INI `[HOUSE]`, then a `game.ini` default, then the maximum. A value above the maximum is clamped with a warning. A command line override of the limit for testing is optional. Reading the existing `MaxUnit=` values changes campaign balance, which is a design decision.

## Options for later (per player, per resource, other)

The shared maximum stays the physical ceiling. What changes is where the check lives and what it counts. Put the check in one place (`cUnits::isUnitLimitReached()` from #1623 is the natural spot) and give it the player and unit type, so these extensions plug in without new call sites. The path is the same for E and B, since both end in a limit layer below the ceiling.

| Extension | Path | Notes |
|---|---|---|
| Limit per player (house) | The scenario already has `MaxUnit=` per house; the check counts that player's units instead of the pool. Needs a per-player running count (`cPlayer`). | Fits E directly. Needed for original Dune II style caps. Overlaps #1428. |
| Per unit type | Per-type cap in the unit info (`game.ini`), checked with a per-player, per-type count. | #1624. |
| Resource based (supply, food) | Buildings add supply, units use it; the limit is a computed number per player, still clamped to the maximum. | #1625. Needs a running sum, not a count. |
| Structures per player or per type | Same mechanism with the structure pool and a structure key. | The "Max built" path can be reused. |
| Different limit per game mode | A `game.ini` default, overridden by the scenario or the skirmish setup fields. | #1626. |

Common requirement: running counts per player (and per type) instead of scanning the pool. It is also the performance prerequisite for B, so doing it first makes every later extension cheap.

## Risks

- Per-frame scans (`getFreeSlot()`, `findAvailableSlot()`) grow with the maximum; do the running counts before large values.
- Hidden fixed-size assumptions: grep for arrays sized by the unit or structure count and narrow integer slot indices before changing anything.
- Construction order (B): follow `.claude/rules/architecture-direction.md`; check where `setupGame()` assigns what before caching pointers such as `getUnits()`.
- Tests: `cUnits` pulls in `cUnit` and cannot be built in the Catch2 target (PR #1623). Clamping, flag parsing and INI parsing can be tested (`tests/utils/test_IniScenarioParsing.cpp`); keep the clamp in a small pure function.

## Suggested split (proposed only, no tickets created)

1. **Scenario limit** (E): read `MaxUnit=` per house and a new structure key, clamp to the array size, show in the sidebar and debug overlay. Meets the core need and is the smallest step. Needs the balance decision below.
2. **Running counts** for units and structures (#1607 plus the unit equivalent), per player where cheap. Prerequisite for B and for the later extensions.
3. **Runtime capacity** (B, only if a flexible maximum is wanted): `-maxunits` / `-maxstructures` and `settings.ini` keys, pools built after settings, clamp, log memory. If too big: units first, then structures (swap the macro for `size()` first).
4. **Later**: per player and per type caps (#1624), resource caps (#1625), skirmish setup fields (#1626), the same for bullets and particles.
5. Note in the save game design that a variable capacity must be stored with the save.

## Open questions

- Should reading the existing `MaxUnit=` values change the campaign (original Dune II style limits), or keep today's behaviour and apply limits only to new keys and skirmish?
- Is a fixed maximum, revisited yearly (E), enough, or is a runtime maximum (B) wanted too?
- Should the command line also override the gameplay limit for testing?
