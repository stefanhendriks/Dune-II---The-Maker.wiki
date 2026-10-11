Back to [Ideas](Ideas)

## Multiplayer

*Originally [#179](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/179) (2021).*

Play against each other. No approach chosen yet. Inspiration: [javidx9 on networking](https://www.youtube.com/watch?v=2hNdkYInj4g).

Things that would need to be true first:
- A deterministic simulation (same input, same result), so peers can exchange commands instead of full state (lockstep).
- A single random generator with a shared seed (already mostly in place, see [Save and load game](Design-Save-and-load-game)).
- Player commands separated from input handling, so they can be sent over the network.

## Alliances and teams

*Originally [#140](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/140) (2021).*

E.g. a 4-player skirmish as 2 vs 2.

- [x] Set teams in the skirmish setup (done in #338)
- [ ] Form or change teams while in-game?
- [ ] Win/lose conditions use teams (see [Win conditions](Ideas-Win-conditions))

Related open ticket: [#566](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/566) share vision with allies.
