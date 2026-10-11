Back to [Architecture](Architecture)

Epic: [#1475 Evaluate project technical debt](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1475). Full ranking, method and per-class plans: in the ticket.

## Method (short)

Per class (.h + .cpp): lines of code, number of methods, member variables, max nesting depth and longest function, combined into one heuristic score.

## Top 5

| # | Class | Main problem | First step |
|---|---|---|---|
| 1 | `cUnit` | huge class, 400+ line functions | extract explosion effects, then movement into a controller |
| 2 | `cPlayer` | big event handler, placement logic | split `onNotifyGameEvent` per event; move structure placement into a utility |
| 3 | `cMap` | 35 members, mixed concerns | extract fog of war into its own class; move editor-only code to `cMapEditor` |
| 4 | `cGame` | god object | split `setupGame()` into ordered steps; move loose settings to `cGameSettings` |
| 5 | `cPlayerBrainSkirmish` / `cPlayerBrainCampaign` | near-duplicate per-level code | per-level data table, collapse identical levels |

Overlaps with [Removing cGameInterface](Architecture-Removing-cGameInterface) and the AI work in [Design: AI](Design-AI).
