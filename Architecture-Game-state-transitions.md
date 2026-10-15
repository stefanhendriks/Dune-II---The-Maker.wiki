Back to [Architecture](Architecture)

Origin: [#1571](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1571) (tier 4 of [Removing cGameInterface](Architecture-Removing-cGameInterface)). Related: [#1383](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1383) (extract `cGameStateMachine`).

Status: **proposal, for review.** All four open questions were decided on 2026-10-15 (see [Decisions](#decisions)). Code references are against master `27a63924`.

## Summary

Changing game state is spread over `cGame` and the states themselves. `cGame::setState()` (about 260 lines) holds the setup logic of almost every state. Callers often prepare the *next* state's data before switching to it, and then `cGame` prepares it again. The proposal:

1. Give `cGameState` an **`onEnter()`/`onExit()`** hook and move each state's setup logic out of `cGame` into that state.
2. Make the transition request **one call**, `requestTransition(target)`, which fades by default. That call carries the information the target needs, so no caller has to reach into another state.
3. Put the mechanics (current state, pending state, creating/caching states, fade) into the **state machine from #1383**. States depend on that narrow class, not on `cGame`.

Together this removes the 74 tier 4 calls without a replacement facade: each piece of logic moves to the object that owns its data.

## How it works today

### Two kinds of transition

- **Deferred:** `setNextStateToTransitionTo(X)` only stores `m_nextState` (`cGame_logic.cpp:1321`). The game loop applies it once per frame through `transitionStateIfRequired()` (`cGame_logic.cpp:507`, `:1307`), which calls `setState()`.
- **Immediate:** `goingToWinLoseBrief()`, `loadMapFromEditor()`, `setMissionWon()`/`setMissionLost()` call `setState()` directly (`:1087`, `:1611`, `:346`, `:374`). The state switches *while the old state is still inside its own event handler*.

Fading is separate: `initiateFadingOut()` copies the last frame into the screen texture and starts the fader (`:1559`). While fading out, `drawState()` only draws that copy (`:427`) and mouse events are not passed to the state (`:1256`). The switch itself happens on the next frame, behind the fading copy. Callers have to remember both calls; `cGameInterface::setTransitionToWithFadingOut()` exists only to combine them (`cGameInterface.cpp:42`).

### `setState()` holds every state's setup

`cGame::setState()` (`:770` to `:1034`) does, per target state:

| Target | What `setState()` does for it |
|---|---|
| `GAME_MENU` | cheat mode off, menu music |
| `GAME_SETUPSKIRMISH` | `initPlayers(false, ...)`, menu music |
| `GAME_REGION` (new) | `calculateOffset`, `installWorld`, `conquerRegions`, `regionSetupNextMission`, conquest music |
| `GAME_REGION` (cached, after a brief) | `conquerRegions`, then `regionSetupNextMission` or `regionSetupLostMission` depending on `m_missionWasWon` |
| `GAME_OPTIONS` | screenshot, mouse tile, pause the timer when coming from a mission, `setPrevState` or `refresh` |
| `GAME_PLAYING` (new or cached) | draw manager reset/init, AI alive check, clear particles, emit `GAME_EVENT_ABOUT_TO_BEGIN`, start timer |
| `GAME_PLAYING` from `GAME_OPTIONS` | resume instead: restart timer, refocus mouse state (`:847`) |
| `GAME_MISSIONSELECT` | mouse tile; always recreated |
| `GAME_TELLHOUSE` | store the house in campaign data, briefing music |
| `GAME_BRIEFING`, `GAME_WINBRIEF`, `GAME_LOSEBRIEF` | cheat mode off (briefing only), briefing music |

It also decides **state lifetime**: `REGION`, `PLAYING`, `EDITOR` and `OPTIONS` are cached, everything else is destroyed and recreated on entry (`:810`). Entering `PLAYING` or `REGION` destroys `OPTIONS`. Each of these rules belongs to one specific state, but they are written in `cGame`, in `if`/`else if` chains keyed on integer state ids.

### "Tell another state what to do"

When a state needs input, `cGame` fetches it from `cCreatorState` and `dynamic_cast`s it: `prepareMentatForPlayer()`, `prepareMentatToTellAboutHouse()`, `loadScenario()`, `jumpToSelectYourNextConquestMission()`, `loadMapFromEditor()` (`:1045` to `:1094`, `:747`, `:1611`). `cOptionsState` and `cSelectMissionState` get the previous state as a constructor argument, via `getCurrentState()` in `cCreatorState` (`cCreatorState.cpp:153`, `:158`), and `setState()` patches it again with `setPrevState()` when the options state is reused.

### Example of the cost: entering the briefing

Following the code from the region screen to the mission briefing (`cSelectYourNextConquestState.cpp:432` to `:446`):

1. The region state calls `missionInit()`, sets the next state to `BRIEFING`, calls `prepareMentatForPlayer()` (no-op: the state is still `REGION`), `loadScenario()` (loads into the *old* briefing state if one still exists, otherwise logs an error) and plays briefing music.
2. Next frame, `setState(GAME_BRIEFING)` destroys and recreates `cMentatState`. Its constructor calls `prepareMentat()` (`cMentatState.cpp:56`), which runs `missionInit()`, `setupPlayers()`, `loadScenario()` and `loadBriefing()` (`:83` to `:86`). `setState()` plays briefing music.
3. Then `transitionStateIfRequired()` sees `BRIEFING` (`cGame_logic.cpp:1312`), plays briefing music and calls `prepareMentatForPlayer()`, which runs `missionInit()` and `setupPlayers()` and then `prepareMentat()` again: a new mentat, and `missionInit()`, `setupPlayers()`, `loadScenario()` once more.

By reading the code: `missionInit()` 4 times, `setupPlayers()` 3 times, the scenario loaded 2 or 3 times, and 3 requests for briefing music, for one screen change. It works because each step overwrites the previous one, but nobody can tell which call is the one that matters. (Worth confirming with a log line before relying on these numbers.)

### Three ids for one state

`GAME_*` defines (`eGameState.h:46`), `enum class eGameState` (`eGameState.h:18`) and `eGameStateType` (`cGameState.h`), with a mapping lambda inside `setState()`.

## Proposal

### 1. `onEnter()` and `onExit()` on `cGameState`

```cpp
class cGameState {
public:
    // called every time this state becomes the current state; the context says where we came from
    // and carries the data the new state needs (see Decisions)
    virtual void onEnter(const s_TransitionContext &context) {}
    // called when another state becomes current; the state may be cached or destroyed afterwards
    virtual void onExit() {}
    ...
};
```

Every row of the table above moves into the `onEnter()` of the state it is about. For example:

- `cGamePlaying::onEnter(previous)`: if `previous == eGameState::OPTIONS`, resume (timer, mouse focus); otherwise start the mission (draw manager, AI check, particles, `GAME_EVENT_ABOUT_TO_BEGIN`, timer). `cGamePlaying::onExit()` pauses the timer, which `setState()` now does from the options branch.
- `cOptionsState::onEnter(previous)`: remembers `previous` for its "back" button. The constructor parameter, `setPrevState()` and `getCurrentState()` all go away. `cSelectMissionState` the same.
- `cMentatState::onEnter(previous)`: prepares the mentat **once**. The constructor no longer does work that depends on game state.
- `cSelectYourNextConquestState::onEnter(previous)`: does the first-time world setup, or the after-a-brief update.

Constructors then only build the object (GUI, cached services). Everything that depends on "where are we in the game" happens in `onEnter()`. That also makes the cached-or-recreated choice harmless: a cached state is set up correctly simply because `onEnter()` runs again.

### 2. One call to change state

```cpp
// in the state machine (#1383)
void requestTransition(eGameState target, eTransitionFade fade = eTransitionFade::FadeOut);
```

This replaces `setNextStateToTransitionTo` + `initiateFadingOut` + `setTransitionToWithFadingOut`. All transitions become deferred (applied by the game loop), so no state is swapped out while it is still running its own event handler. The places that only fade without changing state (inactive main menu buttons, quit) keep a separate `fadeOut()`.

**How does the target get its input?** Without a generic payload (no `std::any`). The input is data, and it should live where that data already lives:

- Campaign progress (house, mission, region) already lives in `s_DataCampaign`. `prepareMentatToTellAboutHouse(house)` becomes "store the house, `requestTransition(TELLHOUSE)`"; `cTellHouseState::onEnter()` reads it.
- "Which map to edit" and "which mission to jump to" travel in the transition context (decision 2). `loadMapFromEditor(map)` becomes `requestTransition(EDITOR)` with the map in the context.

That removes all `dynamic_cast`s on `cCreatorState` from `cGame`.

### 3. The state machine owns the mechanics

From #1383: `cGameStateMachine` owns the current and pending state and `cCreatorState`, and asks each state for its lifetime policy (for example `virtual bool isCached() const`) instead of the hard-coded list in `setState()`. It applies a pending transition as: `onExit()` on the old state, get or create the new one, `onEnter(previous)`. States receive the state machine (narrow) through `sGameServices`, not `cGame`.

What stays in `cGame`: the game loop, owning the subsystems, and the **mission lifecycle** (`missionInit`, `setupPlayers`, `setMissionWon/Lost`); group 3 of #1571. Once the duplicates above are gone, there are only a few callers left and that decision becomes small.

### Testability

With `onEnter()` and the machine extracted, a Catch2 test can drive the machine with fake states: "request X, tick, X got `onEnter(previous)`, old state got `onExit()`, cached states survive". That is the safety net #1383 asks for.

## Migration, one small PR at a time

Every step keeps behaviour the same.

1. Add empty `onEnter(previous)`/`onExit()` and call them from `setState()`. No other change.
2. Move `setState()` branches into `onEnter()`, one state per PR. Start with the simple ones (menu, credits, setup skirmish, mission select), then options, region and playing, then the mentat states.
3. Mentat states: prepare once in `onEnter()`, remove the duplicate `missionInit`/`setupPlayers`/`loadScenario` calls (step 1 of the example above can then drop its own preparation too). Smoke-test the whole campaign flow.
4. Replace the "tell another state" commands with data plus a transition, one command per PR.
5. Extract `cGameStateMachine` (#1383) with `requestTransition()`; swap the 44 transition calls over, one caller group per PR.
6. Use `eGameState` everywhere; drop the `GAME_*` defines and `eGameStateType`.

Steps 1 to 4 are possible before #1383 and already shrink `setState()` to mechanics only, which makes step 5 a much smaller extraction.

## Comparison with known state patterns

Does the proposal match well-known patterns, and how far is D2TM from them? References: the State chapter of Robert Nystrom's *Game Programming Patterns* ([gameprogrammingpatterns.com/state.html](https://gameprogrammingpatterns.com/state.html)), the `StateStack` from the *SFML Game Development* book ([source](https://github.com/SFML/SFML-Game-Development-Book/blob/master/05_States/Source/StateStack.cpp)) and Godot's `SceneTree.change_scene_to_*()` ([docs](https://docs.godotengine.org/en/stable/classes/class_scenetree.html)).

| Pattern | What it is | D2TM today | Moving towards it | Effect on the open questions |
|---|---|---|---|---|
| **GoF State** | A context object delegates behaviour to a current state object; states decide the next state. | Close. `cGameState` has virtual think/draw/input and `cGame` is the context. The difference: the *setup* per state lives in the context (`setState()`), not in the states. | That is exactly steps 1 to 3. No new concept needed. | None. |
| **FSM with enter/exit actions** | Each state does its own setup on enter and cleanup on exit, so the caller does not need to know what the target needs (Nystrom, "Enter and Exit Actions"). | Missing. Enter logic is the `setState()` table above; exit logic barely exists (only pausing the timer for options). | This *is* the proposal (`onEnter(previous)`/`onExit()`). Low risk, one state per PR. | Nystrom's entry actions take no arguments; D2TM decided to pass a transition context instead (decision 1), which is a common variant. |
| **Deferred transitions** | Transition requests are queued and applied at a safe point. SFML's `StateStack` queues push/pop/clear and applies them after `update()` and `handleEvent()`; Godot removes the old scene at once but swaps in the new one at the end of the frame, "so both scenes aren't running at the same time". | Half. `setNextStateToTransitionTo()` is deferred; the win/lose/editor paths are immediate. | Part of step 5 (`requestTransition()`). | Matches decision 4: both references defer everything. |
| **Pushdown (stack) state machine** | A stack of states: push an overlay, pop to resume what was underneath (Nystrom, "Pushdown Automata"; SFML's `StateStack` also draws the states below the top one). | Faked. The options screen over a mission is "cached `PLAYING` + `prevState` + a screenshot background + a resume special case" (`:847`). `cSelectMissionState` also gets a `prevState`. | Optional step after 5: `push(OPTIONS)`/`pop()` in the state machine. Options no longer needs `prevState` or the screenshot (it can draw the paused state under it), and `PLAYING` needs no "coming back from options" branch: a pop just resumes. Medium effort: draw and input must then walk the stack, and `onEnter`/`onExit` need a "covered/uncovered" variant (or `onPause`/`onResume`). | A later alternative to caching (decision 3 keeps the cache for now): with a stack, `PLAYING` stays alive because it is *under* options, not because it is cached. |

**Conclusion:** the proposal is the standard "enter/exit + deferred transitions" FSM, which both references use; nothing in it is unusual. The one pattern it does not adopt yet is the stack, and D2TM already imitates one for the options overlay. Recommendation: do steps 1 to 5 as planned, and keep "options as a pushed state" as a separate, later step, since it only pays off once `onEnter`/`onExit` exist.

## Decisions

Decided by Stefan on 2026-10-15.

1. **`onEnter()` gets a transition context, not just the previous state.** A small "bag of data" (`s_TransitionContext`, name to be decided) with the previous state plus metadata that depends on where we came from, for example "the mission was won" (today `m_missionWasWon` on `cGame`).
2. **Session values go in that same context.** "Map to edit" and "mission to jump to" travel with the transition instead of in `s_DataCampaign` or a separate struct.
   - This covers per-transition values only. `s_DataCampaign` is not part of this decision, see [Open for later](#open-for-later).
3. **Cached states stay** (`REGION`, `PLAYING`, `EDITOR`, `OPTIONS`). The "paused at the options menu, resume the mission" flow depends on it. A state stack (see the comparison above) could replace this later, but not now.
4. **All transitions are deferred, including win and lose.** A state change is only written down and applied at the one fixed point in the game loop, when no state code is running. Today win/lose switch on the spot: `cGamePlaying::evaluatePlayerStatus()` calls `checkMissionWinOrFail()` (`cGamePlaying.cpp:419`), which reaches `setMissionWon()`/`setMissionLost()` and `setState()` (`cGame_logic.cpp:346`, `:374`) while `cGamePlaying` is still running. The same goes for the debug win/lose keys, `goingToWinLoseBrief()` and `loadMapFromEditor()`. After the change the mission finishes its frame and the switch happens right after; the player sees no difference. Needs one test run of the win and lose paths.

## Open for later

- **`s_DataCampaign` and the transition context.** `s_DataCampaign` is campaign progress (house, region, mission; `sDataCampaign.h:20`), owned by `cGame` for the whole campaign and also read during gameplay (campaign AI, `cPlayers::initPlayers()`, `cIni::loadScenario()`). It is not per-transition data. Whether the context carries a pointer to it is decided later, together with persisting campaign state: a future wish is to load the game and continue a campaign per house instead of starting a new one. [#79](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/79) ([Design-Save-and-load-game](Design-Save-and-load-game)) saves a game in progress as a snapshot; keeping campaign progress per house between missions is not covered there yet.
