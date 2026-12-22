# Requirements: BETA, WHEN?

**Defined:** 2026-12-22
**Core Value:** Every mechanic maps to a real tactic for surviving family-function small talk.

## v1 Requirements

### Game shell & controls

- [x] **CORE-01**: Game loads from a single `index.html` with no network requests, shows a title overlay with rules + Play button + best score, and renders without console errors.
- [x] **CORE-02**: Player moves with WASD/arrows on desktop and pointer drag (touch) on mobile; solid furniture, stage, buffet and relatives block movement and keep the player in bounds.
- [x] **CORE-03**: Mute button (persisted in localStorage) and a title/rules screen that explains all controls (keyboard and touch).

### Relatives & stealth

- [x] **CORE-04**: Hall contains patrolling relatives with visible vision cones; cones are blocked by solid cover (line-of-sight check).
- [x] **CORE-05**: Standing in a cone fills a BETA! detection meter; at full, the spotting relative chases the player with a question bubble.
- [x] **CORE-06**: Contact with a chasing relative costs one of three hearts, shows a "CAUGHT!" flash naming the relative + question, and respawns the player; losing all three ends the run with a loss screen and instant retry.
- [x] **CORE-07**: Three relative archetypes have distinct tells: Aunty (medium cone/speed), Uncle (long wide cone/slow), Cousin (short narrow cone/fast).

### Tactics

- [x] **CORE-08**: DISTRACT: 3 charges per function; pressing E / tapping the button announces "Sharma's son got a promotion!" and lures every non-chasing relative toward the stage hotspot for ~2.5s, clearing detection.
- [x] **CORE-09**: FAKE CALL: hold Space / the button to enter "ON CALL"; relatives ignore the player while it is held, movement slows, battery drains (~4s) and recharges when released. If battery hits zero while still held, a ringtone alerts the nearest relative into a chase.
- [x] **CORE-10**: "NO." BOUNDARY: one charge per function; pressing Q / tapping the button emits a shockwave that pushes every relative within radius away and stuns them briefly; it deducts a score penalty.

### Goal, progression & feedback

- [x] **CORE-11**: Samosas (3 per function): walking over one collects it with feedback; the EXIT stays locked until at least one samosa is eaten, with an on-screen message when reached too early.
- [x] **CORE-12**: Reaching the unlocked EXIT completes the function, shows a score breakdown (base, time, samosas, hearts, no-contact bonus, boundary penalty), and advances to the next function with more/faster relatives and longer cones.
- [x] **CORE-13**: 8 named functions cycle and then continue with increasing difficulty; best total score persists in localStorage.
- [x] **CORE-14**: Win and lose screens include a two-line result summary, COPY RESULT button (clipboard + fallback), and instant RETRY button.
- [x] **CORE-15**: Visual and audio feedback: animated detection shout, chase ring, screen shake, emoji burst particles, WebAudio beeps (muteable); reduced-motion preference disables nonessential CSS animation.

### Submission

- [ ] **SHIP-01**: Fresh public GitHub repo (created after 11:45 AM IST, Dec 22 2026) with README (problem → mechanics table, controls, play link) and the game.
- [ ] **SHIP-02**: Public playable URL verified to return the game (HTTP 200, no login gate) on both GitHub Pages and Vercel.
- [ ] **SHIP-03**: QA pass at 390×844 and 1920×1080: screenshots of title, gameplay, detection, win/lose; full loop verified via automated browser script.
- [ ] **SHIP-04**: 90-second demo video showing the real problem and mechanics, plus Devpost title and two-sentence description.

## v2 Requirements (not in this milestone)

- Additional functions with unique layouts/obstacles.
- More relative types and combo/chain distract scoring.

## Out of Scope

| Feature | Reason |
|---------|--------|
| Online leaderboard | Needs a backend; localStorage best score is enough |
| AI dialogue generation | Not required; authored meme lines are faster and fit the brief |
| Build step / npm dependencies | Single HTML file is the most portable demo |
| Accounts/login | Zero friction for judges |

## Traceability

| Requirement | Phase | Status |
|-------------|-------|--------|
| CORE-01..03 | Phase 1 | Complete (01-01) |
| CORE-04..07 | Phase 1 | Complete (01-02) |
| CORE-08..10 | Phase 1 | Complete (01-03) |
| CORE-11..15 | Phase 1 | Complete (01-04) |
| SHIP-01..04 | Phase 2 | Pending |

**Coverage:**
- v1 requirements: 19 total (15 CORE + 4 SHIP)
- Mapped to phases: 19
- Unmapped: 0

---
*Requirements defined: 2026-12-22*
