Back to [Ideas](Ideas)

## Damaged Outpost makes the minimap less reliable

*Originally [#154](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/154) (2020), an experiment.*

When the Outpost (radar) is damaged, the minimap could update less often, or even show static. Today the minimap is simply on or off: on with at least one Outpost and enough power (`cMiniMapDrawer.cpp`, around line 183). The Outpost's health is not taken into account.

## Walled-in refinery or repair facility calls a carry-all

*Originally [#250](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/250) (2021).*

In Dune 2 you could wall in a Repair Facility, so a repaired unit was flown back to the battlefield by a carry-all instead of being dropped next to the facility. In D2TM a fully enclosed structure has no free cell for the unit to leave on.

What it could look like:
- A structure that cannot release its unit (Refinery, Repair Facility) keeps the unit inside, still drawn as inside, and calls a free carry-all to pick it up from the structure itself.
- Without a carry-all, the structure retries until a cell next to it becomes free (a wall destroyed, etc.).
- The carry-all brings the unit back to where it came from (the harvester's spice field, the place the unit was picked up for repair), unless a rally point is set.

Today: `cAbstractStructure::unitLeavesStructure()` (`cAbstractStructure.cpp:810`) only logs "Could not find space for this unit" when `getNonOccupiedCellAroundStructure()` finds no free cell, with a `// TODO: Pick up by carry-all!?` at line 820. There is no field yet that remembers where a unit was before it entered a structure. The ticket has a detailed implementation plan in its comments.

## Gun turrets: line of sight, fire rate and repair speed

*Originally [#295](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/295) (2021), from the 0.6 feedback ([#287](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/287)).*

Feedback: turrets track and fire too fast, repair too quickly and shoot through buildings, so a line of five turrets is very hard to take down.

Open questions:
- Should buildings block a turret's line of fire, as some remember from Dune 2 (not confirmed)? And may turrets fire over their own structures?
- Lower fire rate and slower repair.

Today: `cGunTurret::think_guard()` (`cGunTurret.cpp:222`) only checks the range and fog of war (`isVisible`), there is no line-of-sight check anywhere. Repair speed was already reduced in [#86](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/86). Note that the structure keys `FireRate`, `Range` and `Sight` in `game.ini` are currently not applied (see [#1387](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1387)), so tuning turrets through `game.ini` needs that fixed first. Balance in general: [Balancing](Design-Balancing).

## Supplies between primary and secondary factories

*Originally [#706](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/706).*

- Every factory produces supply boxes that are shipped to the primary factory of the same type, by Carry-all or Frigate, automatically.
- Each delivered shipment lowers the cost and/or build time of units.
- The shipments can be shot down by Troopers and Ornithopters.
- Either player can salvage the dropped supplies for a small credit bonus.

Today a primary factory per structure type already exists (key `P`, `cPlayer::getPrimaryStructureForStructureType()`), and units are deployed there. Shipments, discounts and salvage don't exist. Carry-all logic: see [#584](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/584).
