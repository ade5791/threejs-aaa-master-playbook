# Critique Handling: Symptom vs Diagnosis, Sequential vs Parallel

## Critic feedback is a symptom report, never a diagnosis

"Looks untextured" does not mean "add textures". Measure the rendered luminance terms first:
a specular-dominated surface READS as untextured even with five authored PBR channels
(highlightOcc ratio x0.01-0.3 against references - see 03-lighting-and-photometrics.md).
Crushing albedo to fight a brightness complaint makes the chalky read worse. The correct fix
is sometimes the exact opposite of the literal request.

Procedure on receiving a critique:
1. Capture the criticized frame deterministically.
2. Compute the photometric metrics against the reference.
3. Attribute the complaint to a metric (or to content - edgeDensity - which no grading fixes).
4. Fix the attributed cause; re-measure; only then re-submit for judgment.

## Sequential single-owner beats parallel fan-out (measured)

On coupled visual systems, the mission measured both strategies against the same blind-judge
bar:

- Three rounds of SIX PARALLEL agents, each assigned a visual concern: quality moved +0.46,
  and frame-ruining defects INCREASED (agents fought over tonemapping/sky/indirect-light
  interactions; each local improvement broke a sibling's assumption).
- ONE SEQUENTIAL pass with a single owner per coupled concern: +1.00 quality, defects halved.

Rule: tonemapping + sky + indirect light are ONE coupled system. Assign one owner. Parallelize
only across genuinely decoupled subsystems (weapons vs UI vs audio), never within the lighting
and color pipeline.

## Fresh-run discipline

When re-running a failed or stale step, the FIRST artifact of the new run is DIAGNOSIS.md:
measure what the prior approach got wrong FROM ITS OWN ARTIFACTS (its captures, its gate
output, its diffs) before writing any new code. Every mission step that skipped diagnosis
repeated at least one prior mistake; every step that wrote it first did not.

## Blind A/B protocol notes

- Judges at confidence 1.0 are consistent: five rounds of 0-4 losses tracked the same two
  metric families (highlightOcc, edgeDensity) the whole time. The lesson is to measure the
  metrics BEFORE burning a judge round.
- Match lighting scenario per reference frame (day frame vs day reference); one mismatch
  poisoned 2 of 7 metrics for a full round.
- The honest ceiling: a fully procedural build reached 5.05/10 against real COD and every
  critic still picked the real frame. Material richness at close range is where procedural
  loses; budget generated/authored assets for hero surfaces.
