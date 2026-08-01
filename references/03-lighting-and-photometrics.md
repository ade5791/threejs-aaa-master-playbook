# Lighting and the Photometric Diff Protocol

## The render stack baseline

- Tonemapping: ACESFilmic, exposure-driven (not multiplier-driven). Output color space sRGB.
- scene.environment from a PMREM-prefiltered source. This is the single highest-leverage
  change for "AAA look" - it gives every PBR material direction- and roughness-varying
  indirect light.
- Shadows: cascaded or tightly-fitted PCF; contact darkening via AO.
- Dual scene for FPS viewmodels: world scene renders first, then renderer.clearDepth(), then
  a separate viewScene with its own camera - the weapon can never clip world geometry.
  Requires renderer.autoClear = false. Set renderer.info.autoReset = false when profiling.
- If the viewmodel has its own light rig, match its irradiance to the world rig or you will
  spend the whole project cheating albedos to compensate.

## The AmbientLight trap (Law 2) - full detail

See 01-five-laws.md. Detection one-liner: grep render code for PMREM|RGBELoader; zero hits
means no direction-varying indirect light exists.

## Photometric diff protocol

Blind judges' verdicts were predictable from seven scalar metrics computed on captured frames,
compared as build/reference ratios:

| Metric | What it measures | Failure signature (measured) |
|---|---|---|
| highlightOcc | fraction of pixels near clipping | x0.01-0.3 = "matte, chalky, untextured" - real photography always carries small blown speculars, even at night |
| edgeDensity | Sobel edge pixels per area | x0.08 = "blocky, flat, empty" - a CONTENT defect; no post pass can add geometry |
| detailGrad | mid-frequency gradient energy | low = "no surface detail" |
| localStd | local luminance std dev | low = "plastic, uniform" |
| meanLuma | overall brightness | must be compared against the SAME lighting scenario - one day-vs-night reference mismatch poisoned 2 of 7 metrics for an entire critique round |
| shadowOcc | fraction of near-black pixels | x2.9 = "crushed blacks" |
| tonalBins | occupied histogram bins (of 64) | 43/64 = visible banding |

Rules learned:
- Histogram tuning CANNOT fix content. Pose/contrast/grain sweeps change how the frame is
  measured; judges complain about what is IN the frame. When edgeDensity is x0.08, the fix is
  geometry and props, not grading.
- Match the lighting scenario per reference frame before trusting any luminance metric.
- NO-POST BASELINE GATE: disable the entire post chain; the scene must still read. If it only
  looks acceptable with bloom on, an authored system is missing.

## Visual quality bar (per surface)

- No flat/untextured surfaces: albedo variation, normal map, roughness variation, and a detail
  layer readable at half a metre.
- Physically plausible values: albedo 0.02-0.9, metals 0 or 1, real-world light intensities.
- Nothing perfectly straight, clean, or repeated: edge wear, grime in crevices, subtle warp,
  varied instance rotation/scale.
- Every action has weight: recoil, camera impulse, audio transient, visual effect on impact.
