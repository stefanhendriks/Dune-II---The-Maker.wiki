Back to [Ideas](Ideas)

## AI rule files

In progress: change AI behaviour with rule files, see [AI rules for modders](Design-AI-rules-for-modders).

## Load the game as a mod

*Originally [#78](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/78) (2020).*

Make sure all graphics and audio live outside the `.dat` files, so a mod can replace them. Example mods:
- original Dune 2 graphics
- enhanced Dune 2
- Sega (Mega Drive) version
- D2TM (default)

## Configurable tech tree

*Originally [#82](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/82) (2020).*

Which buildings and units become available after placing a structure is hard-coded. Make it configurable (like was done for upgrades in #68), and eventually move it out of the code into a `rules.ini`-like file.

Related open tickets: [#1327](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1327) set techLevel on unit and structure info instead of hard-coded, [#1426](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1426) / [#1427](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1427) alternative graphics sets, and [Game modes](Ideas-Game-modes).

## Custom music

*Originally [#80](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/80) (2020).*

Let players (or a mod, see [Load the game as a mod](#load-the-game-as-a-mod)) add their own music. A `music.ini` would list the files and the kind of music each one is (peace, attack, win, lose, menu, briefing, ...), with "peace" as default.

Today the tracks are fixed: `AudioContext::playMusicByType()` picks a random `MIDI_*` sample per music type from the packed audio data, so the number of tracks per type is hard-coded too.

## Campaigns with more than 9 missions

*Originally [#183](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/183) (2020).*

Allow a campaign with more than 9 missions (e.g. a modded campaign). The 9-mission structure of Dune 2 is still hard-coded:
- the mapping from mission to the region the player conquers (`cSelectYourNextConquestState::loadScenarioAndTransitionToNextState()`, a chain of `if (iMission == n)`);
- the region files per house and mission (`cIni::loadRegionfile()`);
- special cases for missions 8 and 9 in the campaign AI (`cPlayerBrainCampaign.cpp`, around line 448).

Related: what happens after the last mission ([#131](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/131), [#675](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/675)).

## Map loading: one internal map, several readers

*From the scenario loading discussion on [#1387](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1387) (2026).*

Goal: D2TM can play any map, from any of three sources, and all of them end up in the same place.

```
OG Dune 2  SCENxNNN.INI ─────────┐             ┌─> Dune 2 scenario reader ───────┐
D2TM       D2TMSCEN.INI ─────────┤             │                                 │
           SKIRMISHMAP.INI ──────┼─> Map reader dispatcher ─> D2TM scenario/skirmish reader ─> PreviewMap ─> Playing the game
Dune Legacy LEGACY-SKIRMISH.INI ─┘             │                                 │
                                               └─> Dune Legacy reader ───────────┘
```

The same flow in words (from the renewed diagram of the architecture session):
1. **Inputs:** an original Dune 2 map (`SCENxNNN.INI`), D2TM campaign and skirmish maps (`D2TMSCEN.INI`, `SKIRMISHMAP.INI`), and Dune Legacy skirmish maps (`LEGACY-SKIRMISH.INI`).
2. **Map reader dispatcher:** decides what kind of file it is and which reader to use.
3. **Readers:** Dune 2 scenario reader, D2TM scenario/skirmish map reader, Dune Legacy reader.
4. **Output:** every reader produces the same thing, the D2TM internal map data structure, `PreviewMap` (`s_PreviewMap` in `src/gameobjects/map/cPreviewMaps.h` already exists, see below).
5. **Playing the game** starts from that `PreviewMap`.

Two notes from the diagram:
- **All maps we play should come from a `PreviewMap`.** Campaign, skirmish and any other map go through the same route. This implies refactoring so that any game can start from a `PreviewMap`, which today only skirmish maps do.
- **Idea:** start the game with a command line argument `-map <fileName>`, so any supported map file can be played directly (handy for testing and for map makers).

- **Map reader dispatcher:** decides what kind of file it is and which reader to use. It only needs to peek at the file, for example a D2TM version key, a `Version` key (Dune Legacy maps have one), a `[SKIRMISH]` section, or else the Dune 2 layout (`[BASIC]`, `[MAP]` with `Seed`).
- **Dune 2 scenario reader:** reads original Dune 2 scenarios as they are. Any original Dune 2 scenario converts, so every Dune 2 map ever made is supported; so it must accept the original format without changes, and be lenient (case, unknown sections and keys).
- **D2TM scenario/skirmish reader:** reads D2TM's own format. **D2TM maps get versions**, so the reader reads a version key first and can support older versions, and the format can change over time (for example an explicit `[PLAYERS]` list) without breaking old maps.
- **Dune Legacy reader:** reads Dune Legacy skirmish maps, which have versions of their own. See also [#1079](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1079) (Dune Legacy maps in the editor).
- **D2TM internal map data (`PreviewMap`):** one plain data structure in code: size, terrain, players (house, credits, brain, quota), units, structures, reinforcements, spice fields and blooms, briefing info. One separate step applies it to the game (creates the map, players, units). Because readers only produce data, they can be unit tested (Catch2) without a game or SDL window.

Where things are today (master, 2026-10):
- The campaign files (`campaign/maps/scen*.ini`) are in the **original Dune 2 format**. `cIni::loadScenario()` (`src/utils/ini.cpp`) reads them with a hand-written parser and creates players, units and structures straight away. There is no internal map data step. The terrain comes from the Dune 2 seed generator (`cIni::INI_Load_seed`).
- Skirmish maps (`skirmish/*.ini`, `[SKIRMISH]` + `[MAP]` rows) are D2TM's own format. `cPreviewMaps::loadSkirmish()` reads them through `cIniFile` into `s_PreviewMap`. That struct is a small start of an internal map structure (terrain and start cells only). These maps have no version key yet.
- `cIniFile` is the shared INI reader under all of this. The work needed in it is tracked in [#1387](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1387): listing the keys of a section, comma-list helpers, and case-insensitive lookup.
- The campaign mission files (`campaign/<house>/mission*.ini`, which regions to conquer) are not maps and stay outside the dispatcher.
