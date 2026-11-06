Back to [Design](Design)

# Carry-all pickup

*Origin: [#319](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/issues/319) (closed, analysis in its comments). Status: **draft**.*

Goal: a carry-all that picks up a unit cleanly: it arrives exactly over the unit, faces the same way, comes to a stop and hovers, then lifts.

## Checklist and current state

Based on the pickup branch of `cUnit::thinkFast_move_airUnit()` (`cUnit.cpp`, around line 1313 on master eec47952).

| Wish | State today |
|---|---|
| Get close and over the unit properly | Pickup triggers when `position.iCell` equals the unit's cell and the unit is not moving between cells. That is a cell check, not a sub-cell alignment check, so the carry-all can look slightly off. |
| Face the same way as the unit | Not implemented. Nothing copies the unit's facing onto the carry-all; it keeps its flight-path facing. |
| Stop and only hover when very close | Partly: a distance based slowdown (`movedelayTimer`) exists for aircraft with a goal, but there is no explicit stop-and-hold state before pickup. |
| Fix the shadows | The shadow sheet (50x56 per cell) does not match the stride `cUnitDrawer::draw()` assumes (48x48). Same bug as [#247](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/issues/247). |

## Plan

1. Shadow fix first, on its own, as part of [#247](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/issues/247).
2. Pickup approach sequence as one small change: approach, align within the cell, stop (hover state), turn to the cargo facing, then pick up.
3. Natural moment to also do [#584](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/issues/584) (bringing a new unit and transferring an existing unit become the same flow), since both rewrite this branch.

Related: [Transport lanes](Ideas-Units#transport-lanes), [Walled-in refinery or repair facility calls a carry-all](Ideas-Structures).
