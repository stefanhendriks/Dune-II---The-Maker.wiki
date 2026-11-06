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

## Sandworm variants

*Originally [#342](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/342) (idea from Discord).*

Let sandworms differ per worm: length (a different way of spawning the trail), aggressiveness (not hardcoded) and appetite.

Today all worms are identical: `cPlayerBrainSandworm::think()` applies the same logic to every worm, and `D2TM_PARTICLE_WORMTRAIL` is spawned unconditionally on every move (`cUnit.cpp:1013`). No per-worm trait exists in `cUnit` or the unit info. Treat the traits as independent pieces:

- Appetite: nearly free on top of [#343](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/343) (prefer spicy locations) and [#704](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/704) (blooms and worms).
- Trail length: small, one call site plus a per-worm value.
- Aggressiveness: bigger, the attack and eat triggers are hardcoded in several `isSandworm()` branches in `cUnit.cpp`; expose them as parameters read from the brain.

## Dune 2 unit modes

*Originally [#185](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/185) (2020).*

Dune 2 has unit modes: Guard, Area Guard, Ambush, Hunt, Harvest, Sabotage. D2TM has Guard (units attack enemies nearby without chasing them, [#278](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/278), `canGuard` in the unit info). The other modes don't exist; player orders are move, attack, repair, capture and unload (`eUnitActionIntent`). Modes could also give the AI and scenario files a way to place units in ambush or hunting mode, as Dune 2 scenarios do.

Related open ticket: [#197](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/197) improve unit AI under threat.

## Dune 2 quirk: split attack for two-shot units

*Originally [#217](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/217) (2020), from a list of Dune 2 behaviours.*

In Dune 2, a unit that fires 2 projectiles per attack can split them over 2 targets: when the first projectile destroys its target, or when the unit gets a new order before the second projectile is fired, the second one goes to the new target.

D2TM has two-shot units too (`fireTwice` in the unit info, e.g. Quad, Launcher, Siege Tank, Devastator; the second shot only happens above a health threshold, see `cUnit.cpp` near `canFireTwice`). Whether the second shot should follow a new target is a choice for a possible "Dune 2 mode" (see [Game modes](Ideas-Game-modes)).

## Dune 2 quirk: destroyed units reveal the area around them

*Originally [#218](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/218) (2020), from a list of Dune 2 behaviours.*

In Dune 2, when a player-controlled ground unit is destroyed, its reveal range jumps to the maximum and the unrevealed territory around it gets revealed. A last look around before it goes, so losing a scout still tells you something.

D2TM clears shroud with the unit's `sight` while it moves (`cMap::clearShroud()`); `cUnit::die()` does no extra reveal today. Like the split attack above, this fits a possible "Dune 2 mode".

## Ctrl+click lets harvesters squish infantry

*Originally [#268](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/268) (2021).*

A Ctrl+click (force attack) on an infantry unit with harvesters selected could make them drive over it, as a cheap way to defend against infantry. Today the selected-units mouse state does not let harvesters attack at all (`cMouseUnitsSelectedState.cpp:297`, "don't try to attack with harvesters"), while the AI already moves squishing units onto infantry it wants to attack (`cUnit.cpp:949`).

Related open tickets: [#685](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/685) infantry and crushing, [#680](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/680) harvester defence.
