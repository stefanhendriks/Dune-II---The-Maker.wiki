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

Related open tickets: [#239](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/239) combine chopped-up voice samples into sentences, [#1446](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1446) dedicated mixer track for voices, [#1077](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1077) Sardaukar announcer.
