---
phase: 01-the-function
plan: 02
subsystem: game
tags: [canvas2d, stealth, vision-cones, line-of-sight, state-machine, single-file]

# Dependency graph
requires: [01-01]
provides:
  - RELATIVE_ARCHETYPES (aunty/uncle/cousin) + authored QUESTIONS
  - relatives array with a patrol -> chase state machine
  - cone geometry (pointInConeGeom, conePolygon) and lineOfSight() occlusion
  - BETA! detection meter (#beta-meter), hearts HUD (#hearts)
  - catch -> heart loss -> respawn + invulnerability -> loss overlay (#loss-overlay) with RETRY
  - self-test cases core-04-*, core-05-*, core-06-*, core-07-*
affects: [01-03, 01-04]

actuals:
  tokens: 5200
  tasks: 3
  commits: 3
  plan_head_before: 680daac
  plan_head_after: 3117a48

tech-stack:
  added: []
  patterns:
    - Per-relative state machine with shared patrol/chase logic and per-archetype parameters
    - Segment-vs-rect (slab) intersection reused for both LOS checks and cone ray-clipping
    - Test isolation via debugHold + moving non-target relatives off-screen

key-files:
  created: []
  modified: [index.html]

key-decisions:
  - "Three archetypes share one patrol->chase machine; only cone range, FOV, speed and colour differ."
  - "Detection requires the geometric cone AND clear line of sight; the drawn cone is ray-clipped at solids so cover reads visually."
  - "Respawn keeps the fixed spawn point and instead blinds a relative whose cone would cover it (matches the plan assumption)."
  - "One heart per contact is enforced by starting invulnerability inside doCatch and breaking the catch loop, so overlapping relatives cannot double-deduct."
  - "Relative bodies are solid for player movement in real play; self-tests isolate one relative at a time so the shell tests stay deterministic."

requirements-completed: [CORE-04, CORE-05, CORE-06, CORE-07]

coverage:
  - id: D1
    description: "Relatives patrol with visible cones; cones and detection are blocked by solid cover"
    requirement: CORE-04
    verification:
      - kind: unit
        ref: "index.html?selftest=1#core-04-los-blocked"
        status: pass
      - kind: unit
        ref: "index.html?selftest=1#core-04-cone-clipped"
        status: pass
    human_judgment: false
  - id: D2
    description: "Standing in a cone fills the BETA! meter; full detection triggers chase with a question bubble"
    requirement: CORE-05
    verification:
      - kind: unit
        ref: "index.html?selftest=1#core-05-detect-chase"
        status: pass
    human_judgment: false
  - id: D3
    description: "A catch costs one heart, flashes CAUGHT! with name+question, respawns with invulnerability; three catches end the run"
    requirement: CORE-06
    verification:
      - kind: unit
        ref: "index.html?selftest=1#core-06-catch-heart"
        status: pass
      - kind: unit
        ref: "index.html?selftest=1#core-06-one-heart-per-contact"
        status: pass
      - kind: unit
        ref: "index.html?selftest=1#core-06-third-catch-loss"
        status: pass
      - kind: unit
        ref: "index.html?selftest=1#core-06-respawn-safe"
        status: pass
    human_judgment: false
  - id: D4
    description: "Aunty/Uncle/Cousin spawn with distinct cone range, FOV and speed tells"
    requirement: CORE-07
    verification:
      - kind: unit
        ref: "index.html?selftest=1#core-07-archetype-tells"
        status: pass
      - kind: unit
        ref: "index.html?selftest=1#core-07-three-spawned"
        status: pass
    human_judgment: false
  - id: D5
    description: "Cones, chase bubbles, meter and loss screen feel right at 390x844 and 1920x1080"
    verification: []
    human_judgment: true
    rationale: "Visual composition and chase feel cannot be asserted from a DOM dump; needs a human look."

duration: 20min
completed: 2026-12-22
status: complete
---

# Phase 1 Plan 02: Relatives & Stealth Summary

**Three archetypes (Aunty/Uncle/Cousin) patrol a hall drawing ray-clipped vision cones; cone + line-of-sight fills a BETA! meter that starts a chase with a question bubble, and a catch costs a heart, respawns you, and ends the run at three.**

## Performance

- **Duration:** 20 min
- **Completed:** 2026-12-22
- **Tasks:** 3
- **Files modified:** 1

## Accomplishments
- `RELATIVE_ARCHETYPES` + authored `QUESTIONS` for aunty, uncle and cousin, each with its own colour, cone range, FOV and speed.
- `relatives` array driven by one `patrol -> chase` state machine (waypoints, detection, stun/blind timers, chase cooldown that reverts to patrol when sight is lost).
- Vision cones drawn as ray-clipped polygons that visibly stop at furniture; `lineOfSight()` gates detection so cover really hides you.
- `#beta-meter` detection bar, `#hearts` HUD, `CAUGHT!` banner naming the relative and question, respawn with 1.5s invulnerability, and `#loss-overlay` with a working RETRY.
- 9 new self-test cases (core-04..07); the full 15-case `?selftest=1` run passes and boot is free of uncaught exceptions.

## Task Commits

Each task was committed atomically:

1. **Task 1: One Aunty, one cone, one chase, one catch, one respawn** - `ea6f9ad` (feat)
2. **Task 2: Line-of-sight: cover blocks cones and detection** - `0b555a6` (feat)
3. **Task 3: Three archetypes with distinct tells** - `3117a48` (feat)

**Plan metadata:** docs commit containing this SUMMARY, STATE.md and ROADMAP.md.

## Files Created/Modified
- `index.html` - Added archetype table, relatives state machine, cone/LOS geometry, detection meter, hearts, catch/respawn/loss handling, HUD, and 9 self-test cases.

## Decisions Made
- Relatives share one state machine; only per-archetype numbers differ, so adding a type is a table entry.
- `lineOfSight()` (segment-vs-rect slab test) serves both detection and cone ray-clipping, so what you see is what detects you.
- Respawn keeps the fixed spawn point and blinds any relative whose cone covers it, rather than relocating the spawn.
- Invulnerability is set inside `doCatch` before the catch loop can reach the next relative, guaranteeing one heart per contact event.

## Deviations from Plan

None - plan executed exactly as written (the three stages were built and committed in order, each passing its own verify gate).

## Issues Encountered
- `gsd_run` / `gsd-tools` is not installed on this machine, so init/state/roadmap updates were done by hand (reading the on-disk planning files) instead of through the SDK verbs.
- Commits were made on `main` on the orchestrator-dispatched working tree, as a sequential executor.

## User Setup Required

None - no external service configuration required.

## Next Phase Readiness
- Stealth loop (see -> chase -> catch -> respawn -> loss -> retry) is complete and retryable.
- Plan 01-03 can now add the tactics (DISTRACT, FAKE CALL, "NO.") on top of `relatives`, `pointInConeGeom` and `resetRun`.

---

## Self-Check: PASSED

- `index.html` exists; this SUMMARY exists; commits `ea6f9ad`, `0b555a6`, `3117a48` are ancestors of HEAD.
- `?selftest=1`: core-04-los-blocked, core-04-cone-clipped, core-05-detect-chase, core-06-catch-heart, core-06-one-heart-per-contact, core-06-third-catch-loss, core-06-respawn-safe, core-07-archetype-tells, core-07-three-spawned all PASS; no FAIL lines.
