Back to [Architecture](Architecture)

Tickets: [#1449](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1449) design discussion: dedicated audio manager thread, [#1447](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1447) proper sound manager and automated audio-asset validation (v0.9.0), [#1446](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1446) dedicated mixer track for voice dialogue, [#1385](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1385) pre-render MIDI music in a background thread.

## Proposal (#1449, not a committed spec)

Decouple sound requests from playing them:
- Gameplay code pushes a request onto a queue instead of playing a sound directly.
- A dedicated audio thread drains the queue once per frame and decides per effect: how many requests came in, the resulting volume (boosted when sources overlap), and panning based on position relative to the viewport.
- Each sound carries parameters: category (UI, voice, ambient, ...), music or not, whether multiple instances may play at once, whether volume accumulates when repeated.

This is a well-known pattern in game audio engines; the ticket lists references and open questions.

## Related

- `AudioContext` is deliberately narrow (no game-world types); world position and volume math stay with the caller. See [`architecture-direction.md`](https://github.com/stefanhendriks/Dune-II---The-Maker/blob/master/.claude/rules/architecture-direction.md).
