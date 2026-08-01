# The Five Laws (with the measurements behind them)

## Law 1: Contract before code

For anything with more than two subsystems, ARCHITECTURE.md comes first and contains:

- Subsystem interface: every subsystem exports a class with `static id`, `static deps`, and
  `init(ctx)` / `fixedUpdate(dt)` / `update(dt, alpha)` / `lateUpdate(dt)` / `dispose()`.
  Registration order is resolved from deps.
- Directory ownership map: one subsystem per directory; no cross-subsystem imports, ever.
  Runtime access via the context registry: `ctx.get('fx')`.
- Cross-subsystem event vocabulary: the FULL list of events with payload shapes. The shipped
  FPS used exactly 15 (weapon:fire, weapon:reload, damage:applied, entity:died,
  projectile:spawn, projectile:explode, pickup:collected, wave:started, wave:cleared,
  player:spawned, player:damaged, match:ended, ui:pause, ui:resume, quality:changed).
  Every event was added to the document BEFORE any emitter existed. Ad-hoc strings invented at
  call sites are how two subsystems silently disagree about a payload.
- Shared enums (surface types etc.), quality presets, simulation constants, visual bar.

Why it matters: on a multi-agent or multi-session build, this document is the only
coordination mechanism that actually works. Every session that skipped it produced integration
defects that a later session had to excavate.

## Law 2: AmbientLight is the cause of flat lighting

Evidence: five consecutive blind A/B rounds against real COD frames were lost 0-4 at judge
confidence 1.0. Each round's response to "flat, no light bounce" critiques was to RAISE the
AmbientLight intensity. AmbientLight adds constant irradiance to every surface regardless of
normal direction - it is mathematically the definition of flat lighting.

Detection: `grep -r "PMREM\|RGBELoader" src/` - zero hits means the renderer has NO
direction-varying indirect light at all, and every "add bounce" complaint is unfixable until
that changes.

Fix hierarchy (in order):
1. PMREM prefiltered environment map (from an HDR or a Scene-built environment) driving
   `scene.environment` - gives direction- and roughness-varying indirect light.
2. HemisphereLight for cheap sky/ground color separation.
3. Ambient occlusion (SSAO/GTAO or baked) to restore contact darkening.
4. Constant AmbientLight only as a small floor, intensity < 0.2.

## Law 3: Never duck the base locomotion layer

Setup: full-body locomotion clips (72 tracks) as the base layer; upper-body combat clips
(fire/reload/hit-react, 13-14 tracks after masking) layered on top.

The trap: setting base weight to 0.45 "to let the action read". THREE.PropertyMixer
normalizes per-property by the CUMULATIVE weight of the actions that BIND that property.
Arm bones are bound by both layers -> normalized correctly. Leg bones are bound ONLY by the
base -> a 0.45 base weight leaves them blending 55 percent toward BIND POSE.

Measured: 36.47 deg of leg-joint corruption, against the walk cycle's own 40.65 deg swing -
i.e. the legs were nearly as wrong as the entire animation's range.

The fix: base stays at weight 1.0; the action layer wins on shared bones by weight dominance
(ACTION_DOMINANCE = 4 -> action gets 4/(4+1) = 80 percent on shared bones; legs remain 100
percent locomotion because nothing else binds them).

Measured after fix: 0.041 deg deviation - an 890x reduction. Verified by mutation testing:
re-introducing the ducked weight reproduced the corruption; the harness catches it.

## Law 4: Gate the reachable surface

Three real failures that shipped behind green gates:

1. Multiplayer passed 163/163 automated checks while being UNREACHABLE - there was no host/join
   UI. The checks exercised raw Node sockets directly; no player could ever reach the feature.
2. A prop-density gate certified the WRONG MAP because the gate loaded its own scene rather
   than entering through map selection.
3. The mobile joystick was dead for every real user through FOUR QA passes. The tests
   synthesized touch events on the invisible grab band element; real thumbs press the visible
   sibling ring. Sibling elements do not bubble events to each other, so the visible control
   was wired to nothing and every synthetic test passed.

Rule: a gate that does not enter through the player-reachable surface (real UI, real input
path, real deployment) verifies the implementation, not the feature.

## Law 5: A 200 is not deploy verification

Evidence: the GitHub Pages deploy returned 200 on the index and rendered a playable game -
while models/characters/soldier.glb was absent from the deployed file set. Every enemy
silently fell back to primitive capsules. An entire mission step's output was invisible in
production and nobody noticed from the status code. Separately, 17 MB of dead raw texture PNGs
shipped because the deploy copied a source directory wholesale.

Procedure:
1. Build, then serve the STAGED bytes locally and run the smoke gate against that server.
2. Diff the staged file list against the runtime fetch list: grep src/ for every fetched path
   (glb, ktx2, hdr, json, audio) and assert each exists in the staging dir.
3. Push, then re-run the gate against the PUBLIC URL.
4. GitHub Pages: include .nojekyll (underscore-prefixed paths are otherwise dropped).
5. Diff deployed size against expected; a 17 MB surprise is a copy error, not a feature.
