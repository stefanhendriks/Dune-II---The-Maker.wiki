Back to [Ideas](Ideas)

## Experience / veterancy

*Originally [#273](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/273) (2021), suggested on Discord.*

- Optional, for both skirmish and campaign.
- XP needed per level: `(L+1)^2 - 1`, so players can easily calculate what a level costs.
- Rewards per level: +10% damage, less damage received (divided by the same factor, rounded up, minimum 1), some extra movement speed (%), and +1 range every X levels (the same for all units).

Note: units already track `fExperience`, and there is an open question whether units lose veterancy ([#816](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/816)).

## Transport lanes

*Originally [#789](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/789) (2025), a community suggestion.*

Give players indirect control over carry-alls:
- The player places two markers, **A** and **B**. Markers behave like small structures: clickable, have health, can be destroyed, can be placed on any non-mountain tile.
- A unit that enters marker A calls for a carry-all, which brings it to marker B. One unit per marker at a time; on arrival it is pushed out of B, and units wait at A for a free carry-all.
- The number of lanes depends on how many of a certain structure you have (e.g. one lane per High-Tech factory).
- When a marker is destroyed, placing it again costs something (cool-down or credits).
- Result: units can be moved over large distances, but only one or two at a time, never a whole army.

Related open tickets: [#1219](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1219) starports as transport lanes, [#671](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/671) vehicle crews and transports, [#584](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/584) carry-all logic refactor.

## Saboteur attracts sandworms

*Originally [#153](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/153) (2020), a suggestion from Twitter to make the Saboteur more interesting.*

A Saboteur that attracts sandworms: risky to send over open sand, so getting it to its target (to infiltrate and detonate a structure) becomes a real decision. Today the sandworm brain (`cPlayerBrainSandworm`) just moves worms to random cells; an attraction would need a target preference there.

## Dune 2 unit modes

*Originally [#185](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/185) (2020).*

Dune 2 has unit modes: Guard, Area Guard, Ambush, Hunt, Harvest, Sabotage. D2TM has Guard (units attack enemies nearby without chasing them, [#278](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/278), `canGuard` in the unit info). The other modes don't exist; player orders are move, attack, repair, capture and unload (`eUnitActionIntent`). Modes could also give the AI and scenario files a way to place units in ambush or hunting mode, as Dune 2 scenarios do.

Related open ticket: [#197](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/197) improve unit AI under threat.
