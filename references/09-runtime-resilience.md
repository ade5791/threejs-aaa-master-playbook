# 09 - Runtime resilience: guards for the GPU/driver long tail

Source: static audit of alexngdev99/rork-medieval-3d-chess (MIT, Rork-generated medieval 3D
chess, three.js 0.185, 87 files / ~17.5k lines, HEAD 3d59bce). An INDEPENDENT production
codebase whose commit history shows it converged on these patterns after shipping failures -
including an independent rediscovery of this playbook's light-count recompile law. Evidence
tier: static inspection of source and diffs, not runtime measurement by us.

## The principle

QA gates catch what you tested. Runtime guards catch the GPU/driver combinations you cannot
test: composers that silently output black, effects that throw mid-frame, machines where the
detected quality preset is simply too heavy. A shipped browser game needs BOTH.

## Pattern 1: Spell-light pool (independent confirmation of the light-count law)

The bug (from the queen-freeze fix, commit 3d59bce): each spell effect created its own
THREE.PointLight and removed it when done. A three-bolt volley changed the scene's light count
about eight times in one second - and every change recompiles every lit material in the scene.
The tab hung. This is the same mechanism this playbook measured in the FPS mission
(+33-36 programs, 640-900 ms per light-count change), rediscovered independently by a
different team after shipping the failure.

The productionized fix (theirs is better than a raw "keep intensity at 0" rule):

- A fixed pool of PointLights added to the scene ONCE at engine init.
- Pool size tied to the quality preset: `settings.postFx ? 3 : 0` - low presets run all
  effects unlit.
- Effects call `acquire(color, range)` and `release()`; the light never leaves the scene,
  only its intensity and position change.
- Overflow demand runs UNLIT rather than growing the set - a hard cap, not a soft budget.
- Slots are prioritized by gameplay salience: the killing bolt gets a light; the escort
  motes flying alongside it do not. Comment from their source: "Anything beyond that goes
  unlit rather than growing the set."

## Pattern 2: Black-frame watchdog

Some GPU/driver combinations silently produce an empty frame through the EffectComposer while
every API call reports success. Their guard:

- At ~1.2 s and ~2.6 s after boot, read an 8x8 pixel block from the canvas centre with
  `gl.readPixels`.
- If BOTH samples are black (all channels <= 10), call `postfx.forceDirect(reason)` -
  permanently fall back to plain forward rendering for the session.
- Only two checks, only during boot: readPixels is a pipeline stall, so it must never run
  per-frame.

This is the runtime sibling of the mission's photometric capture gate: the same "verify an
actual frame, not a status code" doctrine, applied on the player's machine.

## Pattern 3: Frame-error containment and auto step-down

- The RAF loop wraps the frame body in try/catch. After 3 repeated frame errors it calls
  `postfx.forceDirect("repeated frame errors")` and keeps running: "A misbehaving effect must
  never take the whole hall down with it."
- FPS is sampled continuously (rolling 120-sample window, reported once per second), and the
  engine allows ONE automatic quality-preset step-down if the detected preset is clearly too
  heavy. One, not a spiral - repeated automatic downgrades oscillate.

## Determinism scope note (calibration for Law S2)

This codebase ships acceptably with 99 Math.random call sites and a delta-capped
performance.now() RAF loop - because chess is turn-based. There is no continuous simulation to
drift, so determinism buys only reproducible capture and pixel-diff gating.

Calibrated rule: seeded RNG + fixed-step simulation is MANDATORY for continuous-simulation
games (shooters, action, physics). For turn-based or cinematic games it is a deliberate
trade-off - decide explicitly what you are giving up (the capture harness), never skip it by
default.

## What we did NOT adopt from this codebase

- The 107 KB sceneEngine.ts monolith (2,800+ lines, single class owning camera, pieces,
  spells, promotion UI, FPS sampling): confirms the contract-first law by counterexample.
- vitest + Playwright present but near-empty (two placeholder tests for 17.5k lines): test
  INFRASTRUCTURE is not test COVERAGE - a gate must exist to be green.
