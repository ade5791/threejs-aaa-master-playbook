# threejs-aaa-master-playbook

Master playbook for building, polishing, and shipping AAA-quality Three.js browser games.

Every rule in this repo was MEASURED - not theorized - during a 21-step extended mission that
built and shipped a browser FPS from scratch:

- 4 maps x 8 game modes, all cells profiled above 60 FPS
- 9 weapons (6 generated GLBs via fal.ai) with idle/fire/reload/ADS animation
- Rigged soldier enemies (Meshy auto-rig) with layered combat animation
- Multiplayer with in-game host/join UI
- Mobile touch controls with safe-area insets
- Blind A/B judged against real Call of Duty frames across multiple critique rounds

Live proof build: https://ade5791.github.io/aaa-fps-threejs-build/

## Layout

```
SKILL.md                       The condensed operating skill (agent-ingestible)
references/
  01-five-laws.md              The five non-negotiable laws, with the measurements behind them
  02-architecture-contract.md  Engine contract: subsystems, events, ownership, constants
  03-lighting-and-photometrics.md  AmbientLight trap, PMREM hierarchy, photometric diff protocol
  04-animation-layering.md     Upper-body layering law, rig harness truths, clip-map wiring
  05-performance-and-build.md  Distribution profiling, shader prewarm, DRACO/Vite build hygiene
  06-qa-gates.md               Reachable-surface gating, deploy verification, UI slop gate
  07-critique-handling.md      Symptom-vs-diagnosis, sequential vs parallel passes (measured)
  08-mission-log.md            What the 21 steps actually were, and what each one taught
```

## Companion skill layers (non-overlapping)

- Visuals-only requests -> Three.js Awesome Graphics pack (24 expert systems):
  https://github.com/scottstts/Threejs-Awesome-Graphics-Agent-Skills
- Spatial / stateful game logic -> GameBlocks (75 modules): https://github.com/xt4d/GameBlocks
- 3D asset generation and rigging -> char3d pipeline (Rodin static, Meshy mesh + auto-rig)
- Reference FPS doctrine -> https://github.com/mshumer/Claude-of-Duty

## How an agent uses this

1. Read SKILL.md for the operating rules.
2. Pull the specific references/ doc when working the matching phase.
3. The five laws are gates, not suggestions: contract before code, no AmbientLight fixes,
   never duck the base locomotion layer, gate the reachable surface, a 200 is not deploy
   verification.

MIT licensed. Numbers in these docs come from the mission's own diagnosis artifacts.
