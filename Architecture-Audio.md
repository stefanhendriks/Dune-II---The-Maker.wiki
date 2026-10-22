Back to [Architecture](Architecture)

Origin: [#1449](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1449) (design discussion: dedicated audio manager thread, closed, the comments hold the SDL3_mixer capability check) and [#945](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/945) ("enemy unit approaching" repeats). PR [#1594](https://github.com/stefanhendriks/Dune-II---The-Maker/pull/1594) fixed #945 with a 30 second timer in `cPlayer`; it was closed because the caller should only *request* a sound, and one audio abstraction should decide whether, when and how it plays.

Related tickets: [#1447](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1447) proper sound manager (v0.9.0), [#1446](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1446) dedicated voice track, [#1385](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1385) MIDI pre-render in a background thread, [#412](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/412) panning, [#256](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/256) no repeated music, [#853](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/853) sound settings broken after pressing M, [#1425](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1425) option to mute the spice sound, [#235](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/235) Death Hand launch voice, [#1529](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1529) / [#1549](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1549) audio calls out of `cGame` / `cGameInterface`.

Status: **design proposal, not a committed spec.** No code yet. Open questions for Stefan are at the bottom.

## Goal

1. Every request to play a sound effect, a voice line or music goes through **one** abstraction.
2. Callers only say *what* happened ("play `SOUND_VOICE_09_ATR` for house X at volume V"). They never keep timers, cooldowns or "is this already playing" checks.
3. The abstraction decides: play now, play later (delay or queue), merge with an identical request, or drop (cooldown, too many instances, sound off).
4. Music (mood, playlist, fades, switching on combat) is part of the same abstraction.
5. It runs on the main thread for now, but its boundary is a command queue of plain values, so moving it to an audio thread later is a local change.

Non-goal: world-position math inside the audio code. [`architecture-direction.md`](https://github.com/stefanhendriks/Dune-II---The-Maker/blob/master/.claude/rules/architecture-direction.md) keeps `AudioContext` narrow: no `cMapCamera`, no `cGameObjectContext`. Callers keep computing volume (and later pan) from the world; the audio side receives numbers.

## Today's state (master `76b46df8`)

### Classes

| Class | File | Role |
|---|---|---|
| `cSoundPlayer` | `src/utils/cSoundPlayer.cpp` | SDL3_mixer backend: one music track, a pool of 64 SFX tracks, round robin with two priorities (`kPriorityNormal`, `kPriorityVoice`) via `pickSfxTrack()` (`src/utils/SfxTrackAllocator.h`, unit tested in `tests/utils/test_SfxTrackAllocator.cpp`). Owns its own volume and enabled flags. |
| `AudioContext` | `src/context/AudioContext.cpp` | Thin facade on `GameContext`: `playSound`, `playVoice`, music mood logic (`playMusicByType`, `thinkFast` restart and "attack back to peace"), `toggleMusic`, plus `getSoundPlayer()` as an escape hatch. Plays everything immediately. |
| `cGame` | `src/game/cGame_logic.cpp:1373-1416` | `playSound`, `playSoundWithDistance` (distance and zoom to volume), `playMusicByType*` wrappers that add `isState(GAME_PLAYING)` and the human house. |
| `cGameInterface` | `src/game/cGameInterface.cpp:135-148` | Forwards `playMusicByType` and `playSoundWithDistance` to `cGame`. |

### Call sites (about 60)

- **Direct `AudioContext`** (~25): mouse states (acknowledge sounds), sidebar click, `cItemBuilder` ("construction complete"), `cMiniMapDrawer` (radar on/off voices), `cRefinery`, `cStarPort`, `cOrderProcesser`, `cTellHouseState`, `cPlayer` (selection sounds, "enemy unit approaching"), `cGame` win/lose voices.
- **`playSoundWithDistance` through `cGameInterface`** (~15): unit deaths and squish (`cUnit.cpp`), bullets (`bullet.cpp`, `common.cpp:297`), structure crumble, worm, and the credits tick in `CreditsDrawer.cpp:191`.
- **Music** (~20): state transitions in `cGame_logic.cpp`, `cSelectYourNextConquestState`, `cSetupSkirmishState`, and the attack trigger in `cPlayer::onEntityDiscovered` (`cPlayer.cpp:2145`).
- **Raw `cSoundPlayer` via `getSoundPlayer()`**: `cOptionsState` (enable and volume sliders), `cMainMenuState.cpp:294` (mute key), `cGame_logic.cpp:632-635` (start-up flags).

### Problems this design should solve

- **No policy layer.** Throttling lives in callers or nowhere. #945: `cPlayer` only says "enemy unit approaching" when `playMusicByType(MUSIC_ATTACK, ...)` returns true. When the attack track ends (or never starts), `AudioContext::thinkFast` flips the mood back to peace, and the next discovery event (turrets re-targeting emit `GAME_EVENT_DISCOVERED` every few seconds) says the warning again. The voice depends on music state as a side effect.
- **Music and voice are coupled by hand**: `triggerWithVoice` stops the music and restarts it after a 400 tick `thinkFast` countdown (2 s), so the voice is audible.
- **No same-frame merge**: five tanks dying in one tick start five identical samples.
- **Three sources of truth for "music on"**: `cGameSettings::isPlayMusic`, `cSoundPlayer::m_isMusicEnabled`, and `cMainMenuState` flipping only the settings flag. Likely root cause of #853.
- **Volume key bug** (found while reading): `cSoundPlayer::changeMusicVolume` (`cSoundPlayer.cpp:218`) adds the delta to the 0..128 value and passes it to `setMusicVolume`, which expects 0..10 and multiplies by 12.8 again, so the volume keys jump to maximum. Worth a small separate fix.
- **Voice can be cut off** under heavy load (#1446), only partly mitigated by the priority-aware pool.

## Proposed design

### Shape

```mermaid
flowchart LR
    subgraph Game thread
        C[Callers<br/>units, structures,<br/>states, sidebar] -->|"SoundRequest / MusicRequest<br/>(plain values)"| A[AudioContext<br/>public facade]
        A --> Q[(Command queue)]
    end
    subgraph "Audio side (main thread now, own thread later)"
        Q -->|drain once per tick| P[SoundPolicy<br/>rules, cooldowns,<br/>merge, delays, budgets]
        Q --> M[MusicDirector<br/>mood, playlist, fades]
        P --> B[cSoundPlayer backend<br/>SDL3_mixer tracks, tags]
        M --> B
        B -->|AudioState snapshot| S[(read-only state)]
    end
    S --> A
```

Four pieces, each small:

1. **`AudioContext` (facade, stays the public name on `GameContext`).** Its API becomes request-shaped and never touches SDL directly:
   - `playSound(int soundId, SoundParams params = {})` where `SoundParams` is `{ int volume; float pan; }` computed by the caller (pan is 0 until #412).
   - `playVoice(int voiceId, int house)` (house offset as today).
   - `requestMusic(eMusicMood mood, int house)` and `stopMusic()`.
   - settings commands: `setCategoryVolume(eAudioCategory, int)`, `setMusicEnabled(bool)`, `setSoundEnabled(bool)`.
   - `const AudioState& state()`: read-only snapshot for the options screen (volumes, enabled flags, current mood). This replaces `getSoundPlayer()`.

   Every call only appends an `AudioCommand` (a `std::variant` of small structs, ints, enums and floats only, no pointers into the game) to the queue.
2. **`SoundPolicy` (pure logic, no SDL, unit tested with Catch2).** Drained from `AudioContext::thinkFast()` (already called every 5 ms). Given the current time in ms and the queued commands, it outputs "play sample S on category C with volume V now" decisions. It owns the rule table and all runtime state (last-played times, pending delays, voice queue).
3. **`MusicDirector` (mostly pure logic).** Moves the mood and track-selection code out of `AudioContext::playMusicByType`.
4. **`cSoundPlayer` (backend).** Executes decisions only: pick track, set gain and pan, play, stop, fade. It no longer decides anything and no longer owns enabled flags. A later rename (for example `AudioBackend`) is optional.

### Sound rules

One table, keyed by sound id (voice rules keyed by the Atreides base id), with a default rule for everything not listed, so unlisted sounds behave exactly as today:

| Field | Meaning | Example |
|---|---|---|
| `category` | `UI`, `Voice`, `Combat`, `Economy`, `Ambient` | spice tick: `Economy` |
| `priority` | used when tracks run out (extends today's `kPriorityNormal`/`kPriorityVoice`) | voice above combat |
| `cooldownMs` | minimum time between two plays of this sound (or of its group) | `SOUND_VOICE_09_ATR`: 30000 |
| `cooldownGroup` | optional shared cooldown key, so related lines throttle together | "enemy approaching" and "wormsign" share one, if wanted |
| `interrupt` | what to do when the same sound is still playing: `DoNotPlay`, `Interrupt` (restart), `Overlap` | announcer lines: `DoNotPlay` |
| `maxInstances` | max simultaneous instances of this sound | tank death: 4 |
| `mergeWindowMs` | identical requests within this window become one play at the max requested volume | combat: one tick (100 ms) |
| `delayMs` | default delay before playing | 0 for almost everything |

The `interrupt` field is the same model OpenRA uses for its notification pools (`DoNotPlay`, `Interrupt`, `Overlap`, default `DoNotPlay`), and the cooldown is the same idea as OpenRA's `NotifyInterval` on its attack notifiers (default 30000 ms). Rules start as a `constexpr` table in code; moving them to an INI file is an open question.

### Policy pipeline (per drain)

For each queued request, in order:

1. **Enabled and volume gate**: sound off or category volume 0: drop.
2. **Cooldown**: if `now - lastPlayed[soundOrGroup] < cooldownMs`: drop. This is the whole fix for #945, with no code in `cPlayer`.
3. **Merge**: identical sample already decided within `mergeWindowMs`: keep one, take the max volume. Optionally a small diminishing bonus (for example +20% for 3 or more merged requests) so a big battle still sounds bigger without stacking linearly.
4. **Instance cap and interrupt**: check `maxInstances` and `interrupt` against what is playing (the backend reports per-track sample and category in the snapshot).
5. **Delay**: requests with `delayMs > 0` go to a pending list sorted by due time and re-enter step 1 when due.
6. **Voice channel**: voice lines go to a small announcer queue that plays one line at a time on a dedicated track (absorbs #1446). A queued line that waited longer than its expiry (for example 3 s) is dropped, because an outdated "unit deployed" is worse than silence. This is the usual RTS announcer pattern.
7. **Track budget**: per category a reserved number of the 64 tracks (for example Voice 1 dedicated, UI 4, Economy 4, rest shared). When full, steal by priority (today's `pickSfxTrack`, extended), else drop.

### Music

`MusicDirector` keeps the current behaviour but in one place:

- **Mood** (`MENU`, `PEACE`, `ATTACK`, `BRIEFING`, `CONQUEST`, `WIN`, `LOSE`) and a **playlist per mood** (today's `MIDI_ATTACK01 + rnd(6)` etc.), with "never the same track twice in a row" (#256).
- **Switching**: a new mood starts with a fade-out of the current track (`MIX_StopTrack` with fade frames, already used for SFX) and a fade-in of the next one (`MIX_PROP_PLAY_FADE_IN_FRAMES_NUMBER`).
- **Attack back to peace**: decided by the director (track ended, or no attack request for N seconds), not by "no music playing" in `thinkFast`, which is what made #945 fire repeatedly.
- **Voice over music**: instead of `stopMusic()` plus a 400 tick countdown, the director ducks the music gain while the voice track plays. The voice and music coupling in `cPlayer` (`mayPlayVoice = playMusicByType(...)`) goes away: `cPlayer` requests the voice and requests `ATTACK`; the policy and director decide.
- **One source of truth** for "music enabled": the director's state, persisted to `cGameSettings` by one owner. Fixes the double flags behind #853.
- MIDI decode stutter (#1385) stays a backend concern; the director just asks for the next track early if pre-rendering lands.

### How it fits GameContext and sGameServices

- `AudioContext` stays on `GameContext` (`ctx->getAudioContext()`), as now. Classes keep caching it as their own typed member (`m_audioContext = services->ctx->getAudioContext()`), per the no train-wreck rule. It is created early in `cGame::setupGame()` (`cGame_logic.cpp:628`), so caching stays safe.
- `AudioContext` keeps zero dependencies on world types. The world-to-volume math in `cGame::playSoundWithDistance` moves to a small caller-side helper that returns `SoundParams` from a cell and the camera (it needs `cMapCamera` and map geometry, so it lives on the game side, not in `src/context/`). That removes `playSoundWithDistance` from `cGame` and `cGameInterface` (overlaps #1529 and #1549 tier 3) and gives #412 panning a home: the helper computes `pan`, the backend calls `MIX_SetTrackStereo`.
- Categories map onto SDL3_mixer tags (`MIX_TagTrack`, `MIX_SetTagGain`), so per-category volume (and #1425 "mute the spice sound" as `Economy` volume) is one call.

### Ready for an audio thread (not now)

The design keeps the door open without paying for threads today:

- The **only** shared boundary is the command queue (game thread writes) and the `AudioState` snapshot (audio side writes). Commands are copied values; nothing on the audio side reads game objects or settings directly.
- `SoundPolicy` and `MusicDirector` take the time as a parameter instead of reading a clock, so they can run on any thread and are deterministic in unit tests.
- SDL3_mixer already mixes on its own thread, and its functions are documented safe to call from any thread, so the backend needs no change.
- Moving to a thread later means: replace the `std::vector` queue with a mutex-guarded double buffer (or a single-producer single-consumer ring buffer), publish the snapshot atomically (double buffer plus atomic index), and drain on the audio thread at its own rate. No caller changes.
- Rule until then: no new code calls `cSoundPlayer` directly, and nothing reads audio state except through the snapshot.

## Examples from other games and engines

- **OpenRA** (open source RTS engine, also runs Dune 2000): notification pools declare an `InterruptType` of `DoNotPlay`, `Interrupt` or `Overlap` ([`SoundInfo.cs`](https://github.com/OpenRA/OpenRA/blob/bleed/OpenRA.Game/GameRules/SoundInfo.cs), used in [`Sound.cs`](https://github.com/OpenRA/OpenRA/blob/bleed/OpenRA.Game/Sound/Sound.cs)), and the attack notifiers have a `NotifyInterval` with a default of 30000 ms ([`DamgeNotifier.cs`](https://github.com/OpenRA/OpenRA/blob/bleed/OpenRA.Mods.Common/Traits/Player/DamgeNotifier.cs), [`HarvesterAttackNotifier.cs`](https://github.com/OpenRA/OpenRA/blob/bleed/OpenRA.Mods.Common/Traits/Player/HarvesterAttackNotifier.cs)). The rules are data (YAML), not caller code. This is the closest match to #945.
- **FMOD Studio**: every event has *Max Instances* and a *Stealing* mode (oldest, furthest, quietest, virtualize, none), see the [Event Macros reference](https://www.fmod.com/docs/studio/event-macro-controls-reference.html). A cooldown is not a built-in macro there; games add it in their own layer, which is what `SoundPolicy` is.
- **Wwise**: *playback limits* per sound, bus or game object, with priority and "discard oldest/newest" when the limit is reached, and virtual voices for sounds over the limit. Community discussion of the trade-offs: [limit per container](https://audiokinetic.com/qa/11873/a-global-playback-limit-instead-of-per-sound-playback-limit?show=11882), [kill vs virtual when the limit is hit](https://www.audiokinetic.com/qa/6417/playback-fails-running-akcomponent-playback-limit-enabled). Virtual voices are overkill for D2TM; a per-sound instance cap gives most of the value.
- **Game Programming Patterns, [Event Queue](https://gameprogrammingpatterns.com/event-queue.html)**: uses exactly this audio case. `playSound()` only enqueues, `update()` processes; it covers aggregating duplicate requests and moving the processing to another thread.
- **Audio thread with a command queue**: [Jack Campbell, C++ Game Audio Engine Part 1: Multithreaded Architecture](https://www.jackcampbellsounds.com/2017/03/17/multithreadedarch.html) (also referenced in #1449): the game thread only pushes commands, the audio thread drains them.
- **SDL3_mixer building blocks**: tags for categories ([`MIX_TagTrack`](https://wiki.libsdl.org/SDL3_mixer/MIX_TagTrack), [`MIX_SetTagGain`](https://wiki.libsdl.org/SDL3_mixer/MIX_SetTagGain), [`MIX_StopTag`](https://wiki.libsdl.org/SDL3_mixer/MIX_StopTag)), fades on stop ([`MIX_StopTrack`](https://wiki.libsdl.org/SDL3_mixer/MIX_StopTrack)), all documented as safe to call from any thread. Overview: [SDL3_mixer quick reference](https://wiki.libsdl.org/SDL3_mixer/QuickReference).

## Migration plan (small PRs)

Each step keeps the game behaving as before unless the step says otherwise, and adds Catch2 tests for the pure parts.

1. **`SoundPolicy` skeleton plus rule table** with only a default rule, time passed in, unit tests for cooldown, merge and instance cap. Not wired in yet.
2. **Queue inside `AudioContext`**: `playSound` and `playVoice` enqueue, `thinkFast` drains through `SoundPolicy` into `cSoundPlayer`. The default rule plays everything immediately, so no audible change (at most 5 ms later).
3. **#945**: add the rule for "enemy unit approaching" (and decide on wormsign, see questions) with a 30 s cooldown. Remove the `mayPlayVoice` return-value coupling in `cPlayer`. Closes #945.
4. **Combat merge and instance caps** for death, explosion and bullet sounds.
5. **Voice channel**: dedicated voice track and announcer queue with expiry. Absorbs #1446.
6. **Remove `getSoundPlayer()`**: options screen, main menu and start-up flags use `AudioContext` commands and the `AudioState` snapshot. One source of truth for enabled flags (#853). The volume key bug can ride along here or go first as its own tiny fix.
7. **`MusicDirector`**: move mood and track selection out of `AudioContext`, no immediate repeats (#256), fades, ducking instead of stop plus countdown.
8. **Caller-side positioning helper**: replace `cGame::playSoundWithDistance` and its `cGameInterface` forwarder (#1529, #1549), add pan (#412).
9. **Categories as SDL tags** with per-category volume (#1425 becomes a setting).
10. **Later, not planned now**: audio thread (thread-safe queue and snapshot). Only when there is a reason, for example #1385 or profiling.

## Open questions for Stefan

1. **Name**: keep `AudioContext` as the public facade (no churn for ~40 call sites) and add `SoundPolicy` and `MusicDirector` behind it, or introduce a new `AudioManager` and retire `AudioContext`? Proposal: keep `AudioContext`.
2. **Time base for cooldowns**: real time (what the player hears; proposal) or game time (scales with game speed and pause)?
3. **Shared cooldowns**: should "wormsign" and "enemy unit approaching" throttle each other, or each have its own 30 s?
4. **Rule storage**: rules as a table in code first (proposal), or straight into an INI file so modders can tune them like OpenRA's YAML?
5. **Merge loudness**: identical sounds in one tick play once at max volume, or once with a small "bigger battle" bonus?
6. **Scope of #1447**: treat this page as the sound-manager half of #1447 (asset validation stays separate in the Data repo)?
