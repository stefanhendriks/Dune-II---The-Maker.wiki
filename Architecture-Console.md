Back to [Architecture](Architecture)

Origin: [#734](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/734) (Quake style console to manipulate game state). Related: [#673](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/673) (in-game chatbox, which holds the status of the current console), [#188](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/188) (closed: cheat and debug keys only with `-debug`), [#729](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/729) (the game never writes `settings.ini`).

Status: **design proposal, not a committed spec.** No code yet. First ticket: [#1632](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1632) (command registry and the first cheat commands). Open questions for Stefan are at the bottom.

## Goal

A console in the style of Quake and Half-Life: type a command and something happens in the game. Commands can be grouped under an alias, bound to a key and loaded from a text file (`.cfg` style: `alias`, `bind`, `exec`). The first commands are cheats for testing (`win`, `lose`, `credits`, `spawn`, `damage`), so they must not be usable in normal play.

## What exists today (master `0f4ddf27`)

**The console.** `GuiConsole` (`src/gui/GuiConsole.cpp`) is a one line text input at the bottom of the screen, toggled with the grave key (`` ` `` / `~` / `²`). The key is hardcoded in `isConsoleToggleKey()` (`src/game/cGame_logic.cpp:105`), so it is not in `settings.ini` or `keys.md`. Submitted text goes to `GuiConsoleMessageParser` (`src/gui/GuiConsole/GuiConsoleMessageParser.cpp`), which:
- lowercases and trims the text;
- rejects input with an even word count, because it expects `command key value key value ...`;
- only understands `help` (prints "Help mode."); everything else is echoed to the notification area.

The parser has no access to the game, and there is no scrollback: all output goes to `cNotificationArea`.

**Debug and cheat switches.** There are two separate switches, which is easy to mix up:

| Switch | How it is turned on | What it does |
|---|---|---|
| Debug mode (`cGameSettings::isDebugMode()`) | only with the `-debug` command line argument, fixed for the whole run | debug drawing, extra logging, and the debug keys below |
| Cheat mode (`cGameSettings::isCheatMode()`) | `Alt+C` (`TOGGLE_CHEAT`), any time, also without `-debug` (proposal: debug mode only, section 5) | short build times (`cItemBuilder.cpp:110`, `cInfoContextCreator.cpp`); reset to off when going to the main menu or a briefing (`cGame_logic.cpp:952`, `:1014`) |

**Debug keys.** The live handler is `cGamePlaying::onKeyDownDebugMode()` (`src/gamestates/cGamePlaying.cpp:647`). It only runs with `-debug` **and while TAB is held** (`cGamePlaying.cpp:469`). All keys are `DEBUG_*` actions in `settings.ini` `[KEYS]`, so they can be remapped:

| Key | Action | Code |
|---|---|---|
| F2 / F3 | win / lose the mission | `m_interface->setMissionWon()` / `setMissionLost()` |
| F4 | 5000 credits for every player | `setCredits(5000)` for players 0 to 5 |
| Shift+F4 | destroy unit, structure, worm at the mouse cell | `die()` |
| F5 | reveal the map for the controlled player | `clear_all()` |
| Shift+F5 | damage the unit at the mouse cell to 25 HP | `takeDamage()` |
| F6 | kill the human player's carryalls | `die()` |
| F8 / F9 | spawn an ornithopter for the controlled player / a sandworm, at the mouse cell | `cUnits::unitCreate()` |
| Ctrl+F4 | clear shroud around the mouse cell | `clearShroud()` (does not need TAB) |
| 0 to 3 | switch control to player 0 to 3 | `tryDebugSwitchToPlayer()` |

Side notes found during the analysis:
- `cGame::onKeyDownDebugMode()` (`cGame_logic.cpp:1444`) is an older copy of the same handler with no callers (dead code).
- `keys.md` does not list F9 (spawn worm), and does not mention that TAB must be held.
- `cIniUtils::getStructureTypeFromString()` returns `CONSTYARD` for an unknown name instead of an error value. Fine for scenario loading, wrong for user input; a future `build`/structure command must not use it as is.

## Proposed design

### 1. Command registry

A small registry, owned by `cGame` and given to `GuiConsole` (and later to the key handling for `bind`):

```cpp
struct ConsoleCommand {
    std::string name;          // "credits"
    std::string usage;         // "credits <amount> [player]"
    std::string help;          // one line for `help`
    bool isCheat;              // needs debug mode, see section 5
    bool needsGamePlaying;     // only during a mission/skirmish
    std::function<void(const ConsoleArgs&, ConsoleOutput&)> handler;
};
```

- `ConsoleCommandRegistry` (new classes, so no `c` prefix) maps lowercase names to commands, and also holds aliases (section 3).
- `GuiConsoleMessageParser` becomes a tokenizer plus a call into the registry. The `key value` scheme and the odd word count check go: commands take **positional arguments**, like Quake.
- The registry checks `isCheat` and `needsGamePlaying` before calling the handler, and prints the usage line when the argument count is wrong. Handlers only do the work.
- Built-in commands (`help`, `echo`, `alias`, `exec`, `bind`) are registered by `cGame`. Gameplay commands are registered by `cGamePlaying`, which `cCreatorState` creates once and caches, so it can register in its constructor with handlers that use its own `m_objects` / `m_info`.
- **The debug keys and the commands share one implementation.** Each debug key body moves into a named `cGamePlaying` method (`debugWin()`, `debugGiveCredits(player, amount)`, ...). The key action and the console command both call it. This adds no new `cGameInterface` call sites (the existing `setMissionWon()` call just moves), in line with [Removing cGameInterface](Architecture-Removing-cGameInterface).

### 2. Syntax

Quake rules, which every `.cfg` user knows:
- tokens are separated by spaces; double quotes group a token: `alias rich "credits 10000; echo kaching"`;
- `;` separates commands on one line;
- `//` starts a comment (in files);
- command and alias names are case insensitive; arguments keep their case (file names in `exec`).

### 3. The `.cfg` file: `alias`, `bind`, `exec`

- **File**: `resources/bin/console.cfg`, copied to `bin/` by `create_release` like `settings.ini`. Executed once at startup, after the settings are applied. A missing file is not an error. Like `settings.ini`, the game never writes it (#729).
- `exec <file>`: runs a `.cfg` file, relative to `bin/`. No absolute paths and no `..`. A depth limit (for example 8) stops files that exec each other.
- `alias <name> "<commands>"`: defines a new command name. An alias may not shadow a built-in command. Expansion has a depth limit too, so `alias a b; alias b a` prints an error instead of hanging.
- `bind <key> "<commands>"` / `unbind <key>`: runs the commands when the key is pressed while the console is closed. Key names use the same format as `settings.ini` `[KEYS]` (SDL scancode names, modifiers as `Alt,F2`), parsed by the existing `cKeyBindings` code, so there is one key syntax in the game.
- Commands in `console.cfg` that need a running game (for example `win`) print "only available in a game" at startup. The file is meant for `alias` and `bind`, not to run cheats at startup.

**Relation to `settings.ini` and `keys.md`:**
- `settings.ini` `[KEYS]` stays the place for the named game controls (`eKeyAction`): scrolling, groups, repair, and so on. Players remap those there.
- `console.cfg` binds attach **command strings** to keys. That is new: today a key can only trigger a fixed action.
- When a key has both a `bind` and a `settings.ini` action, the bind wins and the console prints a warning when the file is loaded. Predictable, and visible. (Open question 3.)
- The console toggle key gets its own action, `TOGGLE_CONSOLE`, in `settings.ini` and `keys.md` (the leftover item from #673). It cannot be a `bind`, otherwise a broken `console.cfg` locks you out of the console.
- `keys.md` gets a short "Console" section: the toggle key and a pointer to a new `console.md` (repo root, next to `keys.md`) with the command list. `.claude/rules/key-bindings.md` adds `console.cfg` to the files to update when a default bind changes.

**Debug keys, subsume or complement?** Recommendation, in two steps:
1. Complement: commands and `DEBUG_*` keys call the same methods (section 1). No behaviour change for anyone used to TAB+F2.
2. Subsume, once `bind` works: the `DEBUG_*` entries leave `settings.ini`, the `eKeyAction` enum and `keys.md`, and a shipped `debug.cfg` holds the defaults (`bind F2 win`, `bind Shift,F4 kill`, ...). Run it with `exec debug.cfg`. The TAB requirement then disappears; debug mode is the guard instead (section 5).

### 4. First commands

| Command | Does | Replaces |
|---|---|---|
| `help [command]` | list commands, or show the usage of one | today's `help` |
| `win` | mission won | F2 |
| `lose [player]` | without argument: mission lost. With an AI player: destroy all units and structures of that player, so the normal win/lose check decides what happens next | F3 |
| `credits <amount> [player]` | set credits; `+500` / `-500` adds or subtracts | F4 |
| `spawn <unit> [player] [count]` | create units at the mouse cell; when the mouse is not on the map, at the player's focus cell (the cell `H` centres on) | F8, F9 |
| `damage [amount]` | damage the targets (section 6) by `amount`; without amount: down to 25 HP like today | Shift+F5 |
| `kill` | destroy the targets | Shift+F4 |

Unit names come from `cIniUtils::getUnitTypeFromString()`, which already accepts the scenario names case insensitively (`quad`, `trike`, `siegetank`, `sonictank`, `raider`, `ornithopter`, `sandworm`, ...). Names with a space need quotes (`"siege tank"`). An unknown name prints the error plus a hint to run `help spawn`. `spawn sandworm` defaults to the worm player (6), like F9.

**Argument order.** The task listed `credits <player> <n>` and `spawn <unit> <player>`. The proposal puts the player **last and optional** everywhere, defaulting to `me`, so `credits 5000` and `spawn quad` cover the common case. (Open question 4.)

Later, without design work: `reveal` (F5), `player <n>` (switch control, 0 to 3 keys), `killcarryalls` (F6), `shroud` (Ctrl+F4), toggles for the debug flags in `cGameSettings`, and read-only info commands such as `status` (credits, power, unit counts per player), which do not need debug mode.

### 4b. More commands (Stefan, 2026-10-22)

Feasibility per idea, checked on master `0f4ddf27`:

| Command | Where it lives | Feasibility |
|---|---|---|
| `debug on\|off` | `cGameSettings::m_debugMode`, logger flag | Easy; designed in section 5, part of [#1632](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1632). |
| `speed [1-10\|+\|-]` | `cTimeManager::setGlobalSpeed(int)` (clamps to 1..10, sets the tick duration, so a lower number is faster) and `setGlobalSpeedVariation()`, used by `GAME_SPEED_UP/DOWN` in `cGame_logic.cpp` | Easy, the API exists. Not a cheat (the keypad keys already work for everyone). Print the value with "1 = fastest" so the inverted scale is not confusing. |
| `volume music\|sound <0-10>` | `cSoundPlayer::setMusicVolume()` / `setSoundVolume()` (0..10 scale in the getters), reached via `AudioContext::getSoundPlayer()`, as the options screen does (`cOptionsState.cpp:240`); `AudioContext::toggleMusic()` for `music on\|off` | Easy. Not a cheat. Better: add `setMusicVolume`/`setSoundVolume` to `AudioContext` instead of using the "escape hatch" `getSoundPlayer()`. |
| `ai pause\|resume` | AI brains tick in `cPlayer::think()` (`brain_->think()`, every 100 ms) and `cPlayer::thinkFast()`. `-noai` (`cGameSettings::isDisableAI()`) only decides at mission start whether brains are created (`cPlayers.cpp:175`); `-noairest` (`isNoAiRest()`) shortens the brain rest timer at `serviceInit()` | Medium. Needs a new runtime flag (for example `cGameSettings::m_aiPaused`) checked in `cPlayer::think()`/`thinkFast()` for non-human players. Pausing the brain stops decisions only: units keep executing their last orders, and the sandworm and Fremen brains need a decision (pause too, or not). `ai rest off` (the `-noairest` effect at runtime) would need each brain to re-read the setting, not only at `serviceInit()`. Cheat. |
| `view <player>` | `cGamePlaying::tryDebugSwitchToPlayer()` (TAB + 0..3): switches control, the drawn player (`cDrawManager::setPlayerToDraw()`) and input to that player | Easy, call the existing method; accept players 0..6 instead of only 0..3. Cheat. |
| `shroud on\|off`, `grid on\|off` | `cMapDrawer::setDrawWithoutShroudTiles()` (held TAB + D, `cDrawManager.cpp:358`), `setDrawGrid()` (held G, debug mode) | Easy. Today these only last while the keys are held; as commands they become toggles. TAB + D also shows list ids in the sidebar (`cBuildingListDrawer.cpp:471`); a `listids on\|off` can cover that. |

Side note: `keys.md` describes TAB as "Cycle debug visualization mode", but in the code TAB is a held modifier (TAB + F-keys for the debug actions, TAB + 0..3 for the player switch, TAB + D for no shroud); nothing cycles. The `view`/`shroud` commands replace that, and `keys.md` can be corrected in the same change.

**Keys run commands (Stefan's idea).** Once the commands above exist, the debug features run through one path: a key is bound to a command in a text file, and the command does the work. That is step 2 of "Debug keys, subsume or complement?" in section 3 (a shipped `debug.cfg` with `bind` lines), so open question 6 is answered: yes. Stefan said "an ini file"; whether the binds live in a `[BINDS]` section of `settings.ini` or in `console.cfg` is open question 8.

### 5. Gate: debug mode, switchable in game

Decided by Stefan (2026-10-22): debug mode is the gate, and it can be turned on and off during the game from the console.

- New command `debug on|off` (also `debug 1|0`; without argument it prints the current state). It is not a cheat command itself, so it always works. `-debug` on the command line still turns it on at startup.
- Every command has `isCheat`. A cheat command only runs when **debug mode is on**. Otherwise the console prints "Debug mode is off (type: debug on)." Non-cheat commands (`help`, `echo`, `debug`, `alias`, `bind`, `exec`, info commands) always work, so `console.cfg` can load at startup.
- `Alt+C` (`TOGGLE_CHEAT`) only works in debug mode. Cheat mode stays what it is today (short build times) and is no longer the gate for commands: one switch to remember.
- `debug off` also turns cheat mode off, so nothing keeps cheating while debug is off.
- A bound key that runs a cheat command follows the same check, so `bind F2 win` does nothing while debug mode is off.

What switching at runtime touches:
- `cGameSettings::m_debugMode` (written by `cGame`, a friend of `cGameSettings`; today only set once at `cGame_logic.cpp:240`);
- the logger's own copy, `Logger::g_loggerInstance->setDebug()` (`cGame_logic.cpp:554`), so debug logging follows the switch;
- nothing else: the debug drawing and the `DEBUG_*` keys read `isDebugMode()` live. The keys still need TAB held.
- A notification "Debug mode on/off" like the one for cheat mode.

This is a deliberate step, not a lock: anyone who opens the console can type `debug on`. That is the intent (as with Quake's `sv_cheats 1`); normal play is protected because nobody ends up in debug mode by accident.

### 6. Targeting

Commands such as `damage` and `kill` need targets. Options:

| Option | Targets | Nothing selected | For | Against |
|---|---|---|---|---|
| A. Explicit only | an argument: `kill cell 1234` / `kill unit 17` | n/a | scriptable, no surprises | nobody knows cell or unit ids; useless with `bind` |
| B. Selection only | selected units, else the selected structure | error "nothing selected" | clear intent | `bind`-friendly only after a click; Shift+F4 today works on the cursor without selecting |
| C. Selection, then cursor | selected units, else the selected structure, else the unit or structure under the mouse | error "nothing selected or under the cursor" | works typed and bound; matches today's Shift+F4/F5 | the cursor fallback can hit something you did not mean |
| D. Cursor only | whatever is under the mouse | error | same as today's keys | while typing, the mouse is often not where you look |

**Decided (Stefan, 2026-10-22): C**, resolved in this order: selected units, else the selected structure (`cPlayer::getSelectedUnits()`, `getSelectedStructure()`), else what is under the mouse cell (same layer lookups as Shift+F4: unit, structure, worm, air unit), else an error. The console prints what was hit ("damaged 3 units"), so a cursor fallback is never silent. Explicit targets (option A) can be added later as an optional argument without breaking C.

Note: for a typed command the mouse cell is wherever the pointer rests while typing. If it rests on the console bar or the sidebar there may be no map cell under it; the error message should then say so ("mouse is not over the map").

**Naming a player:**
- an index `0` to `6` (0 = human, 6 = sandworms), as used in the scenario files and the debug switch keys;
- `me`: the player you control now (follows the debug player switch);
- `all`: every player except the worm player, like F4 today (only where it makes sense: `credits`, `lose` does not accept it);
- a house name (`atreides`, `harkonnen`, ...) via `cIniUtils::getHouseFromString()`, only when exactly one player has that house; in a skirmish two players can share a house, so the command then asks for the index.

## Suggested tickets

1. [#1632](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1632): command registry, tokenizer, debug gate (`debug on|off`), targeting, and the first commands (`help`, `win`, `lose`, `credits`, `spawn`, `damage`, `kill`), sharing code with the debug keys. Removes the dead `cGame::onKeyDownDebugMode()`.
2. `speed`, `volume`, `view`, `shroud`, `grid` (section 4b): small, can follow #1632 directly. `ai pause|resume` as its own ticket (needs a runtime flag).
3. (after the open questions) `console.cfg` with `exec`, `alias`, `bind`, `unbind`; `TOGGLE_CONSOLE` in `settings.ini`/`keys.md`; `console.md`.
4. (after 3) debug keys move from `settings.ini` to a shipped `debug.cfg`.
5. (separate, #673) a console scrollback, so output does not only go to the notification area.

Unit tests (Catch2): the tokenizer (quotes, `;`, comments), alias expansion with the depth limit, and player/unit name resolution are pure logic and fit in `tests/` without SDL.

## Open questions for Stefan

1. ~~**Gate strength.**~~ Answered 2026-10-22: debug mode is the gate, switchable with `debug on|off`, and `Alt+C` requires debug mode (section 5).
2. ~~**Targeting.**~~ Answered 2026-10-22: option C (selected units, else the selected structure, else under the cursor, else an error).
3. **Bind versus `settings.ini`.** When a key has both a `bind` and a `settings.ini` action: bind wins with a warning (proposal), or refuse the bind?
4. **Argument order.** Player last and optional (`credits 5000 [player]`, proposal), or player first as in the original list (`credits <player> <n>`)?
5. **`lose <player>` for an AI.** Destroy everything that player owns (proposal), or is "lose" only meant for the human player?
6. ~~**Debug keys.**~~ Answered 2026-10-22: yes, debug features run through commands bound to keys in a text file (section 4b).
7. **Debug mode across missions.** Cheat mode resets when going to the menu or a briefing. Should a debug mode turned on with `debug on` reset there too (proposal: no, it stays on until `debug off`; `-debug` behaves the same today)?
8. **Where binds live.** A `[BINDS]` section in `settings.ini` (one file for every key, existing parser, players already edit it), or `console.cfg` next to it (also holds `alias` and `exec`, Quake style)? Proposal: `console.cfg`, because aliases and binds belong together and the game never writes `settings.ini` anyway; `settings.ini` keeps the named game controls.
