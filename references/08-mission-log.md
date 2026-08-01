# Mission Log: the 21 Steps and What Each Taught

Extended mission (ThinkForce), 21 steps, shipped browser FPS. Live build:
https://ade5791.github.io/aaa-fps-threejs-build/ (repo ade5791/aaa-fps-threejs-build).

| Step | What it did | The lesson it produced |
|---|---|---|
| S1 | Art direction + reference frames | Lock the visual bar and lighting scenarios BEFORE building; day-vs-night reference mismatch later poisoned metrics |
| S2 | Asset generation (fal.ai weapons, props) | Re-host expiring provider URLs in the same run; classify assets (procedural vs generated) before making them |
| S3 | Engine scaffold | Contract before code (Law 1); registry + fixed-step loop + seeded RNG first |
| S4 | Render stack + material audit | PMREM environment is the highest-leverage AAA change; material_audit.json per surface |
| S5 | Rendering diagnostics | Photometric diff protocol born here; histogram tuning cannot fix content |
| S6 | Weapons arsenal | Combat verbs as explicit state machines; viewmodel dual-scene |
| S7 | Gameplay loop | Vertical slices; a static scene is not a game |
| S8 | AI + enemies (first pass) | Gate clip-map wiring, not clip downloads (6 downloaded, 2 wired) |
| S9 | Ship pipeline + DRACO trace | three's DRACOLoader top-level side effect emits ~1.8 MB with zero call sites; alias it out |
| S10-S13 | Modes, maps, audio, HUD | One event vocabulary kept 4 maps x 8 modes integrable |
| S14 | Performance matrix | 32-cell distribution sweep; all cells > 60 fps; worst 78.7 fps; profile serially (probe contention produced a phantom 7225 ms p99) |
| S15 | Multiplayer | 163/163 green while unreachable - Law 4 born here |
| S16 | Host/join UI | The fix for S15: gate through the real menu path with two browser pages |
| S17 | Mobile controls | The invisible-joystick sibling-event bug; four QA passes missed it |
| S18 | Deploy + soldier GLB | 200 with missing soldier.glb - Law 5; manifest diff added; rigged enemy finally in production |
| S19 | Animation layering | The base-weight duck bug: 36.47 deg leg corruption -> 0.041 deg (Law 3) |
| S20 | UI slop cleanup | Dev stats panel out of production; one HUD, one pause menu |
| S21 | Final QA + blind A/B | Sequential single-owner pass +1.00 vs parallel +0.46; honest ceiling 5.05/10 vs real COD |

Costs and scale: ~$1600 total mission spend; 9 weapons (6 generated GLBs); 15-event
vocabulary; 12 surface types; 72-track locomotion clips, 13-14 track upper-body masks.

Related references:
- Claude-of-Duty (mshumer): the engine-contract and harness doctrine this mission validated.
- Meshy rigging docs: prerequisites, failure codes, action_id catalogue.
