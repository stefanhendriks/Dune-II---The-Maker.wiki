Back to [Architecture](Architecture)

Origin: [#734](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/734) (Quake style console to manipulate game state). Related: [#673](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/673) (in-game chatbox, which holds the status of the current console), [#188](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/188) (closed: cheat and debug keys only with `-debug`), [#729](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/729) (the game never writes `settings.ini`).

Status: **idea and design phase, not a committed spec.** Reworked 2026-10-24 (Stefan): every console command starts with `/`, typing `/` shows auto-completion suggestions, and `/help` lists all known commands and key bindings. No code yet. First ticket: [#1632](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1632) (command registry and the first cheat commands). Open questions for Stefan are at the bottom.

## Goal

A console in the style of Quake and Half-Life: type a command and something happens in the game. Every command starts with `/` (as in most game chats), and the console helps you find them: typing `/` opens a list of suggestions, and `/help` prints everything that can be typed or pressed. Commands can be bound to a key in `settings.ini` (a `[BINDS]` section, no extra file). The first commands are cheats for testing (`win`, `lose`, `credits`, `spawn`, `damage`), so they must not be usable in normal play.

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

Open PR [#1534](https://github.com/stefanhendriks/Dune-II---The-Maker/pull/1534) (viewport bookmarks) remaps these: all debug actions to Shift+Tab+F<n> (F2 win, F3 lose, F4 credits, F5 reveal, F6 carryalls, F7 destroy, F8 ornithopter, F9 worm, F10 damage, F12 clear shroud) and the player switch to Tab+0..3; F1 to F5 and Alt+F1 to F5 become the bookmark keys. Section 3 builds on that scheme.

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

- `ConsoleCommandRegistry` (new classes, so no `c` prefix) maps lowercase names to commands.
- `GuiConsoleMessageParser` becomes a tokenizer plus a call into the registry. The `key value` scheme and the odd word count check go: commands take **positional arguments**, like Quake.
- The registry checks `isCheat` and `needsGamePlaying` before calling the handler, and prints the usage line when the argument count is wrong. Handlers only do the work.
- Built-in commands (`help`, `echo`, `debug`, `bind`, `unbind`) are registered by `cGame`. Gameplay commands are registered by `cGamePlaying`, which `cCreatorState` creates once and caches, so it can register in its constructor with handlers that use its own `m_objects` / `m_info`.
- **The debug keys and the commands share one implementation.** Each debug key body moves into a named `cGamePlaying` method (`debugWin()`, `debugGiveCredits(player, amount)`, ...). The key action and the console command both call it. This adds no new `cGameInterface` call sites (the existing `setMissionWon()` call just moves), in line with [Removing cGameInterface](Architecture-Removing-cGameInterface).

### 2. Syntax

**The `/` prefix (Stefan, 2026-10-24).** Every console command is preceded by `/`: `/credits 5000`, `/spawn quad`, `/help`.
- Input that does not start with `/` is not a command. Today the console only echoes it to the notification area. Once the chatbox exists (#673), non-`/` text becomes a chat message, which is the reason for the prefix: one input line, no ambiguity. Until then the console answers with a hint ("Commands start with /, type /help").
- The `/` is part of the typed line only. The registry stores names without it (`credits`), and `[BINDS]` / `[ALIASES]` values (section 3) are written without it, so `Shift,Tab,F4=credits 5000 all` stays as it is. A leading `/` in those values is accepted and ignored.
- With `;` on one line, each command carries its own prefix when typed (`/credits 1000; /echo kaching`); the prefix is optional after the first `;` (open question 9).

Further rules, Quake style, which every `.cfg` user knows:
- tokens are separated by spaces; double quotes group a token: `/bind Shift,Tab,F4 "credits 10000; echo kaching"`;
- `;` separates commands on one line;
- `//` starts a comment (in files);
- command names are case insensitive; arguments keep their case.

### 2b. Auto-completion

Typing `/` in the console shows suggestions (Stefan, 2026-10-24). The registry already knows every command name, usage and help line, so the suggestions come from it.

- **Command names.** After `/`, a list of all registered commands that start with what has been typed so far (`/` shows all, `/cr` narrows to `credits`). Each entry shows the usage and the one line help. Cheat commands are shown while debug mode is off, marked `(debug)`, like in `/help`.
- **Accepting.** `Tab` completes to the longest common prefix, or to the only match. Up and Down move through the list, Enter or `Tab` takes the highlighted entry. Escape closes the list but keeps the text.
- **Arguments (second step).** After the command name, the same list can offer values the registry can enumerate: unit names for `/spawn`, `me`, `all`, `0` to `6` and house names for a player argument, `on` / `off` for `/debug`, and command names for `/help <command>`. Each command declares this with an optional "complete" callback next to its handler, so the first version can ship names only.
- **Where it is drawn.** `GuiConsole` is a one line input at the bottom (`src/gui/GuiConsole.cpp`). The list is drawn above it, limited to about 8 rows with a "+N more" line, so it never covers more than a small part of the screen. It has no dependency on the notification area.
- **Key clash to check.** Is `Tab` free while the console has focus? Tab is a modifier token for debug binds (#1534), but those are game keys and should not reach the console while it is open. The console must swallow its keys first (to verify in the design of the first ticket).
- **Testing.** Matching is pure logic (prefix filter, common prefix, argument candidates) and fits in a Catch2 test without SDL.

### 3. Binds in `settings.ini`

Decided by Stefan (2026-10-22): **no extra file.** Key-to-command binds go in a `[BINDS]` section of `settings.ini`, next to `[KEYS]`. There is no `console.cfg`, no `debug.cfg` and no `exec`.

Key scheme: this section assumes PR [#1534](https://github.com/stefanhendriks/Dune-II---The-Maker/pull/1534) (viewport bookmarks) is merged as it stands. That PR moves the bookmarks onto F1 to F5 (jump) and Alt+F1 to F5 (save), moves every debug action to **Shift+Tab+F<n>** and the player switch to **Tab+0..3**, and makes `Tab` a real modifier token (`requireTab` in `s_KeyBinding`, parsed by `parseBinding()`, part of `checkForClashes()`).

```ini
[BINDS]
# <keys>=<commands>; key names and modifiers (Ctrl, Alt, Shift, Tab) as in [KEYS]; ; separates commands
Shift,Tab,F2=win
Shift,Tab,F3=lose
Shift,Tab,F4=credits 5000 all
Shift,Tab,F5=reveal
Shift,Tab,F6=killcarryalls
Shift,Tab,F7=kill
Shift,Tab,F8=spawn ornithopter
Shift,Tab,F9=spawn sandworm
Shift,Tab,F10=damage
Shift,Tab,F12=clearshroud
Tab,0=view 0
Tab,1=view 1
Tab,2=view 2
Tab,3=view 3
```

These are exactly the #1534 `DEBUG_*` keys, so nothing changes for anyone who learned them.

- **Format**: the left side is a key in the `[KEYS]` format (SDL scancode name, modifiers `Ctrl`, `Alt`, `Shift`, `Tab` as in `Shift,Tab,F2`), parsed by the existing `cKeyBindings::parseBinding()` into an `s_KeyBinding`; the right side is one or more commands. The line splits on the first `=`, so commands may contain `=`.
- **Loading**: `cIniFile` already stores `[BINDS]` lines as key/value pairs, but `cSection` has no way to list its keys (`cKeyBindings::loadFromSection()` only looks up the action names it knows). A small `cSection` accessor that returns all entries is needed. Duplicate keys: the last line wins (`cSection::addValue()` already logs it).
- **Matching**: binds use the same `cKeyBindings::matches()` as actions. Since #1534 a modifier that is held but not required blocks the match, so `Shift,Tab,F2` does not fire on Alt+F2 and a plain `F2` bind would not fire while Tab is held.
- **Runtime**: binds fire when the key is pressed while the console is closed. The command goes through the registry, so the debug gate (section 5) applies: `F2=win` does nothing while debug mode is off.
- **`bind` / `unbind` commands**: change binds for the current session only. The game never writes `settings.ini` (#729), so a bind that should stay goes in the file.
- **Aliases** come later, in their own follow-up (section 3b), not in the first work.

**Relation to `[KEYS]` and `keys.md`:**
- `[KEYS]` stays the place for the named game controls (`eKeyAction`): scrolling, groups, repair, and so on.
- `[BINDS]` attaches **command strings** to keys. That is new: today a key can only trigger a fixed action.
- **Conflicts**: `[BINDS]` entries go into the same `cKeyBindings::checkForClashes()` map as the actions (scancode plus Ctrl/Alt/Shift/Tab), so a bind on a key that an action already uses is logged at startup. Example: `F2=win` collides with `JUMP_TO_VIEWPORT_BOOKMARK_2` and `Alt,F2=...` with `SAVE_VIEWPORT_BOOKMARK_2`; the defaults above avoid both. On a clash the bind wins (open question 3).
- The console toggle key gets its own action, `TOGGLE_CONSOLE`, in `[KEYS]` and `keys.md` (the leftover item from #673). It cannot be a bind, otherwise a broken bind locks you out of the console.
- `keys.md` gets a short "Console" section: the toggle key, the default binds, and a pointer to a new `console.md` (repo root, next to `keys.md`) with the command list. `.claude/rules/key-bindings.md` already requires `keys.md` and `resources/bin/settings.ini` to be updated together; that covers `[BINDS]` as well.

**Debug keys, subsume or complement?** In two steps:
1. Complement: commands and `DEBUG_*` keys call the same methods (section 1). No behaviour change.
2. Subsume, once `[BINDS]` works: the `DEBUG_*` entries leave `[KEYS]`, the `eKeyAction` enum and `keys.md`, and the shipped `settings.ini` gets the default `[BINDS]` above (same keys). Debug mode is the guard (section 5). The "TAB held" check before `cGamePlaying::onKeyDownDebugMode()` can then go, because `Tab` is part of each binding.

### 3b. Aliases in `settings.ini` (later follow-up)

Stefan (2026-10-22): a good idea, but separate from the first work ([#1632](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1632)) and after `[BINDS]`.

An alias is a reusable name for a command list. It differs from a bind in what triggers it: a bind attaches commands to a **key**, an alias attaches them to a **new command name**, which you can then type, use in a bind, or use in another alias.

```ini
[ALIASES]
# <name>=<commands>
rich=credits 10000; echo kaching
army=spawn "siege tank" me 5; spawn launcher me 3

[BINDS]
Shift,Tab,F11=army
```

- Loaded at startup like `[BINDS]` (same `cSection` accessor). An `alias <name> "<commands>"` console command adds one for the session only (the game never writes `settings.ini`).
- An alias may not shadow a built-in command (logged and skipped).
- Expansion has a depth limit (for example 8), so `a=b` plus `b=a` prints an error instead of hanging.
- The registry resolves aliases before commands; the debug gate applies to each expanded command, so an alias of cheats does nothing while debug mode is off.
- Catch2 tests: expansion, the depth limit, shadowing.

### 4. First commands

| Command | Does | Replaces |
|---|---|---|
| `/help [command]` | list every known command and key binding; or the usage of one command (see below) | today's `help` |
| `win` | mission won | F2 |
| `lose [player]` | without argument: mission lost. With an AI player: destroy all units and structures of that player, so the normal win/lose check decides what happens next | F3 |
| `credits <amount> [player]` | set credits; `+500` / `-500` adds or subtracts | F4 |
| `spawn <unit> [player] [count]` | create units at the mouse cell; when the mouse is not on the map, at the player's focus cell (the cell `H` centres on) | F8, F9 |
| `damage [amount]` | damage the targets (section 6) by `amount`; without amount: down to 25 HP like today | Shift+F5 |
| `kill` | destroy the targets | Shift+F4 |

**`/help` lists everything you can execute** (Stefan, 2026-10-22; `/` prefix and "all known bindings" 2026-10-24). `/help` without argument prints one line per command, with its usage and the key bound to it, so the player sees both what can be typed and what can be pressed. Keys bound to something that is not a command name still get their own line, so no binding is missing from the list:

```
/win                         [Shift+Tab+F2]
/credits <amount> [player]   [Shift+Tab+F4]
/spawn <unit> [player] [count]  [Shift+Tab+F8: spawn ornithopter]
/debug on|off
```

- In [#1632](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1632) the key comes from the `DEBUG_*` action that shares the command's method (section 1); once `[BINDS]` exists, from the binds (a bind with arguments shows its full command string, as in the `spawn` line). Every bind whose command is not a registered command name (later: aliases) is listed too, so no bound key is missing.
- The key text needs a small helper that turns an `s_KeyBinding` into `Shift+Tab+F2`; `cKeyBindings::checkForClashes()` already builds that string for its log line and can share it.
- Cheat commands are listed always, marked `(debug)` while debug mode is off, so the player knows they exist and how to enable them.
- `/help <command>` prints the one line help text plus usage.
- Output limit: everything goes to the notification area today. It has no maximum, stacks lines 20 px apart, and re-sorts on every add with `std::sort` on the timer, which is not stable: lines added in the same tick can come out in random order. `help` needs either `std::stable_sort` there or a scrollback (#673); with about 15 commands the list also fills most of a 768 px high screen. Proposal for #1632: switch to `std::stable_sort` and keep the list short (group the `view 0..3`-style binds on one line); the scrollback stays a separate ticket.

Unit names come from `cIniUtils::getUnitTypeFromString()`, which already accepts the scenario names case insensitively (`quad`, `trike`, `siegetank`, `sonictank`, `raider`, `ornithopter`, `sandworm`, ...). Names with a space need quotes (`"siege tank"`). An unknown name prints the error plus a hint to run `help spawn`. `spawn sandworm` defaults to the worm player (6), like F9.

**Argument order.** The task listed `credits <player> <n>` and `spawn <unit> <player>`. The proposal puts the player **last and optional** everywhere, defaulting to `me`, so `credits 5000` and `spawn quad` cover the common case. (Open question 4.)

Later, without design work: `reveal` (F5), `killcarryalls` (F6), `clearshroud` (clear shroud around the mouse cell), toggles for the debug flags in `cGameSettings`, and read-only info commands such as `status` (credits, power, unit counts per player), which do not need debug mode.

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

**Keys run commands (Stefan's idea).** Once the commands above exist, the debug features run through one path: a key is bound to a command in a text file, and the command does the work. That is step 2 of "Debug keys, subsume or complement?" in section 3 (default `[BINDS]` entries in `settings.ini`), so open question 6 is answered: yes.

### 5. Gate: debug mode, switchable in game

Decided by Stefan (2026-10-22): debug mode is the gate, and it can be turned on and off during the game from the console.

- New command `debug on|off` (also `debug 1|0`; without argument it prints the current state). It is not a cheat command itself, so it always works. `-debug` on the command line still turns it on at startup.
- Every command has `isCheat`. A cheat command only runs when **debug mode is on**. Otherwise the console prints "Debug mode is off (type: debug on)." Non-cheat commands (`help`, `echo`, `debug`, `bind`, `unbind`, info commands) always work.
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
2. `speed`, `volume`, `view`, `shroud`, `grid`, `reveal`, `killcarryalls`, `clearshroud` (sections 4 and 4b): small, can follow #1632 directly. `ai pause|resume` as its own ticket (needs a runtime flag).
3. `[BINDS]` in `settings.ini` (with the `cSection` accessor), `bind`, `unbind`; `TOGGLE_CONSOLE` in `[KEYS]`/`keys.md`; `console.md`.
4. (after 3) `DEBUG_*` actions leave `[KEYS]`; the debug features ship as default `[BINDS]` entries.
4b. (after 3) `[ALIASES]` section and `alias` command (section 3b).
5. (separate, #673) a console scrollback, so output does not only go to the notification area.

Unit tests (Catch2): the tokenizer (quotes, `;`), the `[BINDS]` line parsing, alias expansion (section 3b), and player/unit name resolution are pure logic and fit in `tests/` without SDL.

## Open questions for Stefan

1. ~~**Gate strength.**~~ Answered 2026-10-22: debug mode is the gate, switchable with `debug on|off`, and `Alt+C` requires debug mode (section 5).
2. ~~**Targeting.**~~ Answered 2026-10-22: option C (selected units, else the selected structure, else under the cursor, else an error).
3. **Bind versus `settings.ini`.** When a key has both a `bind` and a `settings.ini` action: bind wins with a warning (proposal), or refuse the bind?
4. **Argument order.** Player last and optional (`credits 5000 [player]`, proposal), or player first as in the original list (`credits <player> <n>`)?
5. **`lose <player>` for an AI.** Destroy everything that player owns (proposal), or is "lose" only meant for the human player?
6. ~~**Debug keys.**~~ Answered 2026-10-22: yes, debug features run through commands bound to keys in a text file (section 4b).
7. **Debug mode across missions.** Cheat mode resets when going to the menu or a briefing. Should a debug mode turned on with `debug on` reset there too (proposal: no, it stays on until `debug off`; `-debug` behaves the same today)?
8. ~~**Where binds live.**~~ Answered 2026-10-22: a `[BINDS]` section in `settings.ini`, no extra file (section 3).
9. **Prefix after `;`.** On a line with several commands, must each one carry `/` (`/a; /b`), or only the first (`/a; b`, proposal: optional, both accepted)?
10. **Text without `/`.** Hint only until the chatbox exists (proposal), or already send it as a chat message to the notification area?
11. **Auto-completion scope.** Names only in the first version, with arguments (units, players) as a follow-up (proposal), or both at once?
