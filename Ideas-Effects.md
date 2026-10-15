Back to [Ideas](Ideas)

## Screen shake when a sandworm eats a unit

*Originally [#259](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/259) (2021), a suggestion from Twitter.*

Let the screen shake a bit when a sandworm eats a unit. Needs testing first to see how it looks. The screen shake system (`cScreenShake`) already exists, so this is mostly tuning.

Related open ticket: [#258](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/258) the eaten unit should stay visible for a while and disappear into the worm's mouth.

## Wrecks and dead bodies stay longer

*Originally [#67](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/67) (2020), an experiment.*

What would a battle look like if dead infantry and destroyed tanks stayed on the sand much longer, instead of fading out after a short time? Something to try out and judge by eye.

Dead infantry and squished infantry are particles (`D2TM_PARTICLE_DEADINF01/02`, `D2TM_PARTICLE_SQUISH01..03`); how long they stay is driven by `TIMER_dead` in `cParticle`. An experiment could start by making that lifetime configurable. Watch the particle pool size if remains stay for minutes.

## Rounder Death Hand explosion

*Originally [#152](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/152) (2020), an experiment.*

In Dune 2 the Death Hand explosion is a square. Try a rounder explosion, closer to how D2TM4J looked (the ticket links a video).

Today (`bullet.cpp`, the damage loop around line 311) the damage already falls off with the distance from the centre, but an explosion particle is spawned on every cell of the square (`explosionSize = 7` for `ROCKET_BIG`), so it still looks square. Smoke is already added (20% chance per cell). An experiment could skip particles on cells outside the radius, or scale them with the damage factor.

## Sand impact when a rocket misses

*Originally [#182](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/182) (2020).*

Dune 2 shows a small "sand impact" animation when a rocket lands on sand without hitting anything. In D2TM a missed rocket shows the same `deathParticle` explosion as a hit. Needs a sand-impact particle (asset in the Data repo) and a check in the bullet's impact code whether anything was hit.
