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

Related open tickets: [#1219](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1219) starports as transport lanes, [vehicle crews and transports](#vehicle-crews-and-transports) below, [#584](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/584) carry-all logic refactor.

## Saboteur attracts sandworms

*Originally [#153](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/153) (2020), a suggestion from Twitter to make the Saboteur more interesting.*

A Saboteur that attracts sandworms: risky to send over open sand, so getting it to its target (to infiltrate and detonate a structure) becomes a real decision. Today the sandworm brain (`cPlayerBrainSandworm`) just moves worms to random cells; an attraction would need a target preference there.

## Sandworm variants

*Originally [#342](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/342) (idea from Discord).*

Let sandworms differ per worm: length (a different way of spawning the trail), aggressiveness (not hardcoded) and appetite.

Today all worms are identical: `cPlayerBrainSandworm::think()` applies the same logic to every worm, and `D2TM_PARTICLE_WORMTRAIL` is spawned unconditionally on every move (`cUnit.cpp:1013`). No per-worm trait exists in `cUnit` or the unit info. Treat the traits as independent pieces:

- Appetite: nearly free on top of [#343](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/343) (prefer spicy locations) and [blooms and worms](Ideas-Spice#spice-bloom-settings-and-worms) ([#704](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/704)).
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

Related: [Infantry strike back when crushed](#infantry-strike-back-when-crushed). Open ticket: [#680](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/680) harvester defence.

## Fair unit cap, and water as a unit cap

*Originally [#651](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/651) (2025).*

**Fair cap.** Every player should be able to build the same maximum number of units. Today there is no per-player cap: all players share one pool of 300 unit slots (`cUnits::MAX_UNITS_CAPACITY`, `cUnits.h:70`), and `cUnits::isUnitLimitReached()` only says whether any slot is free. The player who builds fastest fills the pool, and everyone else is blocked. A fair cap would be a per-player count, checked where the global one is checked now (`cItemBuilder.cpp:203`, `cBuildingListDrawer.cpp:204`, `cPlayer.cpp:1402`). Unit caps could also be set per skirmish game, in the skirmish setup screen or as a recommended limit in the map file.

**Water as food (optional, behind a feature flag).** Water becomes a resource that limits how many units a player can support. Off by default, switchable in `settings.ini` and on the command line. Ways to get water from windtraps:
- A new power building (for example solar panels), so windtraps only collect water. Needs new building art, so less practical.
- A mode toggle on a windtrap: select it and press a key. Power mode (default) gives power, water mode gives water (a higher unit cap) and no power. Water mode is something you switch on once your base is done and you want a bigger army.
- An upgrade per windtrap that adds water on top of power. There is no system for upgrading single buildings yet.

## Vehicle crews and transports

*Originally [#671](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/671) (2025).*

Vehicles need a crew, built together with the vehicle, so the player does not have to manage it. The mentat screen could show how many crew a unit needs.
- **Crew losses:** when a vehicle takes damage there is a small chance a crew member is hurt or killed. That lowers the vehicle's efficiency: slower processing for a harvester, slower firing or turret turning for a combat unit.
- **Survivors:** crew can survive the destruction of their vehicle and appear as infantry on a nearby cell. In Dune 2 a vehicle sometimes showed as a wreck for a few frames before exploding, and sometimes left an infantry unit behind.
- **Abandon and capture:** crew can be ordered to abandon a badly damaged vehicle. Infantry can board an abandoned vehicle as its new crew, which brings it over to their side at its current health (so it needs a repair).
- **Minimum and maximum crew:** a vehicle has a minimum crew and room for more. For example a Combat Tank needs 2 and holds 3, so it can carry one soldier or a spare crew member; a Harvester needs 4 and holds 8, so it can carry a small squad.

Related: [Transport lanes](#transport-lanes) above, [#1219](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1219) starports as transport lanes.

## Infantry strike back when crushed

*Originally [#685](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/685).*

Infantry are weak in most situations. Give them a bomb to defend against vehicles that crush them: on a crush there is a 50% chance the infantry uses it. Without a bomb, the infantry is crushed and the vehicle takes no damage. With a bomb, the vehicle takes damage based on the infantry type:

| Infantry squad | Damage to the vehicle |
|---|---|
| Light Infantry | 10% |
| Troopers | 20% |
| Fremen, Sardaukar | 30% |
| Saboteur | 100% |

Single soldiers get no bomb, or half the damage of their squad. The goal: players use infantry more, and think twice before crushing it with expensive units.

Implementation notes: a crush ends in `cUnit::die()` with `bSquish` set, where the crushing unit is known through `originId`. Chance and damage could be keys per unit type in `units.ini`, defaulting to 0. Dune 2 has no such mechanic, so it should be possible to turn it off.

## Neutral units in rainbow colours

*Originally [#710](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/710).*

If units without a faction ever appear on the map, show them with armour that cycles through the colours of the rainbow.

This needs a neutral owner first: every unit belongs to a player today. Unit sprites are recoloured per house, so cycling colours means a few precomputed variants or recolouring while the game runs.
