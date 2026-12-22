---
phase: 01-the-function
plan: 01
subsystem: ui
tags: [canvas2d, vanilla-js, single-file, game-shell, localStorage, pointer-events]

# Dependency graph
requires: []
provides:
  - Self-contained index.html game shell (title overlay, HUD, canvas hall)
  - Fixed-step requestAnimationFrame loop with circle-vs-rect collision resolver
  - Keyboard and pointer-drag input
  - window.__bw debug surface and ?selftest=1 harness with 6 passing cases
affects: [01-02, 01-03, 01-04]

actuals:
  tokens: 4183
  tasks: 3
  commits: 3

tech-stack:
  added: []
  patterns:
    - Fixed-step accumulator loop driving one pure step(dt) function
    - Circle-vs-rect push-out collision with shortest-axis escape when the centre is inside
    - Named-rect SOLIDS array as the single collidable world description
    - In-page self-test registry (test(name, fn)) rendered into #selftest-results

key-files:
  created: [index.html]
  modified: []

key-decisions:
  - "Storage access wrapped in a try/catch probe with an in-memory fallback so private mode never throws"
  - "Pointer steering shares one code path for mouse and touch, distinguished only by the recorded pointerType"
  - "Self-test harness runs synchronously on boot with ?selftest=1 and skips the title gate"
  - "Dropped maximum-scale/user-scalable=no from the viewport meta for accessibility"

patterns-established:
  - "GAME_SCRIPT_START/END markers wrap the inline script so verification can extract it for node --check"
  - "Every mechanic gets a named self-test case (core-NN-*) that runs in headless Chrome"

requirements-completed: [CORE-01, CORE-02, CORE-03]

coverage:
  - id: D1
    description: "Single-file game boots to a title overlay with rules, Play and best score, with no console errors"
    requirement: CORE-01
    verification:
      - kind: automated_ui
        ref: "google-chrome-stable --headless=new --dump-dom file://index.html (asserts #game-canvas, #title-overlay, clean stderr)"
        status: pass
      - kind: unit
        ref: "index.html?selftest=1#core-01-boot"
        status: pass
    human_judgment: false
  - id: D2
    description: "Player moves with WASD/arrows and pointer drag, blocked by hall furniture, stage, buffet and a relative body, clamped to bounds"
    requirement: CORE-02
    verification:
      - kind: unit
        ref: "index.html?selftest=1#core-02-bounds"
        status: pass
      - kind: unit
        ref: "index.html?selftest=1#core-02-solid-block"
        status: pass
      - kind: unit
        ref: "index.html?selftest=1#core-02-touch"
        status: pass
    human_judgment: false
  - id: D3
    description: "Mute toggle persists through localStorage (with fallback) and the rules screen explains keyboard and touch controls"
    requirement: CORE-03
    verification:
      - kind: unit
        ref: "index.html?selftest=1#core-03-mute"
        status: pass
      - kind: unit
        ref: "index.html?selftest=1#core-03-rules"
        status: pass
      - kind: automated_ui
        ref: "grep gates: no fetch/XHR/WebSocket/http(s) URL, no external script/link/img in index.html"
        status: pass
    human_judgment: false
  - id: D4
    description: "Title screen, hall and HUD look and feel right at 390x844 and 1920x1080"
    verification: []
    human_judgment: true
    rationale: "Visual composition and play feel cannot be asserted from a DOM dump; needs a human look."

duration: 9min
completed: 2026-12-22
status: complete
---

# Phase 1 Plan 01: The Function Shell Summary

**One self-contained index.html with a title screen, fixed-step canvas loop, keyboard + pointer-drag movement, circle-vs-rect collision against the hall furniture, persisted mute state, and a 6-case in-page self-test harness.**

## Performance

- **Duration:** 9 min
- **Completed:** 2026-12-22T07:49:52Z
- **Tasks:** 3
- **Files modified:** 1

## Accomplishments
- Bootable single-file shell: title overlay (rules, Play, best score), HUD, 1600×900 canvas hall letterboxed into any viewport.
- Playable movement with WASD/arrows and pointer drag (mouse and touch share one path), clamped to bounds and blocked by six named solids.
- Mute button with `M` shortcut, persisted via a storage wrapper that falls back to memory when localStorage is unavailable.
- `window.__bw` debug surface and `?selftest=1` harness: core-01-boot, core-02-bounds, core-02-solid-block, core-02-touch, core-03-mute, core-03-rules all PASS.
- File remains fully self-contained: no network APIs, no URLs, no external assets.

## Task Commits

Each task was committed atomically:

1. **Task 1: Boot one playable path: title → Play → move → collide** - `63d1385` (feat)
2. **Task 2: Expand the arena: full solids, bounds, pointer drag, responsive layout** - `5ece09a` (feat)
3. **Task 3: Mute persistence, full rules screen, self-test wiring** - `790da66` (feat)

**Plan metadata:** docs commit containing this SUMMARY, STATE.md and ROADMAP.md.

## Files Created/Modified
- `index.html` - Entire game: inline CSS, canvas hall, title overlay, HUD, game loop, input, collision, storage wrapper, self-test harness.

## Decisions Made
- Storage wrapper probes localStorage once and falls back to an in-memory object, so mute and best score never throw in private mode.
- Pointer steering and keyboard both write the same velocity each frame; the last active source wins.
- Kept `ctx.fillRect`/`strokeRect` instead of `roundRect` for broad browser support.
- Removed `maximum-scale`/`user-scalable=no` from the viewport meta while doing the responsive pass (accessibility).

## Deviations from Plan

### Auto-fixed Issues

**1. [Rule 3 - Blocking] Verify grep matched the literal `FAIL:` inside the harness source**
- **Found during:** Task 1 (verification)
- **Issue:** `--dump-dom` echoes the inline script, so any literal `FAIL:` in source makes `! grep -q 'FAIL:'` fail even when every case passes.
- **Fix:** Build the failure label from `const FAIL_WORD = 'FAIL'` and concatenate `FAIL_WORD + ': '`, so the source contains no `FAIL:` substring.
- **Files modified:** index.html
- **Verification:** Task 1 verify command passes end to end.
- **Committed in:** `63d1385` (Task 1 commit)

---

**Total deviations:** 1 auto-fixed (1 blocking)
**Impact on plan:** No scope creep; the fix only affects how the harness builds its label string.

## Issues Encountered
- `gsd_run` / `gsd-tools` is not installed on this machine. Init, state and roadmap updates were therefore done by hand (reading the on-disk planning files) instead of through the SDK verbs.
- Git branch is `main` and this repo's whole history lives there; commits were made on the working tree the orchestrator dispatched, as a sequential executor.

## User Setup Required

None - no external service configuration required.

## Next Phase Readiness
- Shell, collision, input and harness are in place for plan 01-02 (relatives, vision cones, detection, chase, hearts).
- Remaining gap for later plans: tactic buttons, relatives logic, samosas/exit, scoring, audio.

---
*Phase: 01-the-function*
*Completed: 2026-12-22*

## Self-Check: PASSED

- index.html exists; SUMMARY exists; task commits 63d1385, 5ece09a, 790da66 are ancestors of HEAD.
