Back to [Architecture](Architecture)

Origin: [#1476 Get rid of cGameInterface](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1476) (closed; the analysis from that ticket lives on this page now).

## Tracker

One coding agent at a time works through this as a stack of small PRs. PR titles end in "(cGameInterface removal, tier N, part X of Y)". Updated 2026-10-28, master `6d83c214`: **`cGameInterface` is completely removed** (class deleted in [#1685](https://github.com/stefanhendriks/Dune-II---The-Maker/pull/1685); no references left in `src/`). Its methods moved to narrow services: `GameStateTransition`, `MentatFlow`, `MissionFlow`, `ScenarioFlow`, `AudioContext`, `cEventEmitter`.

| Tier | Ticket | PRs | Status |
|---|---|---|---|
| 1 | [#1547](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1547) | part 1: [#1569](https://github.com/stefanhendriks/Dune-II---The-Maker/pull/1569) (unused methods and members); part 2: [#1572](https://github.com/stefanhendriks/Dune-II---The-Maker/pull/1572) (`cGamePlaying` call sites); part 3: [#1573](https://github.com/stefanhendriks/Dune-II---The-Maker/pull/1573) (removes `getMouse`, `getMapCamera`, `getMapViewport`, `emitGameEvent`, `reduceShaking`, plus `setWinFlags`/`setLoseFlags` from tier 4; `getGameSettings` stays for tier 2) | all 3 parts merged (2026-10-15); tier 1 done |
| 2 | [#1548](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1548) | part 1: [#1574](https://github.com/stefanhendriks/Dune-II---The-Maker/pull/1574) (mentats get settings and player; removes `getGameSettings`, `getPlayer`); part 2: [#1575](https://github.com/stefanhendriks/Dune-II---The-Maker/pull/1575) (screen texture via `sGameServices::screenTexture`; removes `getScreenTexture`) | both parts merged (2026-10-16) |
| 3 | [#1549](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1549) | part 1: [#1576](https://github.com/stefanhendriks/Dune-II---The-Maker/pull/1576) (`playSound`, `playVoice`); part 2: [#1577](https://github.com/stefanhendriks/Dune-II---The-Maker/pull/1577) (`playSoundWithDistance`, moved to a helper in `utils/common`); part 3: [#1578](https://github.com/stefanhendriks/Dune-II---The-Maker/pull/1578) (`playMusicByType`); part 4: [#1579](https://github.com/stefanhendriks/Dune-II---The-Maker/pull/1579) (`drawTextFps`, `drawTextTime`, moved into `cGamePlaying`) | part 1 merged (2026-10-16); the rest was done in [#1682](https://github.com/stefanhendriks/Dune-II---The-Maker/pull/1682) (sound and music) |
| 5 | [#1570](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1570) | | done in [#1683](https://github.com/stefanhendriks/Dune-II---The-Maker/pull/1683) (game events emitted without `cGameInterface`) |
| 4 | [#1571](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1571) (closed) | | [#1668](https://github.com/stefanhendriks/Dune-II---The-Maker/pull/1668), [#1669](https://github.com/stefanhendriks/Dune-II---The-Maker/pull/1669), [#1670](https://github.com/stefanhendriks/Dune-II---The-Maker/pull/1670), [#1681](https://github.com/stefanhendriks/Dune-II---The-Maker/pull/1681), [#1684](https://github.com/stefanhendriks/Dune-II---The-Maker/pull/1684) (`MissionFlow`), [#1685](https://github.com/stefanhendriks/Dune-II---The-Maker/pull/1685) (`ScenarioFlow`, class deleted) | all merged (2026-10-27 to 2026-10-28); see [Game state transitions](Architecture-Game-state-transitions) |

## Summary

`cGameInterface` (`src/game/cGameInterface.h`/`.cpp`) is a concrete, never-subclassed class that forwards its methods to `cGame`. It has exactly one instance, created in `cGame_logic.cpp` and stored in `GameContext`. It adds no polymorphic value: it is a "middle man" that hides how much of `cGame` a class really depends on.

The goal is **not** "replace `cGameInterface*` with `cGame*`". That was the first plan, and it was rejected: it would widen the dependency on the `cGame` god object instead of shrinking it. The goal is that every class depends on the **narrow service it actually needs** (`sGameServices` fields, `AudioContext`, `cEventEmitter`, `cMouse`, ...), and never on `cGame` or `cGameInterface`.

## Key finding

`sGameServices` (`src/include/sGameServices.h`) is already passed to every `cGameState` and game object constructor. Most `cGameInterface` methods are a double hop through `cGame` back to a pointer that is already sitting in that struct, one line away. Many classes simply kept `services->ctx->getGameInterface()` and threw away the narrower fields.

## Rules while migrating

See [`architecture-direction.md`](https://github.com/stefanhendriks/Dune-II---The-Maker/blob/master/.claude/rules/architecture-direction.md):
- no new `cGameInterface` dependencies;
- cache a narrow service as its own member, no `m_services->x->y()` chains;
- check construction order before caching an `sGameServices` field (when does `cGame::setupGame()` assign it?).

## The pattern

Proven with the pilot [#1477](https://github.com/stefanhendriks/Dune-II---The-Maker/pull/1477) (`getReinforcements()`):

1. If no narrow home exists yet, add a field to `sGameServices` and wire it once in `cGame::setupGame()`.
2. Swap the call sites to that field.
3. Delete the method from `cGameInterface`.
4. Drop the `m_interface` member once a class no longer uses it.

No test suite covers this, so every PR: `./rebuildmacos.sh && ./create_release.sh` plus a manual smoke run of the paths that the migrated calls touch.

## Pitfalls found so far

- **Construction order.** #1479 caught a real null-pointer crash: `cIni` and `cSideBarDrawer` cached the draw manager before `cGame::setupGame()` had created it.
- **`onNotifyGameEvent` name clash.** `cGameInterface::onNotifyGameEvent()` just calls `emitGameEvent()`. `cGame` has its *own* `onNotifyGameEvent()` (the `cScenarioObserver` override), and many observers (`cPlayer`, mouse states, brain missions) have one too. As of `b836f989` both `cGame` methods end in `emitGameEvent()`, but a blind rename can still hit the wrong class. Every call site on an interface pointer becomes a `cEventEmitter::emit` call, verified one by one.
- **Wrong counts from loose greps.** Grep on the interface variable names (`m_interface->`, `m_gameInterface->`, `iface->`, `getGameInterface()->`), not on `->methodName(`: many method names also exist on other classes.

## Tiers

Each remaining method falls in one tier, by how much work it takes to move. Status as of 2026-10-13 (master `f03bf0f5d`): **~165 call sites** left.

### Tier 1: narrow home already exists, pure call-site swap

Low risk: same underlying object, no logic involved. Ticket: [#1547](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1547).

| Method | Calls | Where | Swap to |
|---|---|---|---|
| `getMouse()` | 4 | `cGamePlaying`, `cSelectYourNextConquestState`, `cSetupSkirmishState` | `services->mouse` |
| `getMapCamera()` | 3 | `cMap`, `cGamePlaying`, `cSetupSkirmishState` | `services->mapCamera` (mind construction order) |
| `getMapViewport()` | 1 | `cGamePlaying` | `services->mapViewport` |
| `getGameSettings()` | 2 | `cMiniMapDrawer`, `CreditsDrawer` | `services->settings` |
| `emitGameEvent()` | 2 | `cGamePlaying` | `services->eventEmitter` |
| `reduceShaking()` | 1 | `cGamePlaying` | `services->screenShake` |

Also in this tier: methods on `cGameInterface` that **nobody calls anymore** and can simply be deleted: `addNotification`, `drawCursor`, `getColorFadeSelected`, `getColorFadeSelectedLimited`, `getMissionStats`, `shakeScreen`. The same goes for `m_interface` members in classes that no longer use them.

### Tier 2: needs plumbing first

Low risk once wired: follow the #1477 pattern. Ticket: [#1548](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1548).

| Method | Calls | Where | What is missing |
|---|---|---|---|
| `getGameSettings()` | 4 | `AbstractMentat` | Mentats are built with only a `GameContext*` (in `cMentatState`, `cTellHouseState`). They need the settings passed in. |
| `getPlayer(id)` | 2 | `BeneMentat` | Same: mentats need `cGameObjectContext` (or just the human player). |
| `getScreenTexture()` | 3 | `cOptionsState`, `cWinLoseState` | The screen texture lives on `cGame` and has no narrow home yet. |

### Tier 3: real logic beyond forwarding

Moving these means relocating logic, not just a pointer. Low to medium risk. Ticket: [#1549](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1549). Related: [#1529](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1529) (audio methods don't belong on `cGame`).

| Method | Calls | Where | Logic that has to move |
|---|---|---|---|
| `playSoundWithDistance()` | 15 | `cUnit` (10), `bullet`, `cAbstractStructure`, `CreditsDrawer`, `common.cpp` | distance-to-volume/pan math, depends on map camera zoom and map size |
| `playSound()` | 8 | mouse states, `cPlayer`, `cGamePlaying` | thin, check overloads |
| `playMusicByType()` | 3 | `cPlayer`, `cSelectYourNextConquestState`, `cSetupSkirmishState` | needs "are we in `GAME_PLAYING`" and the human player's house |
| `playVoice()` | 1 | `cPlayer` | looks up the player's house first |
| `drawTextFps()` / `drawTextTime()` | 2 | `cGamePlaying` | text formatting with time manager, settings and text drawer |

`AudioContext` must stay narrow (no `cMapCamera`, no game objects), so world-position math stays at the caller side or in a small helper, not inside `AudioContext`.

### Tier 4: commands to the state machine (deliberately deferred)

Ticket: [#1571](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1571) (closed 2026-10-15; 74 calls on `b836f989`). **Decided 2026-10-15:** no replacement class; move the calls group by group to where their data lives (state machine, the target state's `onEnter()`, mission lifecycle). Design proposal: [Game state transitions](Architecture-Game-state-transitions). `setWinFlags`/`setLoseFlags` only forward to `cGameConditionChecker`, which is already on `sGameServices`, so those 2 calls are a pure swap.

`setTransitionToWithFadingOut`, `setNextStateToTransitionTo`, `initiateFadingOut`, `changeStateFromMentat`, `getCurrentState`, `missionInit`, `setupPlayers`, `loadScenario`, `initSkirmish`, `loadMapFromEditor`, `prepareMentatToTellAboutHouse`, `prepareMentatForPlayer`, `jumpToSelectYourNextConquestMission`, `goingToWinLoseBrief`, `setMissionWon`/`setMissionLost`, `checkMissionWinOrFail`, `setWinFlags`/`setLoseFlags`, `setPlayerToInteractFor`. About 75 calls, mostly in game states and mentats.

These are not data fetches with a narrower home: they are real commands to `cGame`, which owns the state machine. **Decision:** do not force them into `sGameServices`. Once tiers 1, 2, 3 and 5 are done, `cGameInterface` is left with only these. Then make one small final call: delete it and give `cGameState` a direct, explicit dependency, or keep it as a small, honest "state-machine control" interface. Related: [#1383](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1383) (extract `cGameStateMachine`).

### Tier 5: `onNotifyGameEvent` (do last, on its own)

Ticket: [#1570](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1570). 19 calls on `b836f989` in `cPlayer` (8), `cEditorState` (5), `cGamePlaying` (3), `cUnits`, `cMouseDeployState`, `cPlayerBrainMissionKindDeathHand` (the 2 in `cUnit` are commented out now). See the name clash under pitfalls: every site becomes `cEventEmitter::emit`, verified by hand, in its own PR.

This also frees the `iface` parameters of `REINFORCE` and `cUnits::unitCreate`. (`createBullet`'s `iface` is freed by tier 3, `playSoundWithDistance`.) Related: [#1289](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1289).

## Order

1. Tier 1 and the dead-code cleanup (quick, low risk).
2. Tier 2.
3. Tier 3.
4. Tier 5, alone.
5. Decide on Tier 4.

Tiers 1 to 3 can run in parallel.

## Tickets

| Tier | Ticket |
|---|---|
| 1 | [#1547](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1547) |
| 2 | [#1548](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1548) |
| 3 | [#1549](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1549) |
| 4 | [#1571](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1571) |
| 5 | [#1570](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1570) |

Related: [#1490](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1490) (narrow `GameContext` usage the same way), [#1294](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1294) (dependency instantiation order).

## Done so far

Removed via PRs that reference #1476, among others: `getReinforcements` (#1477), `getRenderDrawManager` (#1478), `getDrawManager` (#1479), the power/spice getters (#1482), most `getGameSettings` and `getMouse` calls in drawers (#1483, #1491, #1493, #1499, #1501 to #1507), and the `cUnit`, `cMiniMapDrawer`, `cItemBuilder`/`cMap` migrations (#1531, #1533, #1544). In September there were ~293 call sites; now ~165.
