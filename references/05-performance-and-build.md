# Performance Measurement and Build Hygiene

## Distribution, never median

A static-camera benchmark reporting 94 fps can sit on top of a game that is unplayable at
12 fps in real gameplay. Profile with the camera moving, firing, AI active, at REAL device
pixel ratio, and report p50/p95/p99/max plus hitch attribution.

Mission harness: 32 cells (4 maps x 8 modes), 9 s + 60 shots per cell, all cells > 60 fps,
worst cell harbour x seek-and-destroy at 78.7 fps. One number per cell hides nothing; one
number per game hides everything.

Environment checks the harness must make on itself:
- Assert it did NOT land on SwiftShader (renderer string check). SwiftShader is a CPU
  rasterizer; its numbers can neither prove nor disprove a 60 fps claim.
- Playwright on Windows: pin channel='chromium'. The default resolves to headless_shell,
  which has different GPU behavior. A sandbox reset also wipes the browser cache -
  re-run playwright install chromium.
- Two concurrent probes on one machine produce phantom hitches (measured: a 7225 ms cpuP99 on
  one cell caused purely by a sibling probe's CPU contention). Profile serially.

## Boot time is a gated budget

A 71-second boot once shipped unflagged against an 8-second budget because nothing measured
it. Gate time-to-first-interactive-frame like any other metric. Shader prewarm belongs BEHIND
the loading screen and must be simulation-transparent (snapshot/restore clock, RNG, and
fixed-step accumulator).

## Shader compilation traps (measured)

- Prewarm every permutation behind the loading screen. Impact measured on an earlier build:
  p50 12-17 -> 28-30 fps, worst frame 1236 ms -> 66-82 ms, compiles during play 86 -> 0.
- Keep the VISIBLE LIGHT COUNT constant. The count is baked into every lit material's program
  key: one lamp toggling visibility recompiles every lit material - measured +33-36 programs,
  640-900 ms on that frame. Drive intensity to 0 and leave visible=true (contributes exactly
  0.0 irradiance), or maintain a fixed slot budget with ballast lights.
- compileAsync only reaches the forward lit pass of what is currently in the scene graph.
  Depth/shadow variants and post materials need explicit per-subsystem prewarm hooks.
- Bind a scratch render target while compiling: three folds outputColorSpace AND toneMapping
  into the program cache key from the currently bound target; compiling against the canvas
  produces the wrong variant and silently wastes the work.

## Vite / bundler hygiene

- three's DRACOLoader and KTX2Loader have TOP-LEVEL SIDE EFFECTS: importing the module - even
  with zero call sites - makes Vite emit ~1.8 MB of decoder payload. If the project does not
  load compressed assets, alias the loaders to an empty module.
- Use a __QA_BUILD__ define so debug entry points, gate hooks, and dev panels are statically
  eliminated from the production bundle (verified by grepping the emitted JS).
- Diff emitted bundle size against the previous build; unexplained growth is a regression.

## Runtime discipline

- Fixed-step simulation with a substep cap; render interpolated with alpha. Cap the delta
  after a visibility pause or the resumed frame blows the substep cap.
- No allocation in update loops: new THREE.Vector3() inside update() is a bug. Preallocate in
  init(), reuse scratch objects.
- Seeded xoshiro128** RNG with forkable named streams; Math.random() nowhere in gameplay or
  visuals. Without this, no capture is reproducible and no pixel gate is possible.
- Teardown: dispose geometries/materials/textures/render targets, cancel RAF, clear timers,
  disconnect observers, kill tweens, guard async loaders with an isDisposed flag.
