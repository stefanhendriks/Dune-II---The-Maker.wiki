Back to [Design](Design)

Origin: request to change the maximum number of units and structures without recompiling (command line and/or per mission). Related tickets: [#1428](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1428) (set unit and harvester limits before the match), [#1622](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1622) / PR [#1623](https://github.com/stefanhendriks/Dune-II---The-Maker/pull/1623) (production waits for a free unit slot), [#1607](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1607) (structure limit uses a running count), [#1624](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1624) (per-type caps), [#1625](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1625) (food / army-size cap), [#651](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/651), [#933](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/933) (structure limit reached). Status: **draft**.

Analysed against `origin/master` c0eece28.

## Summary

Today there is one number per object type and it is a compile-time constant. It plays two roles at once:

1. **Pool capacity**: how many slots exist in memory (a technical limit).
2. **Gameplay limit**: how many a side may build (a design limit, see #1428, #1624, #1625).

Recommendation: split these two (option E below is the smaller variant of this: keep the fixed array and only add the scenario limit). Make the **pool capacity** a runtime value (command line and `settings.ini`, fixed for the whole process, with sane bounds) and add the **gameplay limit** as a separate value, lower than or equal to the capacity, that the scenario INI and `game.ini` can set per mission. Do it in small PRs; the first one (runtime capacity plus command line flags) already removes the recompile that testing PR #1623 needs.

## Where the caps are today

| Pool | Cap | Defined at | Storage |
|---|---|---|---|
| Units | 300 | `src/gameobjects/units/cUnits.h:150` (`MAX_UNITS_CAPACITY`) | `std::array<cUnit, 300>` held by value inside `cUnits` |
| Structures | 200 | `src/include/definitions.h:68` (`#define MAX_STRUCTURES`) | `std::array<cAbstractStructure*, 200>` in `cStructures` (`cStructures.h:60`), objects are heap allocated |
| Bullets | 300 | `cBullets.h:56` | `std::array<cBullet, 300>` |
| Particles | 600 | `cParticles.h:82` | `std::array<cParticle, 600>` |

Bullets and particles are out of scope here, but the same approach would work for them later.

What depends on the numbers:

- **Units**: the constant is used only inside `cUnits` (bounds checks in `cUnits.cpp`, `findAvailableSlot()`, `getValidUnitsCount()`), through `cUnits::capacity()` / `size()`. Other code iterates with `getUnits()->size()` (for example `cGame_logic.cpp:368` and `:405`). PR #1623 adds `hasFreeSlots()` / `isUnitLimitReached()` on top. Units are well encapsulated, so a runtime value is a small change.
- **Structures**: the macro `MAX_STRUCTURES` has 29 references in 15 files (`cStructureUtils.cpp`, `cPlayer.cpp`, `cUnit.cpp`, `cStructureFactory.cpp`, the AI brains and missions, `cMap.cpp`, `cStructureDrawer.cpp`, `cDrawManager.cpp`, `cGamePlaying.cpp`, `cItemBuilder.cpp`, `cStructures.h`). `cStructures::size()` already exists, so most loops can switch to it mechanically.
- **Limit checks and UI**: `cStructureFactory::isStructureLimitReached()` (calls `getFreeSlot()`, which walks the array; #1607 wants a running count), the sidebar "Max built" overlay, `cMousePlaceState`, the campaign and skirmish brains (`STRUCTURE_LIMIT_REACHED`), and the debug overlay `Structures {}/{}` in `cDrawManager.cpp:198`.
- **When the pools are created**: in the `cGame` constructor, `cGame_logic.cpp:194` (`cGameObjectsContextCreator::create()`), which runs **before** `settings.ini` and the command line are applied (`main.cpp` constructs `cGame game;` first, then calls `applySettings()`). A runtime capacity therefore needs the pools to be built after the settings are known, see option B.
- **Save games**: no save game code exists yet ([#79](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/79), [Save and load game](Design-Save-and-load-game)). Unit and structure ids are slot indices, so a future save file must store the capacity it was made with (or refuse or clamp when the current capacity is smaller).
- **Scenario INI**: 89 of the 92 campaign files in `resources/bin/campaign/maps/` already contain `MaxUnit=` per house (for example `scena001.ini`: Atreides 25, Ordos 16). The `[HOUSE]` parser (`IniParsing.cpp`) reads only `Credits`, `Quota` and `Brain`, and `ScenarioData` has no field for it (also noted in #1625). There is no structure limit key.
- **Command line and settings**: `cHandleArgument` has a table of flags that fill `InitialGameSettings`; `settings.ini` `[SETTINGS]` is read by `loadSettingsFromIni`, and the command line is applied after it, so it overrides it. `game.ini` (rules) can be swapped with `-game <file>`.

## Options

### A. Keep compile-time constants, make them a CMake option

For example `-DD2TM_MAX_UNITS=600`. Still needs a rebuild per value, so it does not solve the request. Not recommended, except as the source of the built-in default.

### B. Runtime-sized pools, fixed per process (recommended)

Change `std::array` to `std::vector` (or `std::unique_ptr<T[]>`) sized once from a capacity value. Slot indices stay stable, so ids, per-cell ids in `cMap` and AI references keep working. The pool is built after `applySettings()`, for example at the start of `setupGame()`, where nothing has been created in it yet.

- Pros: no recompile, no change in object identity, easy to reason about, matches how `cStructures` already works (array of pointers).
- Cons: `cUnits` owns its units by value today; pointers to `cUnit` are handed out (`getUnit()`), so the vector must never be resized after creation. Enforce this by giving `cUnits` no growth API.
- Memory: `cUnit` has roughly 120 data members and I did not measure `sizeof(cUnit)`. Memory is `capacity * sizeof(cUnit)`; the first PR should log it at startup so the cost of a given value is visible. A structure slot is one pointer plus the objects actually built.

### C. Dynamically growing pools

Grow when full. Rejected: pointers into the pool would be invalidated, and an unbounded pool removes the guard against runaway production (AI loops, bugs) that the cap provides. #1622 exists precisely because "full" is a state the game must handle well.

### D. Per-mission pool capacity

Technically possible if the pool is rebuilt on every mission load, but it ties memory to content and complicates save games. Not recommended. Per mission, set the **limit** instead (below).

### E. Fixed array at the engine maximum, the scenario sets a lower limit

Keep the pools as `std::array` at a fixed engine maximum (for example 300 units). The array size is the hard physical cap, chosen so the game never slows down; very large maps (512x512) are already heavy on the CPU, so a huge unit count is not a goal ("50.000 units for fun" is explicitly not wanted). The scenario (mission file) sets a lower limit, for example 50 units, which may never exceed the array size. The scenario defines the limit, not the program. The maximum is revisited with each yearly release, and raising it then is the intended way to change it. In short: no runtime capacity, only the gameplay limit.

- Pros:
  - Smallest change: no `std::vector`, no pool construction after `applySettings()`, no pointer or lifetime questions.
  - The engine maximum is fixed on purpose: performance is predictable and tested at one known size, and no configuration can stress the CPU for no gain.
  - The scenario owns the design decision, which matches the existing `MaxUnit=` keys in 89 of the 92 campaign files.
  - Save games need no capacity field, the array size is a build constant.
  - Memory is constant and known.
  - Solves the testing need of #1623: the test lowers the limit (for example to 25) in the scenario.
- Cons:
  - A command line flag can only lower the limit, never raise the maximum (by design, but it limits ad hoc experiments above the array size).
  - Structures still use the `MAX_STRUCTURES` macro in 15 files unless it is swapped for `cStructures::size()` (worth doing anyway).
  - Skirmish has no scenario file for the limit; it needs a setup field or a `game.ini` default ([#1626](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1626)). Yet on 2026 but in a near future we will have this possibility opened.
  - Per-frame scans stay as costly as today, so #1607 (running counts) remains useful but is not a prerequisite, because the maximum stays small.

How it compares:

| | A: CMake constant | B: runtime capacity (recommended) | E: fixed array, scenario limit |
|---|---|---|---|
| Change size | tiny | medium (vector, construction order) | small (parse one key, clamp) |
| Maximum | build constant | runtime value, up to a bound | fixed engine maximum, revisited each yearly release (intended) |
| Mission limit without recompile | no | yes (with the gameplay limit) | yes |
| Performance risk from large values | none | real, needs bounds and running counts | none by design |
| Save game impact | none | capacity must be stored | none |
| Solves the testing need of #1623 | no | yes | yes, by lowering the limit |

E is the gameplay-limit half of the recommendation (PR 3 in the split below) done on its own. B adds the ability to change the physical cap without a rebuild; that only matters if a flexible maximum is wanted, which E deliberately does not. If the fixed maximum is the intended design, E is enough and B can be skipped. Starting with E does not block B later: the capacity would just become a runtime value instead of a constant.

## Where each value should come from

Two values per type, with different rules.

**Pool capacity** (technical, process-wide, set once at startup):

| Source | Example |
|---|---|
| Built-in default | units 300, structures 200 (behaviour unchanged) |
| `settings.ini` `[SETTINGS]` | `MaxUnitsCapacity=600`, `MaxStructuresCapacity=400` |
| Command line (overrides settings.ini) | `-maxunits 600`, `-maxstructures 400` |

Precedence: command line, then `settings.ini`, then default. Same pattern as the other `InitialGameSettings` fields.

Bounds: clamp to a minimum (for example 25 for both, so a typo cannot make the game unplayable, and the "set it to 25" test from PR #1623 stays possible) and a maximum (suggest 2000 units, 1000 structures until measured). Log a warning when clamped. Reject non-numeric values the way the other flags do (`runtime_error`).

**Gameplay limit** (design, per mission and per side, always at most the capacity):

| Source | Example |
|---|---|
| Default | equal to the capacity |
| `game.ini` (rules) | a default value, possibly per house |
| Scenario INI `[HOUSE]` section | `MaxUnit=25` (already in the campaign files, now read) and a new `MaxStructures=` |
| Command line (testing override) | optional, can wait |

Precedence: scenario INI, then `game.ini`, then capacity. A limit above the capacity is clamped with a warning. Reading `MaxUnit=` changes campaign balance, which is a design decision (see open questions), so it is a separate PR from the capacity work.

The gameplay limit overlaps with #1624 (per-type caps) and #1625 (food). If the check lives in one place (`cUnits::isUnitLimitReached()` from PR #1623 is the natural one), these can all feed it later.

## Risks

- **Per-frame cost grows with capacity.** `getFreeSlot()` / `findAvailableSlot()` scan the pool and are called every frame from the sidebar and by the AI. Do #1607 (running count) for structures, and the same for units, before recommending large values.
- **Hidden fixed-size assumptions.** The unit constant is only referenced in `cUnits`, so the risk is low, but the first PR must grep for other arrays sized by the unit or structure count and for narrow integer types holding a slot index.
- **Construction order.** Building the pools later changes the order in `cGame`; follow `.claude/rules/architecture-direction.md` (check where `setupGame()` assigns what before caching pointers such as `getUnits()`).
- **Save games.** Store the capacity in the save file (see above).
- **Tests.** `cUnits` pulls in `cUnit` and cannot be built in the Catch2 target (stated in PR #1623). Argument parsing, clamping and INI parsing can be tested (`tests/utils/test_IniScenarioParsing.cpp` shows the pattern). Keep the clamp logic in a small pure function.

## Suggested split (small PRs / tickets)

Proposed only, no tickets created.

1. **Runtime pool capacity for units and structures, with `-maxunits` / `-maxstructures` and `settings.ini` keys.** Replace the `MAX_STRUCTURES` macro by `cStructures::size()`, give `cUnits` and `cStructures` a capacity, build them after settings are applied, clamp, log capacity and estimated memory, update `--help` and `resources/bin/settings.ini`. Tests for clamping and flag parsing. This unblocks testing #1623 without recompiling. If it is too big, split: 1a units only (small), 1b structures (first swap the macro for `size()`, then make it runtime).
2. **Running counts for units and structures** (#1607 plus the unit equivalent), so the limit checks no longer scan the pool. Prerequisite before advertising high capacities.
3. **Gameplay limit read from the scenario INI** (`MaxUnit=` per house, new `MaxStructures=`), clamped to the capacity, shown in the sidebar and debug overlay. Needs the balance decision below. Natural home for #1428.
4. **Later**: limit in `game.ini`, per-type caps (#1624), food (#1625), skirmish setup fields ([#1626](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1626)), the same treatment for bullets and particles.
5. **Note in the save game design** ([Save and load game](Design-Save-and-load-game)) that the capacity is stored with the save.

## Open questions

- Should reading the existing `MaxUnit=` values change the campaign (original Dune II style limits like 25 units), or should the campaign keep today's behaviour and only new keys and skirmish use limits?
- Are the suggested bounds (minimum 25, maximum 2000 units and 1000 structures) acceptable, or should the maximum come from measurement first?
- Should the command line also override the gameplay limit (for testing), or only the capacity?
