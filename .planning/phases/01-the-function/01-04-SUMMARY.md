---
phase: 01-the-function
plan: 04
subsystem: game
tags: [canvas2d, game-loop, scoring, progression, localStorage, web-audio, reduced-motion, single-file]

# Dependency graph
requires: [01-03]
provides:
  - samosas array + samosaCount, samosa HUD, collection feedback
  - EXIT door with locked/open states and an early-exit toast
  - computeScoreBreakdown() (base, time, samosas, hearts, no-contact, boundary penalty, total)
  - FUNCTIONS (8 named) + index-derived difficulty scaling, startFunction(i)
  - runScore, writeBest()/readBest() over `bw.best`, two-line result summaries
  - #win-overlay with breakdown, COPY RESULT and NEXT FUNCTION; #loss-overlay summary + copy
  - emoji particle system, WebAudio beep engine + audioStats, BETA! shout, chase ring, screen shake
  - prefers-reduced-motion CSS + reducedMotion flag
  - self-test cases core-11-*..core-15-* and core-loop-complete (40 cases total)
affects: [Phase 2 (deploy, QA, demo)]

actuals:
  tokens: 9606
  tasks: 3
  commits: 3
  plan_head_before: 9ad4672
  plan_head_after: 5d0b6ec

tech-stack:
  added: []
  patterns:
    - Function difficulty derived from the index (not the table row) so it keeps rising past the eighth name
    - One startFunction(i) rebuilds relatives/samosas/hearts/tactics for both fresh runs and NEXT
    - AudioContext created lazily behind a gesture flag and mute flag; audioStats makes mute testable
    - Reduced motion as both a CSS media query and a JS flag that caps particles and disables shake/pulse
    - Scripted full-loop self-test (collect -> win -> NEXT -> three catches -> retry)

key-files:
  created: []
  modified: [index.html]

key-decisions:
  - "Difficulty scales from the function index alone (count 3+i capped at 8, speed 1+0.08i, cone 1+0.05i); the FUNCTIONS table supplies the eight names so scoring stays monotonic across wraps."
  - "One samosa unlocks the exit; the other two are optional score. Touching a locked exit only shows a throttled toast and never consumes anything."
  - "The boundary penalty is subtracted inside computeScoreBreakdown so the displayed total is always the sum of the six rows."
  - "Best score is written only when a run beats it; a corrupt `bw.best` parses to 0 without throwing."
  - "COPY RESULT returns the copied text and leaves a real textarea in the DOM when the clipboard API is missing, so the result stays selectable."
  - "Hearts reset per function (fresh function, fresh three hearts); the run total accumulates across functions."
  - "AudioContext is only created after a gesture and while unmuted; beeps are wrapped so a blocked context cannot break the loop."

requirements-completed: [CORE-11, CORE-12, CORE-13, CORE-14, CORE-15]

coverage:
  - id: D1
    description: "Samosas collect on contact with feedback; the exit stays locked at zero and completes the function once one is eaten"
    requirement: CORE-11
    verification:
      - kind: unit
        ref: "index.html?selftest=1#core-11-exit-locked"
        status: pass
      - kind: unit
        ref: "index.html?selftest=1#core-11-samosa-collect"
        status: pass
    human_judgment: false
  - id: D2
    description: "Reaching the open exit shows a six-component score breakdown summing to the total and advances to a harder function"
    requirement: CORE-12
    verification:
      - kind: unit
        ref: "index.html?selftest=1#core-12-breakdown"
        status: pass
      - kind: unit
        ref: "index.html?selftest=1#core-12-advance"
        status: pass
    human_judgment: false
  - id: D3
    description: "Eight unique named functions cycle with rising difficulty; best total score persists and only improves"
    requirement: CORE-13
    verification:
      - kind: unit
        ref: "index.html?selftest=1#core-13-eight-functions"
        status: pass
      - kind: unit
        ref: "index.html?selftest=1#core-13-wrap-scaling"
        status: pass
      - kind: unit
        ref: "index.html?selftest=1#core-14-best-score-persist"
        status: pass
    human_judgment: false
  - id: D4
    description: "Win and lose screens show a two-line summary, COPY RESULT with a fallback, and RETRY that resets the run"
    requirement: CORE-14
    verification:
      - kind: unit
        ref: "index.html?selftest=1#core-14-summary-two-lines"
        status: pass
      - kind: unit
        ref: "index.html?selftest=1#core-14-copy-fallback"
        status: pass
      - kind: unit
        ref: "index.html?selftest=1#core-14-retry-resets"
        status: pass
    human_judgment: false
  - id: D5
    description: "Shout, chase ring, shake, particles and beeps exist; audio is silent when muted and reduced motion caps animation"
    requirement: CORE-15
    verification:
      - kind: unit
        ref: "index.html?selftest=1#core-15-audio-mute"
        status: pass
      - kind: unit
        ref: "index.html?selftest=1#core-15-reduced-motion"
        status: pass
      - kind: unit
        ref: "index.html?selftest=1#core-loop-complete"
        status: pass
      - kind: automated_ui
        ref: "headless Chrome boot at 390x844 and 1920x1080: 40 PASS, 0 FAIL, no uncaught errors in stderr"
        status: pass
    human_judgment: false
  - id: D6
    description: "The full loop and the juice feel right to play at 390x844 and 1920x1080"
    verification: []
    human_judgment: true
    rationale: "Play feel, shake intensity and audio levels cannot be asserted from a DOM dump; recorded playthrough is Phase 2 QA."

duration: 4min
completed: 2026-12-22
status: complete
---

# Phase 1 Plan 04: Game Loop, Progression & Juice Summary

**Eat a samosa, escape through the unlocked exit, read a six-line score breakdown, and roll into a harder named function: eight functions with a persisted best score, win/lose result screens with copy and retry, and a shout/ring/shake/beep feedback layer that respects reduced motion.**

## Performance

- **Duration:** 4 min
- **Completed:** 2026-12-22
- **Tasks:** 3
- **Files modified:** 1

## Accomplishments
- `samosas` (three jittered spots per function) collected on overlap with an emoji burst, a beep and a `Samosas n/3` HUD; the EXIT door is red/locked at zero samosas (throttled "Eat a samosa first!" toast) and green/open from one.
- `computeScoreBreakdown()` returns base, time bonus, samosas, hearts, no-contact bonus, the negative boundary penalty and their total; `#win-overlay` lists every row plus TOTAL and `NEXT FUNCTION` calls `startFunction(index + 1)`.
- `FUNCTIONS` holds eight authored function names; difficulty (relative count, speed, cone) is derived from the index so function 9 is harder than 8 while reusing the first name.
- `bw.best` persists through the existing try/catch storage wrapper and is written only on improvement; the title and both result screens show it.
- Win and loss overlays share a two-line summary (function/samosas/hearts, then score/best), `COPY RESULT` (clipboard with a selectable textarea fallback) and `RETRY` that resets to function 1, score 0, hearts 3.
- Juice: animated `BETA!` shout on chase start, pulsing chase ring, screen shake on catch and boundary, event emoji particles, and a lazy gesture-gated WebAudio `beep()` engine with `audioStats`.
- `prefers-reduced-motion` is honoured twice: a CSS media query kills nonessential animation, and a JS `reducedMotion` flag caps particles and disables shake/pulse.
- 14 new self-test cases; the full suite is 40 cases, all PASS in headless Chrome at 390×844 and 1920×1080.

## Task Commits

Each task was committed atomically:

1. **Task 1: Samosa -> exit unlocks -> win breakdown -> next function** - `1d1d8d8` (feat)
2. **Task 2: Eight named functions with scaling, persistent best score, result screens** - `c7cc6f2` (feat)
3. **Task 3: Feedback layer: shout, chase ring, shake, particles, WebAudio, reduced motion** - `5d0b6ec` (feat)

**Plan metadata:** docs commit containing this SUMMARY, STATE.md, ROADMAP.md and REQUIREMENTS.md.

## Files Created/Modified
- `index.html` - Added the samosa/exit/scoring loop, function progression and persistence, win/loss result screens, the feedback layer and 14 self-test cases; `resetRun()` now delegates to `startFunction(0)`.

## Decisions Made
- Difficulty is derived from the index rather than stored per function row, so wrapping past the eighth name keeps raising speed and cone instead of dropping back.
- Hearts reset per function: each function is a fresh three-heart attempt, while `runScore` accumulates across the run.
- The boundary penalty is applied inside the breakdown, so the TOTAL row can never disagree with its six components.
- `startFunction(i)` is the single reset path for Play, NEXT and RETRY, which keeps every transition identical.
- The reduced-motion flag is re-read through `applyMotionPreference()` (not cached at boot), so a media-query change and the self-test both take effect.

## Deviations from Plan

### Auto-fixed Issues

**1. [Rule 1 - Bug] Stale title-screen copy claimed the touch buttons were not built**
- **Found during:** Task 2
- **Issue:** The rules list said the three tactic buttons were "arriving in the next build of this file", but 01-03 shipped them.
- **Fix:** Rewrote the mobile line to name DISTRACT, CALL (hold) and NO.
- **Files modified:** index.html
- **Verification:** core-03-rules still passes; text matches the shipped controls.
- **Committed in:** `c7cc6f2` (Task 2 commit)

**2. [Rule 2 - Missing critical behavior] Self-test could leave the real game loop running**
- **Found during:** Task 2 (retry test clicks RETRY, which starts the loop)
- **Issue:** After the suite, a started loop would keep mutating the page during the headless dump.
- **Fix:** The `?selftest=1` boot block now stops the loop and returns to title state after the tests.
- **Files modified:** index.html
- **Verification:** All 40 cases still pass at both viewports with clean stderr.
- **Committed in:** `c7cc6f2` (Task 2 commit)

---

**Total deviations:** 2 auto-fixed (1 bug, 1 missing behavior)
**Impact on plan:** No scope creep; both keep existing behavior honest during verification.

## Issues Encountered
- `gsd_run` / `gsd-tools` is not installed on this machine, so init/state/roadmap/requirements updates were done by hand against the on-disk planning files instead of the SDK verbs.
- Commits were made on `main` on the orchestrator-dispatched working tree, as a sequential executor (same as plans 01-01..01-03).

## User Setup Required

None - no external service configuration required.

## Next Phase Readiness
- All 15 CORE requirements are implemented and demonstrated by PASSing self-test cases; the single file is still offline, dependency-free and self-contained.
- Remaining human check: a recorded full-loop playthrough at 390×844 and 1920×1080 (Phase 2 QA), then deploy, demo video and Devpost copy.

---

## Self-Check: PASSED

- `index.html` exists; this SUMMARY exists; commits `1d1d8d8`, `c7cc6f2`, `5d0b6ec` are ancestors of HEAD.
- `?selftest=1`: 40/40 cases PASS at 390×844 and 1920×1080, no FAIL lines, no uncaught errors; no network APIs, URLs or external assets in the file.
