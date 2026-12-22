---
phase: 01-the-function
plan: 03
subsystem: game
tags: [canvas2d, tactics, stealth, web-audio, touch-controls, single-file]

# Dependency graph
requires: [01-02]
provides:
  - tactics state (distractCharges, noCharges, onCall, battery, lureUntil, boundaryPenalty)
  - useDistract() gossip lure with a stage hotspot and lured relative state
  - FAKE CALL hold (Space) with battery drain/recharge, ringtone chase and a lock below 20
  - useBoundary() "NO." shove + stun with a 150-point penalty
  - HUD readouts (#distract-hud, #battery-meter, #call-chip, #no-hud, #penalty-hud)
  - touch tactics bar (#btn-distract, #btn-call, #btn-no)
  - self-test cases core-08-*, core-09-*, core-10-*
affects: [01-04]

actuals:
  tokens: 5096
  tasks: 3
  commits: 3
  plan_head_before: a986ffd
  plan_head_after: 986407e

tech-stack:
  added: []
  patterns:
    - One tactics object with guarded use functions so charges can never double-spend
    - Lured relatives use their own state branch that returns before detection
    - WebAudio ringtone created lazily and wrapped so headless/muted runs never throw
    - Touch buttons dispatch the exact same handlers as the keys; CALL is a hold via pointerup/pointercancel/pointerleave

key-files:
  created: []
  modified: [index.html]

key-decisions:
  - "Lure target is a stage hotspot in front of the STAGE solid (800,180), not its centre, so relatives are not pushed out of a solid while approaching."
  - "A relative at battery zero forces callHeld false (not just onCall), so the held key cannot re-arm the call in a loop after recharging."
  - "FAKE CALL suppresses detection via canSee, so detection decays instead of merely stopping; chases are dropped after 0.8s on call."
  - "NO. shove resolves before the stun fields are set, so a pushed relative cannot re-detect in the same frame (plan assumption)."
  - "Boundary radius 220 and push 120 clear space around the player without emptying the whole hall."

requirements-completed: [CORE-08, CORE-09, CORE-10]

coverage:
  - id: D1
    description: "DISTRACT shows the authored gossip line, lures non-chasing relatives to the stage for 2.5s, clears detection, and cannot be used at zero charges or during an active lure"
    requirement: CORE-08
    verification:
      - kind: unit
        ref: "index.html?selftest=1#core-08-distract"
        status: pass
      - kind: unit
        ref: "index.html?selftest=1#core-08-no-charge-at-zero"
        status: pass
      - kind: unit
        ref: "index.html?selftest=1#core-08-chasing-stays"
        status: pass
    human_judgment: false
  - id: D2
    description: "FAKE CALL is a hold that hides you, halves speed, drains the battery in ~4s, recharges on release, and at zero forces a ringtone chase"
    requirement: CORE-09
    verification:
      - kind: unit
        ref: "index.html?selftest=1#core-09-call-protects"
        status: pass
      - kind: unit
        ref: "index.html?selftest=1#core-09-battery-drain"
        status: pass
      - kind: unit
        ref: "index.html?selftest=1#core-09-ringtone-chase"
        status: pass
      - kind: unit
        ref: "index.html?selftest=1#core-09-recharge"
        status: pass
    human_judgment: false
  - id: D3
    description: "The NO. boundary spends its one charge once, shoves and stuns nearby relatives, deducts exactly 150, and the three touch buttons mirror the keys"
    requirement: CORE-10
    verification:
      - kind: unit
        ref: "index.html?selftest=1#core-10-shove-stun"
        status: pass
      - kind: unit
        ref: "index.html?selftest=1#core-10-penalty"
        status: pass
      - kind: unit
        ref: "index.html?selftest=1#core-10-one-charge"
        status: pass
      - kind: unit
        ref: "index.html?selftest=1#core-10-buttons"
        status: pass
    human_judgment: false
  - id: D4
    description: "Tactic feel, gossip banner, shockwave and touch bar look right at 390x844 and 1920x1080"
    verification: []
    human_judgment: true
    rationale: "Visual composition and the tension of the battery risk cannot be asserted from a DOM dump; needs a human look."

duration: 18min
completed: 2026-12-22
status: complete
---

# Phase 1 Plan 03: Tactics Summary

**Three family-function verbs: DISTRACT pulls the room to the stage with a gossip line, FAKE CALL buys invisibility while draining a battery that ends in a ringtone chase, and the one-shot NO. boundary shoves and stuns relatives for a 150-point penalty, all mirrored by touch buttons.**

## Performance

- **Duration:** 18 min
- **Completed:** 2026-12-22
- **Tasks:** 3
- **Files modified:** 1

## Accomplishments
- `tactics` state with guarded use functions: `useDistract()` (3 charges, 2.5s lure), FAKE CALL hold (battery 100, 25/s drain, 12/s recharge, lock below 20), `useBoundary()` (1 charge, 150 penalty).
- Lured relatives walk to the stage hotspot, stop detecting entirely, and return to patrol when the lure expires; a chasing relative is never lured.
- Battery risk is real: at zero while held, ON CALL ends, a square-wave ringtone plays (silent when muted), and the nearest relative starts chasing with a "Ringtone!" bubble.
- The NO. shockwave ring is drawn, nearby relatives are pushed out of solids and stunned for 1.2s, and the penalty is visible in the HUD.
- Touch bar (`#btn-distract`, `#btn-call`, `#btn-no`) shares the key handlers, with CALL as a hold; shown on coarse pointers or narrow viewports.
- 11 new self-test cases (core-08..10); the full 26-case `?selftest=1` run passes at 390×844 and desktop.

## Task Commits

Each task was committed atomically:

1. **Task 1: DISTRACT end to end: gossip line lures relatives to the stage** - `1d60d5a` (feat)
2. **Task 2: FAKE CALL: hold to be ignored, battery drains, ringtone gives you away** - `af0944f` (feat)
3. **Task 3: "NO." boundary shove with score penalty, plus touch buttons** - `986407e` (feat)

**Plan metadata:** docs commit containing this SUMMARY, STATE.md and ROADMAP.md.

## Files Created/Modified
- `index.html` - Added the tactics state and handlers, lured relative branch, call battery/ringtone logic, boundary shockwave, HUD readouts, touch bar, and 11 self-test cases.

## Decisions Made
- Lure target is a hotspot in front of the stage (800,180) rather than the stage centre, so approach paths do not end inside a solid.
- Reaching zero battery forces the held state off, so recharging cannot silently re-arm the call while the key is still down.
- FAKE CALL suppresses `canSee` (detection decays) and breaks existing chases after 0.8s, matching the plan assumption that it must work when it matters.
- Buttons call the same functions as the keys instead of duplicating logic; CALL's hold is pointerdown → pointerup/pointercancel/pointerleave.

## Deviations from Plan

None - plan executed exactly as written (three stages built and committed in order, each passing its own verify gate).

## Issues Encountered
- `gsd_run` / `gsd-tools` is not installed on this machine, so init/state/roadmap updates were done by hand (reading the on-disk planning files) instead of through the SDK verbs.
- Commits were made on `main` on the orchestrator-dispatched working tree, as a sequential executor (same as plans 01-01 and 01-02).

## User Setup Required

None - no external service configuration required.

## Next Phase Readiness
- All three tactics are live from keyboard and touch; the stealth loop can now be survived rather than only failed.
- Plan 01-04 can build samosas, exit gating, scoring (using `tactics.boundaryPenalty`), functions and persistence on top.

---

## Self-Check: PASSED

- `index.html` exists; this SUMMARY exists; commits `1d60d5a`, `af0944f`, `986407e` are ancestors of HEAD.
- `?selftest=1`: all 26 cases PASS at 390×844 and desktop; no FAIL lines.
