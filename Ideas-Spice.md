Back to [Ideas](Ideas)

## Spice bloom settings and worms

*Originally [#704](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/704).*

Make spice blooms configurable (size of the spice field, its value), and give a large bloom a chance to spawn a sandworm when it explodes.

Today the field size is hardcoded in `cMap::detonateSpiceBloom()` (75 to 174 cells), and there is no link between blooms and worms. `terrain.ini` already holds the spice amount per cell and `BloomTimerDuration` (how often the game checks whether to add a bloom), so new keys for size and worm chance fit there. A worm spawn should respect the maximum number of worms.

Related open tickets: [#707](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/707) automatic bloom detonation, [#586](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/586) dynamic spice hotspots, [#657](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/657) number of blooms and worms by map size.
