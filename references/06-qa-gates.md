# QA Gates: Reachable Surface, Deploy Verification, UI Slop

## Reachable-surface gating (Law 4) - the three failures

1. MULTIPLAYER, 163/163 GREEN, UNREACHABLE. The gate suite drove raw Node WebSocket clients
   against the server code. Every check passed. There was no host/join UI in the game - no
   player could ever start or join a match. The feature "worked" and did not exist.
   Fix: the gate must click the actual menu buttons (Playwright through the real UI), host
   from one page, join from a second, and assert both players see each other in-world.

2. WRONG-MAP CERTIFICATION. A prop-density gate constructed its own scene with the map module
   it imported - which was not the map the game's map-select actually loads. It certified
   density on geometry the player never sees.
   Fix: enter through the game's own map selection path; assert the loaded map id.

3. THE INVISIBLE-JOYSTICK BUG (four QA passes, dead for every real user). The touch joystick
   was implemented as an invisible grab band with a visible ring as a SIBLING element. Tests
   synthesized touch events directly on the grab band: pass. Real thumbs press the visible
   ring: nothing, because sibling elements do not receive each other's events and the ring had
   no listener.
   Fix: gates must dispatch input on the VISIBLE element a user would target (query by what is
   rendered on top at the touch point - elementFromPoint - not by internal id).

Rule: a gate is only valid if it enters through the surface the player uses - real UI, real
input path, real asset pipeline, real deployment.

## Deploy verification (Law 5) - procedure

1. Build to a staging dir. Serve THOSE bytes locally (python -m http.server in the staging
   dir). Run the smoke gate (boot, first input, one core interaction, console clean) there.
2. Manifest diff: grep src/ for every runtime-fetched path (.glb/.ktx2/.hdr/.json/audio);
   assert each exists in staging. This is what catches the missing soldier.glb class of
   failure - the game runs, the fallback hides the loss, the step's work is invisible.
3. Size diff staging vs previous deploy. A 17 MB jump was dead raw texture sources copied
   wholesale; nothing in the game referenced them.
4. GitHub Pages: write .nojekyll or underscore-prefixed files are silently dropped.
5. Push, then re-run the smoke gate against the PUBLIC URL. A 200 on index.html proves
   nothing about the asset set.

## UI slop gate

Production UI surface must be exactly: one HUD showing gameplay-critical state only, ONE pause
menu that owns all sub-panels (settings, controls, quit), and zero dev surfaces (stats panels,
gate buttons, debug overlays - statically eliminated via __QA_BUILD__, verified by grep of the
emitted bundle). The mission shipped a dev stats panel to production once; it read as
amateurish in every screenshot until removed.

## Mobile as a primary surface

- Touch stick + fire/ADS buttons; primary actions thumb-reachable; no overlapping zones.
- Safe-area insets for notch devices; rotate prompt for portrait.
- Orientation change must never reset gameplay state.
- QA audio unlock (first-gesture), background/return, multi-touch, and the low-end quality
  tier.
- The mobile gate presses the VISIBLE controls (see failure 3 above).

## Test matrix

Launch, new game, controls, core action, encounter, reward, progression, save/continue,
loss/retry, pause, settings, completion - across desktop keyboard/mouse, touch portrait,
touch landscape, reduced motion. Deterministic review states via query parameters or seeded
fixtures, never campaign grinding.
