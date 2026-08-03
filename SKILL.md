# threejs-aaa-master-playbook (SKILL)

Build, polish, and ship AAA-quality Three.js browser games end-to-end. Use for any full game
build, upgrade, polish, premium/AAA/release-ready request, FPS/action game, visual quality push
against a reference, animation layering, QA gating, performance verification, or hosted
deployment of a Three.js game.

## The Five Laws

1. CONTRACT BEFORE CODE. Write ARCHITECTURE.md first: subsystem interface
   (static id/deps + init(ctx)/fixedUpdate(dt)/update(dt,alpha)/lateUpdate/dispose), directory
   ownership, the full cross-subsystem event vocabulary with payload shapes (the shipped FPS
   used exactly 15 events - every event added to the doc BEFORE any emitter existed), quality
   presets, simulation constants, and the visual bar. Subsystems never import each other;
   runtime access goes through ctx.get('id'). See references/02.

2. AMBIENTLIGHT IS THE CAUSE OF FLAT LIGHTING, NOT THE FIX. Five consecutive blind rounds lost
   0-4 at confidence 1.0 while the build fought "flat, no bounce" complaints by RAISING
   AmbientLight - which adds constant irradiance regardless of surface normal, i.e. the literal
   defect being complained about. Fix hierarchy: PMREM prefiltered environment (grep the render
   code for PMREM|RGBELoader - zero hits means no direction-varying indirect light exists at
   all), hemisphere light, ambient occlusion, constant ambient only as a tiny floor (< 0.2).
   See references/03.

3. NEVER DUCK THE BASE LOCOMOTION LAYER. Upper-body combat clips (fire/reload/hit, 13-14
   tracks) played over full-body locomotion (72 tracks): ducking the base to 0.45 leaves the
   legs 55 percent BIND POSE, because PropertyMixer normalizes per-bone by the cumulative
   weight of actions BINDING that bone - and nothing else binds the legs. Measured 36.47 deg
   leg corruption vs the walk's own 40.65 deg swing. Correct: base weight 1.0, action dominant
   by weight (ACTION_DOMINANCE = 4 gives 80 percent on shared bones; legs stay 100 percent
   locomotion). Measured after fix: 0.041 deg - an 890x reduction, mutation-tested.
   See references/04.

4. GATE THE REACHABLE SURFACE. Three shipped failures had green gates: multiplayer passed
   163/163 checks while being UNREACHABLE by a player (no host/join UI - the checks drove raw
   Node sockets); a prop gate certified the wrong map; the mobile joystick was dead for every
   real user through four QA passes because tests synthesized touches on the invisible grab
   band while real thumbs press the visible sibling ring (sibling elements do not bubble to
   each other). Every gate must enter through the surface the player actually uses.
   See references/06.

5. A 200 IS NOT DEPLOY VERIFICATION. A live deploy returned 200 while
   models/characters/soldier.glb was missing - every enemy silently fell back to primitive
   shapes and an entire mission step was invisible in production - and 17 MB of dead PNGs
   shipped. Verify staged bytes on a local server BEFORE pushing; diff the deployed file list
   against the runtime fetch list (grep src/ for every fetched path); re-run gates on the
   public URL. GitHub Pages needs .nojekyll. See references/06.

## Procedure

S1 contract -> S2 core (registry, fixed-step loop with substep cap and post-pause delta cap,
seeded xoshiro128** RNG - no Math.random anywhere) -> S3 render stack (ACESFilmic + sRGB +
shadows + PMREM environment; dual scene with cleared depth for the viewmodel so it can never
clip; autoClear=false; info.autoReset=false) -> S4 gameplay in VERTICAL SLICES
(movement/camera/collision -> one combat verb -> one enemy with telegraph and counterplay ->
one reward -> one transition; gate each slice before starting the next; a static scene is NOT
a game) -> S5 characters via the char3d pipeline plus Law 3 -> S6 shader prewarm behind the
loading screen (keep the visible light count constant: one light toggling visibility recompiles
every lit material - measured +33-36 programs, 640-900 ms on that frame; drive intensity to 0
instead) -> S7 QA -> S8 ship.

## Photometric diff (predicts blind-judge verdicts)

Compare build vs reference as build/reference ratios: highlightOcc (x0.01-0.3 reads as "matte
chalky untextured" even with five authored PBR channels - references always carry small blown
speculars), edgeDensity (x0.08 reads as "blocky/flat" - a CONTENT defect no post-processing can
fix), detailGrad, localStd, meanLuma (match the lighting scenario per reference frame - one
day-vs-night mismatch poisoned 2 of 7 metrics for an entire round), shadowOcc (x2.9 = crushed
shadows), tonalBins (43/64 = banding). Histogram tuning cannot fix content: pose/contrast/grain
sweeps tune how the frame is measured; judges complain about what is IN the frame.
NO-POST BASELINE GATE: disable all post-processing; the scene must still read.

## Performance and QA

Distribution, never median: p50/p95/p99/max at real device pixel ratio, camera moving, firing,
AI active, on EVERY map x mode combination (mission: 32 cells, 9 s + 60 shots each; worst cell
harbour x sd at 78.7 fps). Assert the harness did not land on SwiftShader. Boot time is a gated
budget (a 71 s boot once shipped unflagged against an 8 s budget). Build hygiene: three's
DRACOLoader/KTX2Loader top-level side effects make Vite emit ~1.8 MB of decoder payload even
with zero load call sites - alias them out if unused; a __QA_BUILD__ define statically
eliminates debug entry points. Playwright on Windows: pin channel='chromium' (the default
resolves to headless_shell). UI slop gate: one HUD with gameplay-critical state only, ONE pause
menu owning all sub-panels, zero dev surfaces in production; mobile is a primary surface
(touch stick + fire/ADS, safe-area insets, rotate prompt, and the gate presses the VISIBLE
controls).

## Runtime resilience (guards for the GPU/driver long tail)

Gates catch what you tested; runtime guards catch what you cannot test. Three patterns verified
in an independent production codebase (rork-medieval-3d-chess) that converged on them after
shipping failures - including an independent rediscovery of the light-count recompile law:

1. LIGHT POOL, NEVER PER-EFFECT LIGHTS. Per-spell PointLights changed the scene light count
   ~8x/second during a three-bolt volley and hung the tab (every change recompiles every lit
   material). Fix: a fixed pool of lights added to the scene ONCE, size tied to the quality
   preset (e.g. postFx ? 3 : 0); effects acquire(color, range)/release(); overflow demand runs
   UNLIT rather than growing the set; prioritize slots by gameplay salience.
2. BLACK-FRAME WATCHDOG. Some GPU/driver combos silently output an empty frame through the
   composer while every call reports success. Sample an 8x8 centre block via gl.readPixels
   twice during the first ~3 s of runtime; if both are black, permanently fall back to plain
   forward rendering. Never run readPixels per-frame (pipeline stall).
3. FRAME-ERROR CONTAINMENT + AUTO STEP-DOWN. try/catch the frame body inside the RAF loop;
   after 3 repeated frame errors drop post-fx and continue - a misbehaving effect must never
   take the whole scene down. Allow ONE automatic quality step-down from a rolling fps sample,
   never a downgrade spiral.

Determinism scope: seeded RNG + fixed-step is MANDATORY for continuous-simulation games; for
turn-based/cinematic games it is a deliberate trade-off (you lose reproducible capture and the
pixel-diff gate) - decide explicitly, never by default. See references/09.

## Animation/rig harness truths

Measure LOCAL joint quaternions, not world position (hips recoil translates the feet
legitimately). Pin the base clip phase explicitly (mixer.setTime rewrites every action;
comparing two walk phases produced a bogus 65 deg deviation). A deviation larger than the
animation itself means the HARNESS is wrong. Identical values on independent assertions are a
harness artifact. Enemies need fire/reload/hit-react clips wired into the CLIP MAP, not just
downloaded (a prior run downloaded six action GLBs and wired two). Gate LAYERED playback, not
clip existence.

## Critique handling

Critic feedback is a symptom report, never a diagnosis - measure the rendered luminance terms
before acting (the correct fix is sometimes the opposite of the request). Sequential
single-owner passes beat parallel fan-out on coupled systems - measured: three rounds of six
parallel agents moved quality +0.46 and INCREASED frame-ruining defects; one sequential pass
moved it +1.00 and halved defects. Tonemapping + sky + indirect light are one coupled system
with one owner. Fresh-run discipline: when re-running a step, first write DIAGNOSIS.md
measuring what the prior approach got wrong from its own artifacts.

## Routing (non-overlapping layers)

- Visuals-only -> Three.js Awesome Graphics pack (24 systems; the mechanism lives in
  references/, not SKILL.md; route to 2-5 skills, never all; post is a finish, not a fix).
- Spatial/stateful logic -> GameBlocks (75 modules; WorldBasis is the coordinate source of
  truth; copy modules preserving relative paths).
- 3D assets -> char3d (Rodin static, Meshy mesh + auto-rig, pre-rig gate, merge clips onto one
  skeleton, re-host expiring URLs immediately).
- Full game end-to-end -> THIS skill, pulling the others as sub-phases.

Do NOT use this skill for: visuals-only requests with no gameplay, pure movement/camera/AI
logic questions, generating or rigging a model with no game build, 2D canvas games, non-game
Three.js scenes, or WebGPU/TSL-only experiments.
