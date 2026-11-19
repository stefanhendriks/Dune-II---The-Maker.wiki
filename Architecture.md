Technical direction and large tasks (epics) that need analysis before they are split into small tickets.

How this section works:
- The page holds the analysis and plan. The original epic tickets are closed and linked from the page (their comments still contain the full analysis); the actual work happens in small follow-up tickets and PRs.
- Decisions and coding rules live in the repo, not here: [`.claude/rules/architecture-direction.md`](https://github.com/stefanhendriks/Dune-II---The-Maker/blob/master/.claude/rules/architecture-direction.md) and [`docs/adr/`](https://github.com/stefanhendriks/Dune-II---The-Maker/tree/master/docs/adr). Pages here link to them instead of copying them.

| Page | Tickets |
|---|---|
| [Overview](Architecture-Overview): the main building blocks and how they fit; start here | [#1627](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1627) |
| [Removing cGameInterface](Architecture-Removing-cGameInterface) | [#1476](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1476) (closed epic), [#1547](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1547), [#1548](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1548), [#1549](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1549) |
| [Game state transitions](Architecture-Game-state-transitions) | [#1571](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1571), [#1383](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1383) |
| [Technical debt](Architecture-Technical-debt) | [#1475](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1475) |
| [Audio](Architecture-Audio): design for one audio abstraction (request queue, cooldowns, music director) | [#945](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/945), [#1449](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1449), [#1447](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1447), [#1446](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1446) |
| [Console](Architecture-Console): Quake style command language (registry, `.cfg` with alias/bind/exec, cheat commands, targeting) | [#734](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/734), [#1632](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1632), [#673](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/673) |
| [Particles](Architecture-Particles): data driven fade in / animate / fade out | [#328](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/328) |
| [Graphics ids](Architecture-Graphics-ids): typed `SurfaceID` / `TextureID` instead of `int` indices (done) | [#1771](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1771) |
