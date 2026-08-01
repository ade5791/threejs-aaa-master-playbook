# The Engine Contract (ARCHITECTURE.md template)

Write this document before any code. On a multi-agent or multi-session build it is the only
coordination mechanism that works.

## 1. Subsystem interface

```js
export class WeaponsSystem {
  static id = 'weapons';
  static deps = ['physics', 'fx', 'audio'];
  init(ctx) {}            // ctx.get('fx') - NEVER import another subsystem
  fixedUpdate(dt) {}      // simulation at fixed Hz, substep-capped
  update(dt, alpha) {}    // per-render-frame, interpolation alpha
  lateUpdate(dt) {}       // camera-dependent work
  dispose() {}            // full teardown; everything created here dies here
}
```

Registration order resolved from deps. One subsystem per directory; the ownership map in this
document is authoritative. Cross-subsystem imports are a build failure, not a style issue.

## 2. Event vocabulary (complete, payload-typed, written BEFORE any emitter)

The shipped FPS used exactly 15 events. Example rows:

| Event | Payload | Emitter | Consumers |
|---|---|---|---|
| weapon:fire | {weaponId, origin:V3, dir:V3, ammo} | weapons | fx, audio, ai |
| damage:applied | {targetId, amount, dir:V3, kind} | combat | fx, ui, ai |
| projectile:explode | {pos:V3, radius, kind} | weapons | fx, audio, physics |
| entity:died | {entityId, killerId, kind} | combat | ai, ui, score |
| wave:cleared | {waveIndex, timeMs} | director | ui, audio, score |

Rules: no event exists until it is in this table; payloads are never extended at a call site;
a consumer that needs a new field updates the table first.

## 3. Shared enums and constants

- Surface types (concrete, metal, dirt, water, ...) - drive decals, footsteps, impact fx from
  ONE enum. 12 shared surface types in the reference build.
- Simulation constants: fixed dt, gravity, player capsule dims, actor heights (this is the
  height passed to the rigging API - rig scale must match simulation constants).
- Quality presets: particle caps, decal caps, shadow map sizes, cascade counts per tier.
  Systems read budgets from the preset; exceeding a budget is a bug.

## 4. Determinism

Seeded xoshiro128** with forkable named streams (rng.fork('fx'), rng.fork('ai')).
Math.random() is banned in gameplay and visuals. Anything animating off performance.now()
instead of the engine clock couples output to boot duration and breaks pixel gates.

## 5. Render architecture

Dual scene for viewmodels: world pass, clearDepth(), view pass. autoClear=false.
Post chain order and ownership documented here (tonemapping + sky + indirect light are ONE
coupled system with one owner - see 07-critique-handling.md).

## 6. Visual bar

State the target explicitly (e.g. "blind A/B against COD frames; the seven photometric
metrics within these ratio bands") so every later critique round has a fixed reference.
