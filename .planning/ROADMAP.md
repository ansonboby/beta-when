# Roadmap: BETA, WHEN?

## Overview

One focused milestone: ship a complete, playable family-function stealth game and its hackathon submission. Phase 1 builds and verifies the single-file game; Phase 2 deploys it to a public repo/URL, runs visual QA, and produces the 90-second demo video plus Devpost copy. Deadline: 6:00 PM IST, Dec 22 2026.

## Phases

- [ ] **Phase 1: The Function** - Build the complete BETA, WHEN? stealth arcade loop in one `index.html` and verify it in a browser.
- [ ] **Phase 2: Escape & Submit** - Publish repo + live URL, run QA, record the 90s demo video, write README + Devpost copy.

## Phase Details

### Phase 1: The Function
**Goal**: A judge can open one `index.html` on phone or desktop, read the rules, and play a complete function loop: dodge cones, distract, fake call, use a boundary, eat a samosa, escape, and start the next function.
**Depends on**: Nothing (first phase)
**Requirements**: CORE-01, CORE-02, CORE-03, CORE-04, CORE-05, CORE-06, CORE-07, CORE-08, CORE-09, CORE-10, CORE-11, CORE-12, CORE-13, CORE-14, CORE-15
**Success Criteria** (what must be TRUE):
  1. The game boots from a local `index.html` with a title screen and zero console errors.
  2. A player can be detected (BETA! meter + BETA! shout), chased by a relative with a question, caught, and respawned; three catches produces the loss screen.
  3. DISTRACT visibly lures all relatives to the stage, FAKE CALL makes relatives ignore the player while battery drains, and "NO." shoves nearby relatives with a score penalty.
  4. The exit stays locked until at least one samosa is collected; escaping shows the win breakdown and advances to Function 2 with more relatives.
  5. Desktop keyboard and mobile touch controls both complete the loop; layout fits 390×844 and 1920×1080.
**Plans**: 4/4 plans executed

Plans:
**Wave 1**
- [x] 01-01-PLAN.md — Single-file shell: title/rules, canvas loop, movement + collision, mute, self-test harness

**Wave 2** *(blocked on Wave 1 completion)*
- [x] 01-02-PLAN.md — Relatives: three archetypes, vision cones + LOS, BETA! detection, chase, hearts, respawn, loss

**Wave 3** *(blocked on Wave 2 completion)*
- [x] 01-03-PLAN.md — Tactics: DISTRACT, FAKE CALL with battery/ringtone, "NO." boundary, touch buttons

**Wave 4** *(blocked on Wave 3 completion)*
- [x] 01-04-PLAN.md — Loop completion: samosas + exit gate, score breakdown, 8 functions, best score, result screens, juice

### Phase 2: Escape & Submit
**Goal**: The game is publicly playable from a fresh GitHub repo and both hosting URLs, verified visually, and packaged with a 90-second demo video and submission copy.
**Depends on**: Phase 1
**Requirements**: SHIP-01, SHIP-02, SHIP-03, SHIP-04
**Success Criteria** (what must be TRUE):
  1. Public repo created after 11:45 AM IST Dec 22 2026 contains `index.html`, README with mechanics table, and deploy config.
  2. Both GitHub Pages and Vercel URLs return the game (HTTP 200) with no login gate and no deployment-protection redirect.
  3. Visual QA screenshots at 390×844 and 1920×1080 show title, gameplay, detection, win/lose without clipped controls.
  4. A ≤90-second 1080p demo video is produced and hosted, with voiceover + caption cards showing problem and mechanics.
  5. Devpost title + two sentences and README publish link are written.
**Plans**: 1 plan

Plans:
- [ ] 02-01: Deploy, QA, record/publish the 90s video, and finalize submission copy.
