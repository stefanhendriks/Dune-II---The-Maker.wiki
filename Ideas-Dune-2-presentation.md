Back to [Ideas](Ideas)

Pieces of the original Dune 2 look and presentation that D2TM does not have (yet).

## Structures on Dune 2 style slabs (toggle)

*Originally [#125](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/125) (2020), player feedback.*

Some players prefer the Dune 2 way of drawing structures: with concrete slabs beneath them. Make it a toggle.

Note: it is not just drawing 4 slabs. Dune 2 renders a "2x2 slab" graphic under the structure; check the real Dune 2 graphics for this.

## Dune 2 intro

*Originally [#128](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/128) (2020).*

Play the Dune 2 intro when the game starts. An older D2TM version had animated GIFs for the intro that might be reusable. The original ticket lists the intro scenes with their durations and links a recording.

Questions before this can be planned:
- Source: convert the original WSA animations and voice lines, or reuse the old GIFs?
- Assets belong in the Data repo (`Dune-II---The-Maker-Data`); the game needs a playback state (and a way to skip it).

## Campaign cutscenes

*Originally [#129](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/129) (2020), extension of the intro.*

Same idea for the cutscenes during the campaign (and the house endings). Builds on whatever playback the intro gets. The game ending itself is tracked in [#131](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/131) and [#675](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/675).

## More mentat voice lines

*Originally [#186](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/186) (2020).*

Dune 2 has more in-game voice lines than D2TM plays, e.g. "<house> unit destroyed", "Missile launched", "Base is under attack". Analyse which lines Dune 2 uses and when, then add them, with a setting for how chatty the mentat is.

Today D2TM plays a handful of lines (construction complete, harvester deployed, radar on/off, unit deployed, reinforcements, enemy approaching, wormsign, mission won/lost) through `AudioContext::playVoice()`.

Related open tickets: [#1446](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1446) dedicated mixer track for voices, [#1077](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1077) Sardaukar announcer.

See also [Composable mentat sentences](#composable-mentat-sentences) below.

## Composable mentat sentences

*Originally [#239](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/239) (2020).*

Today each in-game mentat line ("Construction complete", etc.) is one fixed WAV sample per house (`SOUND_VOICE_01_ATR` .. `SOUND_VOICE_10_ORD` in `gfxaudio.h`). Dune 2 instead uses chopped-up samples (words and short phrases) and combines them into sentences.

The idea: do the same, and make the combinations configurable (e.g. in an INI file), so new sentences can be made without new recordings. That also makes it a [Modding](Ideas-Modding) hook, and an easy way to get more of the Dune 2 voice lines above.

Points to work out:
- Where the word samples come from (Dune 2 voice files) and how they are packed; assets belong in the Data repo (`Dune-II---The-Maker-Data`).
- Playing a sequence of samples back to back, on the voice track ([#1446](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1446)).

Related open ticket: [#235](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/235) "Missile launched" when a Death Hand is launched (can be done with a single sample, does not need this).

## Mentat encyclopedia

*Originally [#770](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/770).*

In Dune 2 the mentat is also an in-game reference: pick a subject (the current briefing: advice and orders; the houses; structures and units) and the mentat talks about it next to a picture or animation of the subject. D2TM's mentat only does briefings, house introductions and win/lose talk. The original ticket has screenshots and a video.

Points to work out:
- Which subjects are listed and whether the list grows with the mission (tech level).
- Where texts and animations come from; assets belong in the Data repo (`Dune-II---The-Maker-Data`).
- A button to open it from the game, pausing the game meanwhile.
- Related: mentat animations from overlay frames [#1834](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1834).
