Back to [Ideas](Ideas)

Alternative win conditions for skirmish games, next to "destroy everything".

| Win condition | Origin |
|---|---|
| Capture the flag | [#107](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/107) |
| Find the Water of Life (capture it, bring it back?) | [#107](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/107), [#228](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/228) |
| Destroy the worm | [#107](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/107) |
| Destroy all structures (units not required) | [#107](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/107) |
| Destroy the enemy Construction Yard | [#107](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/107) (comment) |
| Mine X amount of spice | [#229](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/229) |

Notes:
- With teams (see [Multiplayer and alliances](Ideas-Multiplayer)) win/lose conditions should be evaluated per team, not per player.
- The win/lose logic is being moved into `cGamePlaying` ([#930](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/930)); new conditions should build on that.
- Mission stats already tracked for scoring ([#1473](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1473)) could feed "mine X spice" style conditions.

## Configurable win and loss conditions

*Originally [#750](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/750).*

Let a map maker pick the conditions of a map. Several of these mirror each other: what one side needs to win is what makes the other side lose.

Standard victory modes:
- **Annihilation:** destroy all enemy ground units, air units and structures.
- **Supremacy:** destroy all enemy structures.
- **Economic:** be the first to collect X credits.

Conditional win settings:
- capture or destroy a specified unit;
- destroy X units (of a specified type, or of any type);
- destroy any building of a specified type, one particular building chosen by the map creator, or X buildings of a type;
- build X units (of a specified type, or of any type);
- build a specified building type, or X of it;
- survive for a set time (MM:SS);
- protect an allied unit for a set time, or until it reaches target coordinates.

Conditional loss settings:
- the enemy does any of the destroy, build or survive conditions above first;
- you fail to destroy an enemy unit before the time runs out, or before it reaches target coordinates.
