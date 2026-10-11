Back to [Architecture](Architecture)

Epic: [#1476 Get rid of cGameInterface](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1476). Full analysis and plan: in the ticket.

## Summary

`cGameInterface` is a concrete, never-subclassed class that forwards ~35 methods to `cGame`. It adds no polymorphic value, but is used in ~80 files. The direction is to remove it, migrating each dependency onto `sGameServices` or a narrow service (e.g. `AudioContext`, `cEventEmitter`, `cMouse`), one small PR at a time.

## Rules while migrating

See [`architecture-direction.md`](https://github.com/stefanhendriks/Dune-II---The-Maker/blob/master/.claude/rules/architecture-direction.md):
- no new `cGameInterface` dependencies;
- cache narrow services as their own member, no `m_services->x->y()` chains;
- check construction order before caching an `sGameServices` field.

## Progress

Tracked through PRs referencing #1476 (batches of classes per PR).
