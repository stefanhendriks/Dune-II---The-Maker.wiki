Back to [Ideas](Ideas)

## Damaged Outpost makes the minimap less reliable

*Originally [#154](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/154) (2020), an experiment.*

When the Outpost (radar) is damaged, the minimap could update less often, or even show static. Today the minimap is simply on or off: on with at least one Outpost and enough power (`cMiniMapDrawer.cpp`, around line 183). The Outpost's health is not taken into account.
