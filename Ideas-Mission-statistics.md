Back to [Ideas](Ideas)

## More statistics for the scoring screen

*Originally [#102](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/102) (2020).*

A scoring screen after a won mission exists since [#1454](https://github.com/stefanhendriks/Dune-II---The-Maker/pull/1454) (`cScoringState`, fed by `cMissionStatsCollector`). Per player it tracks: units built / lost / destroyed, structures built / lost / destroyed, damage dealt and received, plus the mission time. An overall score is tracked in [#1473](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1473).

Inspiration: the scoring screens of Dune 2, Dune 2000 and C&C (screenshots in the original ticket), and the Dune 2 score algorithm discussed on [forum.dune2k.com](https://forum.dune2k.com/topic/21517-dune-2-score-algorithm-and-several-problems-i-encountered/).

Candidate statistics to add:

| Group | Statistics |
|---|---|
| Totals | Total time, total score (Dune 2 score system) |
| Spice | Harvested; spent on units, structures, upgrades and at the starport; stolen (capturing silos/refineries); lost (destroyed or captured silos/refineries) |
| Units | Built, lost, killed; eaten by worms; captured (Deviator) |
| Infantry | Built, lost, killed; crushed by you; crushed by the enemy |
| Wheeled units | Built, lost, destroyed |
| Tanks | Built, lost, destroyed |
| Aircraft | Built, lost, destroyed |
| Structures | Built, lost, destroyed |
| World | Worms killed (or deterred), spice blooms detonated |

See also [Win conditions](Ideas-Win-conditions): the same stats could drive "mine X spice" style conditions.
