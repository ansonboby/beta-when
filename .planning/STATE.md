---
gsd_state_version: "1.0"
current_phase: 1
current_phase_name: The Function
status: ready_to_plan
last_updated: "2026-12-22T12:46:00+05:30"
progress:
  total_phases: 2
  completed_phases: 0
  total_plans: 2
  completed_plans: 0
  percent: 0
---

# Project State

## Project Reference

See: `.planning/PROJECT.md` (updated 2026-12-22)

**Core value:** Every mechanic maps to a real tactic for surviving family-function small talk.
**Current focus:** Phase 1 — The Function

## Current Position

Phase: 1 of 2 (The Function)
Plan: 1 draft plan exists (`phases/01-the-function/01-01-PLAN.md`), not executed
Status: Ready for plan review — **no game code has been written**
Last activity: 2026-12-22 12:45 IST — fresh folder + fresh public repo created from planning docs only; earlier uncommitted build discarded at user's request

Progress: [░░░░░░░░░░] 0%

## Handoff (for the main agent)

- **Planning only so far.** There is no `index.html`, app code, or deployment in this repo yet.
- Read first: `PROJECT.md`, `REQUIREMENTS.md`, `ROADMAP.md`, `phases/01-the-function/01-CONTEXT.md`, `phases/01-the-function/01-01-PLAN.md`.
- **Do not write code until the user has reviewed and approved the plan.** The user's workflow is: plan → their go-ahead → build.
- Phase 1 is locked to `CORE-01..CORE-15`: one self-contained `index.html` (Canvas 2D, DOM overlays, WebAudio, localStorage; no build step, no dependencies, no network calls, no AI), verified in a real browser at 390×844 and 1920×1080.
- Then Phase 2 (`SHIP-01..SHIP-04`): GitHub Pages/Vercel deploy, visual QA screenshots, 90-second demo video, README mechanics table + Devpost two sentences.
- Hard deadline: **6:00 PM IST on Dec 22, 2026** (video, public repo, playable link, Devpost copy are all required).
- Previous attempt was discarded because it was built before the plan was approved; do not resurrect it.
- Repo was created after 11:45 AM IST on Dec 22, 2026, so it satisfies the hackathon's fresh-repo rule.

## Accumulated Context

### Decisions

- Single `index.html`, no dependencies, no AI.
- Three tactics: DISTRACT (3 charges, gossip line lures non-chasing relatives to the stage for ~2.6s), FAKE CALL (hold; relatives ignore you, slower movement, 4s battery, ringtone gives you away at zero), "NO." boundary (1 charge, shove + stun nearby relatives, −150 pts).
- Exit stays locked until at least one samosa is eaten; three samosas per function.
- Three relative archetypes (Aunty / Uncle / Cousin) share one state machine with distinct cone range, FOV, and speed.
- 8 named functions then repeat with scaling relative count/speed/cone length; best score in localStorage.
- Tone: playful, memeable Indian family function; every mechanic mirrors a real tactic.

### Pending Todos

- User reviews Phase 1 plan and gives explicit go-ahead.
- Main agent executes Phase 1 after approval, then Phase 2.

### Blockers/Concerns

- Hard deadline 6:00 PM IST; demo video and Devpost must not be left to the last 30 minutes.
