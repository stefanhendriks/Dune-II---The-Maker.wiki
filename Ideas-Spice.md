Back to [Ideas](Ideas)

## Spice bloom settings and worms

*Originally [#704](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/704).*

Make spice blooms configurable (size of the spice field, its value), and give a large bloom a chance to spawn a sandworm when it explodes.

Today the field size is hardcoded in `cMap::detonateSpiceBloom()` (75 to 174 cells), and there is no link between blooms and worms. `terrain.ini` already holds the spice amount per cell and `BloomTimerDuration` (how often the game checks whether to add a bloom), so new keys for size and worm chance fit there. A worm spawn should respect the maximum number of worms.

Related open tickets: [#707](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/707) automatic bloom detonation, [#586](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/586) dynamic spice hotspots, [#657](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/657) number of blooms and worms by map size.

## Credits above storage capacity decay instead of being lost

*Originally [#714](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/714).*

When storage is full, harvested spice is still added to the credits, but the part above the storage capacity decays: every few seconds some of the overflow is lost until the credits are back at capacity. This gives the player some grace when storage runs full. To avoid abuse, the decay grows with the overflow: a little over capacity decays slowly, far over capacity decays fast.

Today `cPlayer::dumpCredits()` (`cPlayer.cpp:938`) only adds harvested spice up to the free storage; the rest is lost. Credits that are already above capacity (such as starting credits) are kept.

What it could look like:
- `dumpCredits()` adds the full amount.
- In the slow think (every second), when credits are above capacity, subtract a percentage of the overflow (e.g. 5%, at least 1). A percentage gives the "more overflow, faster decay" behaviour by itself.
- The sidebar shows overflow credits in another colour, so the player sees they are decaying.
- A `game.ini` switch keeps the classic behaviour. Starting credits above capacity need a decision: exempt them, or let them decay too.

## Spice that turns into dunes when harvested

*Originally [#728](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/728).*

A third spice type, a mix of spice and sand dunes: when harvested empty it becomes a dune cell instead of sand.

Today there are two types: `TERRAIN_SPICE` (becomes sand when empty) and `TERRAIN_SPICEHILL` (becomes spice when empty), see the harvesting code in `cUnit.cpp`.

A new type touches:
- a new terrain value and its tile graphics (Data repo);
- tile smoothing in the map editor, the minimap colour, the editor palette and the map file format;
- every check for the two spice types (about 35 uses of `TERRAIN_SPICEHILL` in `src/`). A helper such as `isSpiceCell()` first would make the change safer.

Alternative without a new type: a sand cell remembers that it was a dune before it got spice, and turns back into a dune. That changes the map format too.
