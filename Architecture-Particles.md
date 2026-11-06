Back to [Architecture](Architecture)

# Particles

*Origin: [#328](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/issues/328) (closed, analysis in its comments). Related: [#264](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/issues/264), [#1007](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/issues/1007), [#1361](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/issues/1361), [#1265](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/issues/1265).*

Goal: configure particle effects (fade in, animate, fade out) from data instead of hardcoded `if` blocks per particle type.

## State on master (eec47952)

- Done: a `particleInfo` table, a `bmp` property decoupled from the particle type, one ID per particle type.
- Not started: the three generic states `fadeIn`, `animating`, `fadeOut`. `cParticle::think_new()` is an empty stub (`cParticle.cpp:789`), and `oldParticle` is `true` for every type (`cInfoContextCreator.cpp:670`), so every particle still runs the legacy chain of per-type blocks in `cParticle::thinkFast()`.
- Example of the pain: `D2TM_PARTICLE_BULLET_PUF` only cycles 8 frames on a fixed timer and dies, with no alpha fade and nothing to configure.

## The three behaviours

1. Fade in: optional, starts at an alpha, changes by a step every time limit until a limit (default 255).
2. Animate: frames of a horizontal bitmap strip, a time per frame, loop or stop at the last frame.
3. Fade out: keeps animating (sometimes) while alpha drops until the particle dies.

Some effects spawn two particles together (smoke and smoke shadow, explosion and bloom); the info table should be able to describe that pairing too.

## Plan

Migrate one particle type at a time: add the per-state fields to `particleInfo`, implement `think_new()`, flip `oldParticle` to `false` for that type, remove its legacy block. Start with a simple one (`BULLET_PUF`) as the proof. Each type is a small PR; despawn time configuration ([#1007](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/issues/1007), [#1361](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/issues/1361)) falls out of the same fields.
