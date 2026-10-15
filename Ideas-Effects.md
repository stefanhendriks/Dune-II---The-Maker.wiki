Back to [Ideas](Ideas)

## Screen shake when a sandworm eats a unit

*Originally [#259](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/259) (2021), a suggestion from Twitter.*

Let the screen shake a bit when a sandworm eats a unit. Needs testing first to see how it looks. The screen shake system (`cScreenShake`) already exists, so this is mostly tuning.

Related open ticket: [#258](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/258) the eaten unit should stay visible for a while and disappear into the worm's mouth.

## Wrecks and dead bodies stay longer

*Originally [#67](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/67) (2020), an experiment.*

What would a battle look like if dead infantry and destroyed tanks stayed on the sand much longer, instead of fading out after a short time? Something to try out and judge by eye.

Dead infantry and squished infantry are particles (`D2TM_PARTICLE_DEADINF01/02`, `D2TM_PARTICLE_SQUISH01..03`); how long they stay is driven by `TIMER_dead` in `cParticle`. An experiment could start by making that lifetime configurable. Watch the particle pool size if remains stay for minutes.
