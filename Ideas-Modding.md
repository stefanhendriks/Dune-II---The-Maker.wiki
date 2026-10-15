Back to [Ideas](Ideas)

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
