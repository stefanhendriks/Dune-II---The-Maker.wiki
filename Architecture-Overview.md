Back to [Architecture](Architecture)

Origin: [#1627](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1627) (test coverage), which needs a shared picture of the building blocks first.

An overview of the main building blocks of D2TM and how they fit together. It describes master `be1f1754` (2026-10-21). It is a map, not a rulebook: coding rules and decisions live in the repo ([`CLAUDE.md`](https://github.com/stefanhendriks/Dune-II---The-Maker/blob/master/CLAUDE.md), [`.claude/rules/`](https://github.com/stefanhendriks/Dune-II---The-Maker/tree/master/.claude/rules), [`docs/adr/`](https://github.com/stefanhendriks/Dune-II---The-Maker/tree/master/docs/adr)).

## The big picture

```mermaid
flowchart TD
    main["main.cpp<br/>settings.ini + arguments"] --> game["cGame<br/>(facade, owns everything)"]
    game --> time["cTimeManager<br/>thinkFast / Normal / Slow"]
    game --> states["Game states<br/>(cGameState subclasses)"]
    game --> ctx["GameContext<br/>graphics, text, audio, SDLDrawer"]
    game --> services["sGameServices<br/>(pointers to shared services)"]
    services --> objects["cGameObjectContext<br/>units, structures, bullets,<br/>particles, map, players"]
    services --> info["cInfoContext<br/>type data from game.ini"]
    states --> playing["cGamePlaying"]
    playing --> draw["cDrawManager + drawers"]
    objects --> players["cPlayer + cPlayerBrain"]
    game -. events .-> states
```

D2TM is a C++23 game on SDL3 (rendering, input, audio). There is one process and one thread for game logic; there is no network play.

## Building blocks

### Entry point and `cGame` (the facade)

- `src/main.cpp` reads `settings.ini` and the command-line arguments (`cHandleArgument`, see [Startup parameters](Startup-parameters)), creates `cGame` as a local, then calls `setupGame()`, `run()` and `shutdown()`.
- `cGame` (`src/game/cGame.h`, logic in `cGame_logic.cpp`) owns or reaches nearly everything: the contexts, the state machine, timing, draw manager, map camera, audio, screen shake and fade, the event emitter and the mission stats collector.
- `setupGame()` builds the subsystems in a fixed order and fills `sGameServices`. Order matters: some fields are only set late, so not every class may cache them in its constructor (rule: [`architecture-direction.md`](https://github.com/stefanhendriks/Dune-II---The-Maker/blob/master/.claude/rules/architecture-direction.md)).
- `cGameInterface` is a legacy facade that forwards to `cGame`; it is being removed step by step: [Removing cGameInterface](Architecture-Removing-cGameInterface).

### Game loop and timing

`cTimeManager::processTime()` runs a fixed-timestep catch-up loop with three speeds:

| Tick | Every | Used for |
|---|---|---|
| `thinkFast()` | ~5 ms | input, animation, audio |
| `thinkNormal()` | ~100 ms | units, bullets, structures, AI brains |
| `thinkSlow()` | ~1 s | economy, slow AI decisions |

Several fast ticks per frame are normal when a frame takes long. The catch-up is capped. Drawing happens once per frame, separate from the ticks.

### Game states (the state machine)

- Every screen is a game state: a subclass of `cGameState` (`src/gamestates/`) with `thinkFast/Normal/Slow()`, `draw()` and input callbacks. The state ids are in `eGameState` (`src/include/eGameState.h`): main menu, skirmish setup, house selection, mentat briefings, region select, playing, options, scoring, editor and more.
- `cCreatorState` creates the state objects and caches them for reuse.
- `cGame::setState()` performs a transition, and holds most states' setup logic. Transitions are requested with `setNextStateToTransitionTo()` plus a fade.
- Direction: setup logic moves into each state (`onEnter`/`onExit`) and the mechanics into a separate state machine class ([Game state transitions](Architecture-Game-state-transitions), [#1383](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1383)).
- `cGamePlaying` is the in-game state: it drives the world simulation, the sidebar, the mouse states and the draw manager.

### Shared services: `GameContext` and `sGameServices`

Two containers hand shared services to states and objects instead of globals:

- **`GameContext`** (`src/context/GameContext.hpp`): presentation services. `GraphicsContext` (the `.dat` graphics files), `TextContext` (fonts, text drawing), `AudioContext` (sound and music), `cTimeManager` and the `SDLDrawer`.
- **`sGameServices`** (`src/include/sGameServices.h`): a struct of pointers to the game services: the two object contexts below, settings, map camera, event emitter, draw manager, mouse, reinforcements, mission stats, game condition checker, screen shake and fader, and more.
- Rule of thumb: a class caches the one service it needs as its own member, not the whole struct ("no train wrecks"), and context-style classes stay narrow (no dependency on world types).

### Game objects and type data

- **`cGameObjectContext`** (`src/context/cGameObjectContext.h`): the live world. `cUnits`, `cStructures` (with `cStructureFactory`), `cBullets`, `cParticles`, `cMap` with `MapGeometry`, `cPlayers` and the skirmish preview maps.
- **`cInfoContext`** (`src/context/cInfoContext.h`): static type data, loaded once from `game.ini`. `cUnitInfos`, `cStructureInfos`, `cBulletInfos`, `cParticleInfos`, `cSpecialInfos`, `cUpgradeInfos`, terrain info. A unit asks its info for hit points, speed, cost and so on.
- **Units** (`src/gameobjects/units/`): `cUnit` objects in a fixed pool of 300 slots (`cUnits`), shared by all players, sandworms, carry-alls and frigates. Movement uses `cPathFinder`; carry-all deliveries and scenario reinforcements go through `cReinforcements`.
- **Structures** (`src/gameobjects/structures/`): `cAbstractStructure` with one subclass per building (`cRefinery`, `cWindTrap`, `cPalace`, ...).
- **Projectiles and particles**: `cBullet`/`cBullets` and `cParticle`/`cParticles`.
- **Production**: `cItemBuilder` (`src/building/`) builds the items queued from the sidebar (`src/sidebar/`), paying per progress tick, and deploys them when done.

### Players and AI brains

- `cPlayer` (`src/gameobjects/players/`): up to 7 players (`MAX_PLAYERS`); index 0 is the human, the rest AI or sandworms. A player has credits, power (player-wide), a team, and its own item builder and sidebar.
- Each player has a `cPlayerBrain` (`brains/`): `cPlayerBrainCampaign`, `cPlayerBrainSkirmish`, `cPlayerBrainSandworm` or `cPlayerBrainEmpty` (does nothing). Brains are ticked with the normal tick and run missions (attack, explore, Death Hand, Fremen, saboteur) from `brains/missions/`.
- Design notes on the AI: [Design-AI](Design-AI).

### Map

- `cMap` (`src/gameobjects/map/`) is a flat array of `cCell`s (32x32 pixel tiles). A cell holds the terrain type, spice, the ids of units and structures on it, and fog of war per player.
- `MapGeometry` holds the size and all cell/coordinate math; it has its own Catch2 tests.
- `cMapCamera` scrolls and zooms the view; `cMapEditor` and `cRandomMapGenerator` build maps; the map editor is its own game state.

### Drawing

- All drawing goes through `SDLDrawer` (`src/drawers/SDLDrawer.hpp`), a wrapper around the SDL3 renderer.
- `cDrawManager` (`src/managers/`) composes the in-game screen from one drawer per concern: map, units, structures, particles, mini map, sidebar and building lists, messages, mouse, placement and more (`src/drawers/`).
- Graphics come from packed `.dat` files, built in the [Data repository](https://github.com/stefanhendriks/Dune-II---The-Maker-Data); the generated `src/data/gfx*.h` headers name the indexes into them.
- Menus use the GUI widgets in `src/gui/` (`GuiButton`, `GuiCheckBox`, `GuiSlider`, `GuiWindow`, ... with `GuiTheme`); some older screens still draw by hand ([#616](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/616)).

### Events and input

- **Game events**: objects emit an `s_GameEvent` (unit created or destroyed, structure built, ...) through `cEventEmitter`. `cGame` implements `cScenarioObserver` and passes each event on to the active state, the draw manager, the mission stats collector and others. This is how sounds, messages, statistics and AI reactions hear about the world without knowing each other.
- **Input**: `cGame` also implements `cInputObserver` and passes `s_MouseEvent` and `cKeyboardEvent` to the active state. Keys are mapped to actions (`eKeyAction`) by `cKeyBindings`, which reads them from `settings.ini` (player reference: [Controls](Controls)). In-game, mouse behaviour is a set of mouse states (`src/controls/mousestates/`: select, units selected, place structure, ...).

### Configuration (INI files)

| File | What | Read by |
|---|---|---|
| `settings.ini` | screen, audio, key bindings ([Settings](Settings)) | `main.cpp`, `cKeyBindings`; never written by the game |
| `game.ini` | rules and type data: units, structures, bullets, upgrades | `cIni::installGame()` into `cInfoContext` |
| campaign scenarios (`campaign/maps/scena*.ini`) | map, players, units, structures, reinforcements | `cIni::loadScenario()` |
| skirmish maps (`skirmish/*.ini`) | title, size, start cells, map | `cPreviewMaps`, skirmish setup |

`cIniFile` and `cIniUtils` (`src/utils/`) do the generic parsing; `cIni` (`src/utils/ini.h`) is the game-specific loader. Sources live in `resources/`; `bin/` is generated by `create_release`.

## Tests and the `d2tm_core` direction

Unit tests are Catch2 (`tests/`) and run in CI on all four platforms. Today they cover only leaf utilities and `MapGeometry`, because `tests/CMakeLists.txt` compiles a hand-picked list of source files and most game classes depend on `cGame` and the contexts.

The proposed direction ([#1627](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1627)): build everything in `src/` except `main.cpp` as one static library, `d2tm_core`, that both the game and the tests link.

```mermaid
flowchart LR
    core["d2tm_core<br/>(all of src/ except main.cpp)"]
    exe["d2tm<br/>main.cpp"] --> core
    tests["d2tm_tests<br/>Catch2"] --> core
    smoke["smoke test<br/>(headless, N ticks)"] --> exe
```

That makes any class reachable from a test, after which scenario tests (a small map, a few units, run some ticks, check the outcome) and a headless smoke test become possible. Every step that narrows a class's dependencies (removing `cGameInterface`, narrow services, the separate state machine) makes these tests cheaper to write.

## Related pages

- [Removing cGameInterface](Architecture-Removing-cGameInterface)
- [Game state transitions](Architecture-Game-state-transitions)
- [Technical debt](Architecture-Technical-debt)
- [Audio](Architecture-Audio)
