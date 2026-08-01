# Animation Layering and the Rig Harness

## The layering law (Law 3) - implementation

```js
// Base locomotion: FULL weight, always.
const base = mixer.clipAction(clips.run);
base.setEffectiveWeight(1.0).play();

// Upper-body action: masked to upper-body tracks, dominant by weight.
const ACTION_DOMINANCE = 4; // action gets 4/(4+1) = 80% on SHARED bones
const fire = mixer.clipAction(maskUpperBody(clips.fire));
fire.setEffectiveWeight(ACTION_DOMINANCE).play();
// Legs: bound only by base -> stay 100% locomotion. Never duck base weight.
```

Why: PropertyMixer normalizes per-bone by the cumulative weight of actions BINDING that bone.
Ducking base to 0.45 left legs 55% bind pose (measured 36.47 deg corruption vs the walk's own
40.65 deg swing). With dominance weighting: 0.041 deg (890x reduction, mutation-tested).

Masking: build the upper-body clip by FILTERING TRACKS (spine and up: 13-14 tracks from a
72-track source clip), not by additive blending - Meshy/Mixamo clips are not authored additive.

## Harness truths (each one cost a debugging session)

1. Measure LOCAL joint quaternions, not world position. Hips recoil legitimately translates
   the feet in world space; a world-position assert flags correct animation as corrupt.
2. Pin the base clip phase explicitly when comparing poses. mixer.setTime() rewrites the time
   of EVERY action; comparing two different walk phases produced a bogus 65 deg "corruption"
   that was actually just a different point in the stride.
3. A deviation LARGER than the animation's own range means the HARNESS is wrong, not the rig.
   (Reported 65 deg on a 40 deg-swing walk -> harness bug.)
4. Identical values across supposedly independent assertions are a harness artifact (a cached
   pose or an unticked mixer), not a real measurement.
5. Gate LAYERED playback, not clip existence. A prior run downloaded six action GLBs and wired
   TWO into the clip map - the gate checked file presence and passed. Enemies need
   fire/reload/hit-react present IN THE CLIP MAP and playing THROUGH the layering path.
6. Threshold pose-diff per clip class: locomotion/action > 0.05 world-units of peak bone
   travel; idle/breath > 0.002; bind/T-pose exempt. Sample at 25/50/75% of duration - a clip
   whose midpoint returns to the t=0 pose reads as static from one sample.

## Clip pipeline reminders (full detail in the char3d skill)

- Meshy rigging returns walking/running FREE with every rig - never spend paid animation slots
  on plain locomotion.
- Clips return in REQUEST ORDER; build the logical clip map from that ordering.
- Merge separate clip GLBs onto ONE skeleton by bone name; assert 100% track-target resolution
  BEFORE writing (an unresolved track is a silent no-op clip that presents as "the animation
  does not play").
- Root motion is in armature-local units - multiply by accumulated parent world scale before
  judging (a 0.01-scaled armature makes 0.147 m read as 14.7).
- Meshy-rigged characters face +Z; Three.js forward is -Z. Fix once with a pivot rotation.
- Re-host every returned GLB immediately; Meshy deletes API assets after ~3 days.
