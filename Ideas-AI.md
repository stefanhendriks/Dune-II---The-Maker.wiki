Back to [Ideas](Ideas)

## Smarter units under threat

*Originally [#197](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/197) (2020), see the [forum post](https://forum.dune2k.com/topic/20495-d2tm-progress/?do=findComment&comment=402295).*

Units still behave simply when under threat. Two things to think through:
- General guard behaviour, including when to give up chasing a unit while guarding.
- Enemy AI attack behaviour: also about chasing, but smarter about its surroundings.

Today units have a guard mode (`cUnit::thinkFast_guard()`), and AI brains respond to attacks through `cRespondToThreatAction`.

Related: [Dune 2 unit modes](Ideas-Units#dune-2-unit-modes) (Area Guard, Ambush, Hunt).

## Skirmish AI harasses enemy harvesters

*Originally [#206](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/206) (2020).*

- The AI can start a "harass enemy harvesters" mission: a small, fast group that hunts harvesters instead of attacking the base.
- When your own harvester is attacked, react: let it retreat, or send a force to deal with the attackers.

Status of the pieces:
- The mission kind exists (`PLAYERBRAINMISSION_KIND_HARASS`) but has no implementation (`cPlayerBrainMission.cpp`, the `// TODO` around line 84) and no brain creates it.
- The reaction largely exists: `cRespondToThreatAction` sends an idle harvester under attack back to a refinery (or retreats it to the base) and orders other units to engage the attacker. Used by both the campaign and skirmish brains.
