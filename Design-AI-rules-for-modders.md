Back to [AI rules](Design-AI-rules)

**Work in progress.** These rule files come with [PR #1936](https://github.com/stefanhendriks/Dune-II---The-Maker/pull/1936), which is not merged yet, so they are not in a release. If this page and [docs/ai-rules.md](https://github.com/stefanhendriks/Dune-II---The-Maker/blob/improv/sandworm-ai-blackboard/docs/ai-rules.md) differ, **docs/ai-rules.md is right**.

## What you can change today

- **`SandwormRules.brn`**: how sandworms behave. This one works.
- **`EmptyRules.brn`**: the rules brain for players. No player uses it yet, so editing it has no effect in a game.

The files sit in the game folder, next to `AI.ini`. Restart the game after a change. An unknown word or broken line stops the game and names the rule or section.

## File layout

```
; a comment, on its own line (# works too)
[Meta]
name = "My sandworms"

[StateVariables]
panic_mode = FALSE

[Rule: Panic]
WHEN worm_count() < 2
DO SET panic_mode TO TRUE
PRIORITY 1
COOLDOWN 0
```

- `[Meta]` is required. `[StateVariables]` lists every variable with its start value. Then one `[Rule: <unique name>]` per rule.
- Rule lines are `KEY value`, **without** `=`. All four keys are required: `WHEN`, `DO`, `PRIORITY`, `COOLDOWN`.
- Words are case sensitive. Functions have `()` directly after the name. Lower case without `()` is a variable.
- A variable name starts with a lower case letter, then lower case letters, digits or `_`. Variables are shared by all worms.
- A start value is a number, `TRUE`, `FALSE` or a function that is not about a worm.

What `PRIORITY` and `COOLDOWN` do: see [Timing](Design-AI-rules#timing).

## Combining conditions

| Word | Meaning |
|---|---|
| `AND` | All conditions must hold. There is no `OR`. |
| `NOT` | Turns around the one condition or group after it. `NOT NOT` is not allowed. |
| `( ... )` | A group, may be nested. |
| `<` | Left is smaller than right (spaces around it). |
| `IS` | Left and right are equal (spaces around it). |

## Values

| Value | Meaning | Brain |
|---|---|---|
| a whole number, `TRUE`, `FALSE` | Itself (`TRUE` is 1, `FALSE` is 0). | both |
| a variable | What it was last set to. | both |
| `worm_count()` | Sandworms alive. | worm |
| `desired_worms()` | Amount of worms of the scenario or skirmish setup (read only). | worm |

## Conditions about a worm (worm brain only)

| Condition | Meaning |
|---|---|
| `idle()` | The worm has nothing to do. |
| `waiting()` | The worm is pausing. |
| `no_free_cell()` | No cell to move to was found. |
| `ready_to_hunt()` | The worm is idle and due to look for food (not for a while after eating). |
| `unit_within(<cells>)` | An edible unit (ground unit of another team, not a worm, on sand) is this close. Once per rule. |

## Sensors about a player (player brain only)

In the sandworm rules these are all 0. The yes/no ones can be used as a condition on their own, the others in a comparison or after `SET <variable> TO`.

| Sensor | Meaning |
|---|---|
| `money()` | Credits the player can spend. |
| `spice_capacity_ratio()` | How full the spice storage is, 0 to 100. |
| `power_balance()` | Power produced minus power used. |
| `spice_within_radius(<cells>)` | Spice cells this close to a refinery (distance only, unexplored spice counts too). |
| `idle_harvester_count()` | Harvesters not driving, not attacking and not standing on spice. |
| `count_building(<structure>)` | Own structures of this type. |
| `count_unit(<unit>)` | Own living units of this type. |
| `construction_yard_idle()` | Yes/no: there is a construction yard and its queue is empty. |
| `is_building_structure(<structure>)` | Yes/no: it is being built or waits to be placed. |
| `factory_idle(<factory>)` | Yes/no: you own it and it is not producing or upgrading. `BARRACKS`, `WOR`, `LIGHTFACTORY` or `HEAVYFACTORY`. |
| `is_training_unit(<unit>)` | Yes/no: a factory is producing or queuing it (starport orders do not count). |
| `can_afford_entity(<structure or unit>)` | Yes/no: enough credits and the tech tree offers it now. |

Structure names: `CONSTYARD`, `WINDTRAP`, `REFINERY`, `SILO`, `BARRACKS`, `WOR`, `LIGHTFACTORY`, `HEAVYFACTORY`, `HIGHTECH`, `STARPORT`, `RADAR`, `REPAIR`, `IX`, `PALACE`, `TURRET`, `ROCKETTURRET`, `SLAB`, `4SLAB`, `WALL`.

Unit names (one word, no spaces): `Harvester`, `Carryall`, `Ornithopter`, `Frigate`, `MCV`, `Trike`, `Raider`, `Quad`, `Tank`, `SiegeTank`, `Launcher`, `Deviator`, `SonicTank`, `Devastator`, `Soldier`, `Infantry`, `Trooper`, `Troopers`, `Saboteur`, `Sardaukar`, `Sardaukars`, `FremenTrooper`, `FremenTroopers`, `Sandworm`.

## Actions

| Action | Meaning | Brain |
|---|---|---|
| `move_to_random_sandworm_cell()` | The worm moves to a random sand spot. | worm |
| `attack_unit()` | The worm attacks the nearest unit of `unit_within()`, which `WHEN` must demand (not inside a `NOT`). | worm |
| `die()` | The worm disappears. | worm |
| `create_worm()` | A new worm appears, up to two per wait. `WHEN` may only hold comparisons without worm functions. | worm |
| `SET <variable> TO <value>` | Sets a variable to a number, `TRUE`, `FALSE` or a function (not another variable). | both |

A player brain has no other actions yet: it can watch and remember, not build, train or attack.
