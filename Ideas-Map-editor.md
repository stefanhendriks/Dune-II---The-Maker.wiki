Back to [Ideas](Ideas)

Wishes for the internal map editor. Concrete editor work has its own tickets: brush sizes and shapes [#801](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/801), fill tool [#802](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/802), flip / mirror / rotate a selection [#800](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/800), changing the map size [#782](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/782), shortcuts and scrolling [#1062](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1062) / [#1054](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1054), Dune Legacy maps [#1079](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1079).

## Wishlist

*Originally [#790](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/790).*

| Wish | State (2026-12) |
|---|---|
| Placing a tile adds the required neighbour tiles (e.g. a mountain on sand gets rock around it) | open, related: [#542](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/542) |
| Generate dune or rock patterns from a seed | partly: a new map can be made from a seed or at random; no pattern generation inside an existing map |
| Select, copy, paste | done |
| Mirror the whole map | done (symmetry tools) |
| Mirror a selected area | open, see [#800](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/800) |
| Layers | idea, see below |

## Layers and stacked terrain

*Originally [#790](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/790) and [#792](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/792).*

Put things on top of other things. Example: mountain on top of mountain makes a taller mountain, and the movement penalty stacks: full speed on rock, 50% on a mountain, a further 25% less for each extra mountain level.

This is more than an editor feature: the map stores one terrain type per cell, so it needs a height (or layer) value in the map data, the map file format, movement and drawing.

## Mode highlighting

*Originally [#793](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/793).*

Make clear which mode the editor is in:
- colour the map border per mode, no coloured border in the default mode (e.g. start cells yellow, spice red, rock green; colours not fixed);
- a short text in the top left corner naming the mode (e.g. "Edit Start Cells");
- later an option to hide the text for a cleaner screen, once the colours are familiar.

The original ticket has a mock-up.
