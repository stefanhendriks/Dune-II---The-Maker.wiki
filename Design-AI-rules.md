Back to [Design](Design)

Status: **draft, work in progress**. This describes [PR #1936](https://github.com/stefanhendriks/Dune-II---The-Maker/pull/1936), which is **not merged**: anything here can still change.

Writing your own rules? See [AI rules for modders](Design-AI-rules-for-modders).

## Idea and goal

AI behaviour moves out of the hard-coded `cPlayerBrain` classes into rule files (`.brn`): "when these conditions hold, do this action" (ECA style). Rules are checked on a timer, they do not react to events.

First step: reproduce today's behaviour, starting with the sandworm. The skirmish and campaign AI are still C++.

## How a rule file ties in

| Player | Brain | Rule file |
|---|---|---|
| Sandworm | `cPlayerBrainSandworm` | `SandwormRules.brn` |
| No player yet | `cPlayerBrainRules` | `EmptyRules.brn` (no rules) |
| Skirmish and campaign computer players | `cPlayerBrainSkirmish`, `cPlayerBrainCampaign` | none |

The files are read once at startup. A mistake in a file stops the game with an error.

Words are bound to C++ in three steps. There is no scripting engine and a file cannot define new words.

1. `AIRulesLoader` turns each word into an enum value (condition, sensor or action).
2. `AIRuleRunner` runs the rules and maps each enum value to a call.
3. Reads go to an `AIBlackboard` (read-only game state), actions go to an `AICommander`. Each brain supplies its own pair. Variables live in `ScriptMemory`.

So a new word means: parser, runner, blackboard or commander, and [docs/ai-rules.md](https://github.com/stefanhendriks/Dune-II---The-Maker/blob/improv/sandworm-ai-blackboard/docs/ai-rules.md).

## One example

```
[Rule: Hunt]
WHEN ready_to_hunt() AND unit_within(16)
DO attack_unit()
PRIORITY 3
COOLDOWN 0
```

A worm that is due to look for food, with something edible within 16 cells, attacks the nearest one.

## Timing

- **Brain tick:** a brain thinks about every 100 ms.
- **COOLDOWN, rules about a worm:** the rule is checked once every N ticks, for all worms at once. 0 and 1 mean every tick.
- **COOLDOWN, other rules** (`create_worm()`, or `SET` without a worm function): counts down only while the conditions hold, and starts over when they stop holding. It may be a random range (`600 TO 2399`).
- **PRIORITY:** higher goes first, equal numbers go in file order. It only orders the rules that are checked in the same tick: a low rule can act while a higher one is still waiting for its cooldown. Rules not about a worm run before the worm rules.
- **Action channels:** each action has a channel, set in C++, never in the file. Rules on different channels do not block each other.

| Channel | Limit | Actions today |
|---|---|---|
| tactical | one order per worm (later: squad) per tick | `move_to_random_sandworm_cell()`, `die()`, `attack_unit()` |
| blackboard | none | `SET` |
| construction | the building queue | none yet |
| production | the factories | none yet |

## Exists and planned

In the PR (so not in the game yet):
- Sandworms wander, hunt, vanish and respawn from `SandwormRules.brn`.
- Player sensors (money, power, spice, buildings, units, queues), tested with fakes only, as no player uses the rules brain.

Planned:
- Actions `build_structure()`, `train_unit()`, `order_squad()`.
- `reserved_money()`: budget already claimed by a higher priority rule in the same tick. It comes with the first action that spends money.
- Later: skirmish and campaign behaviour as rules.

## Open points

- Should one `DO` allow several actions? Today it is exactly one.
- `create_worm()` has no channel.
- High Tech and Starport are not yet production lines: `factory_idle()` knows Barracks, WOR, Light and Heavy Factory only, and `is_training_unit()` ignores starport orders.

See also [AI](Design-AI) for the wider AI design questions.

## Further reading

- [Event condition action](https://en.wikipedia.org/wiki/Event_condition_action): the "ECA" rule form (our rules have no event part yet).
- [AI scripting reference for Age of Empires II](https://airef.github.io/): the closest example from a game.
- [Production system](https://en.wikipedia.org/wiki/Production_system_(computer_science)): the general theory of condition and action rules.
- [Blackboard pattern](https://en.wikipedia.org/wiki/Blackboard_(design_pattern)): where the name `AIBlackboard` comes from.
