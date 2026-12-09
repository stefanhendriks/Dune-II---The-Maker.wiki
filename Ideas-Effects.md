Back to [Ideas](Ideas)

## Screen shake when a sandworm eats a unit

*Originally [#259](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/259) (2021), a suggestion from Twitter.*

Let the screen shake a bit when a sandworm eats a unit. Needs testing first to see how it looks. The screen shake system (`cScreenShake`) already exists, so this is mostly tuning.

Related: [Sandworm swallows a unit slowly](#sandworm-swallows-a-unit-slowly).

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

## Wheeled units wobble over rocky terrain

*Originally [#191](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/191) (2020).*

Let wheeled units (Trike, Quad, and maybe the Harvester and MCV) wobble a little when they drive over rock or mountain cells, so the terrain feels rougher than sand. Purely visual: a small, random pixel offset (or alternating offset) when drawing the unit, only while it moves over a rocky cell. Units have no such draw offset today.

## Smoother outer edges of the map

*Originally [#195](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/195) (2020), see the [forum post](https://forum.dune2k.com/topic/20495-d2tm-progress/?do=findComment&comment=402290).*

The map ends with sharp edges and corners. Instead, let it fade to black: render the outermost border and draw a special "fade to black" tile on top of it (not fog of war). Purely visual, units can't drive onto these cells, so the fade has to be short.

Today the outer border cells are simply not drawn (`cMapDrawer.cpp`, the "skip outer border cells" check around line 189), which gives the hard edge.

## Sandworm swallows a unit slowly

*Originally [#258](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/258) (2021), see the [tweet](https://twitter.com/dune2themaker/status/1433353251508924418).*

Today an eaten unit disappears at once. Instead:
- the sandworm starts eating, more slowly;
- the unit stays visible and quickly shrinks, as if it goes into the worm's mouth;
- the worm's animation continues, and maybe the worm looks bigger while eating.

Fits together with the screen shake above.

## Own-team halos under units

*Originally [#1971](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1971) (2026), an idea from The Quarter Master.*

- An options toggle draws a round halo under your own team's units, in your team colour, 60 to 70% opaque, in one pass before all units are drawn.
- Later, house colours could move from the unit sprites to the halos, so an enemy faction stays a bit mysterious: you see it is Harkonnen, but no more.
- Helps with two same-house players looking alike ([#76](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/76)) and with Fremen vs Fremen ([#1423](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1423)).
- Code fit: `cUnitDrawer::draw()` draws per unit; a halo pass fits before `draw_units()` in `cDrawManager::drawCombatState()`; the colour comes from `cPlayer::getColors()`. A neutral sprite base (no house colours) needs new art.

Open questions, not decided:
1. Add halos on top of house colours first, or replace the sprite colours? (Suggestion: add first, default off.)
2. Own team only, or allies dimmer and enemies none? (Suggestion: own full, allies dimmer, enemies none.)
3. Player colour (see #76) or house colour? (Suggestion: player colour, house colour as default.)
4. Units only, or structures too? (Suggestion: units only.)
