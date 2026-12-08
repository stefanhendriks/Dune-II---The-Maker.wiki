Back to [Design](Design)

Status: **open question**. Collects the AI design questions from the (now closed) tickets below.

Work in progress: [AI rules](Design-AI-rules), AI behaviour in rule files instead of C++.

## Scriptable campaign AI ([#199](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/199))

The campaign AI per mission is hard-coded in `cPlayerBrainCampaign`. Better: let a section in the scenario INI influence it. That may break compatibility with the original Dune 2 scenario files, which is acceptable since D2TM is not a 1:1 clone. Even better: let the AI create its own missions (reuse logic from the skirmish AI) instead of scripting them.

Note: the technical debt analysis ([#1475](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1475), see [Technical debt](Architecture-Technical-debt)) proposes a per-level data table for the campaign brain, which is a natural first step.

## Smarter target selection ([#203](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/203))

Picking a random structure to attack is fine, but mix in simple reasoning: many enemy units → attack the war factory; many harvesters → attack the refinery; lots of infantry → barracks. Suggested mix: ~70% "logical" choice, ~30% random, to feel like a real player.

## Skill levels for skirmish AI ([#205](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/205))

Different difficulty levels for the skirmish AI. Same request as [#540](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/540). Related: [#1422](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1422) bot behaviour presets, [#541](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/541) AI profiles, [#1430](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1430) more variety in base-building styles, [#1431](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1431) 1 to 3 bases per AI.

## AI and fog of war ([#1465](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1465))

Today the AI has perfect knowledge; fog of war is only rendered for the human (`cMap::isHiddenByFogOfWar` hard-codes the human as observer).

1. **Technical:** make the visibility check take a player id; per-player visibility already exists on `cCell`.
2. **Design:** decide per AI action whether it may act on units it hasn't seen. Original Dune 2's AI plays with perfect information, and the current AI was never tuned for blindness, so this changes difficulty. Could become one of the skill-level knobs above.
