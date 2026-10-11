Back to [Design](Design)

Ticket: [#672 Build queues](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/672). Status: **draft**.

## Problem

Shift-click adds four units to the queue, and that can be repeated (e.g. 16 units). When the situation on the battlefield changes, there is no quick way to cancel: units have to be removed one at a time.

## Proposed controls

| Input | Effect |
|---|---|
| Ctrl + Shift + click | Build this unit forever (repeat) |
| Ctrl + click | Put the unit at the front of the queue (build now) |
| Ctrl + right click | Clear the whole queue for this item |
| Shift + right click | Remove four units from the queue |

## Open points

- Ctrl is also attack mode and Shift is add-to-selection; check that these don't interfere while the mouse is over the sidebar ([#1056](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1056)).
- Should these be key bindings (configurable in `settings.ini`)? Mouse actions are not bindable yet ([#1301](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1301)).
- Keyboard equivalents fit the sidebar keyboard work in [#1521](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1521).

Related: [#1106](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1106) continued construction of buildings for build queues, [#1211](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1211) building infantry and troopers at the same time.
