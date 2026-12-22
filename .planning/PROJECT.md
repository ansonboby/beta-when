# BETA, WHEN?

## What This Is

A browser-playable social-stealth arcade game about surviving an Indian family function. You are the cousin everyone wants to grill: dodge relatives' vision cones, redirect the gossip with a distraction, fake an office phone call, grab a samosa, and escape out the exit before they corner you.

Built for **LARPATHON 2026 — Turn Your Real Problem Into a Playable Game** (Dec 22, 2026, 11:45 AM–6:00 PM IST).

## Core Value

Every mechanic must map to a real tactic used at a family function. If a feature is not about dodging questions, redirecting attention, faking an excuse, eating, or leaving, it does not ship.

## Real Problem

Every wedding, engagement, housewarming and Diwali party turns into the same obstacle course: aunties and uncles with questions — *"Beta, when?" · "Salary?" · "Sharma's son earns 40 LPA." · "You got fat!"* — and no polite exit. You can't teleport out; you survive by reading the room, redirecting attention, faking a phone call, and timing your escape.

## Requirements

### Validated

(None yet — ship to validate)

### Active

- [ ] Single-file browser game with title/rules screen, playable on desktop and phone
- [ ] Vision cones, line-of-sight cover, BETA! meter, chase, 3-heart catches
- [ ] Three tactics: DISTRACT, FAKE CALL with battery/ringtone risk, "NO." boundary shove
- [ ] Samosas (must eat at least one before the exit opens), exit, 8 functions, best score
- [ ] Share-result copy, instant retry, mute persistence
- [ ] Public repo, live URL, README mechanics table, 90s demo video, Devpost copy

### Out of Scope

- Accounts, backend, leaderboards, multiplayer — nothing that needs a server for a 6-hour hackathon arcade game
- AI-generated dialogue or NPCs — the brief asks for the player's real tactics, not a chatbot's; also avoids keys and latency
- Build tooling / framework — one `index.html` loads anywhere, including GitHub Pages and Vercel
- Procedural levels beyond the named functions — difficulty scales by count, speed, and cone length

## Context

- The official brief explicitly lists "awkward family small talk" as an example real problem.
- The game is rebuilt from scratch on Dec 22, 2026 (after 12:22 IST) after an earlier attempt was scrapped; fresh repo required (created after 11:45 AM IST).
- Playful, memeable tone: *"Beta, when?"*, *"Sharma's son got a promotion!"*, fake office call.
- Deadline: 6:00 PM IST. 90s demo video + Devpost + public repo are part of submission.

## Constraints

- **Tech stack**: One `index.html` — Canvas 2D, DOM overlays, WebAudio, localStorage. No build step, no packages, no network calls.
- **Compatibility**: Chrome/Safari mobile (390×844) and desktop (1920×1080); keyboard + touch/pointer.
- **Timeline**: Ship playable core fast, then verify, deploy, record video.
- **No AI**: Tone and tactics are authored, not generated.

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Rebuild after deleting earlier attempt | Earlier build was accidental and under-planned; user asked for fresh GSD plan | — Pending |
| Single `index.html` | Zero-dependency static hosting works everywhere and fits the deadline | — Pending |
| Require ≥1 samosa before exit | Makes the function an objective, not just a run to the corner | — Pending |
| Add "NO." boundary tactic | Distinct third verb: setting a boundary has a social cost (score) and limited use | — Pending |
| Three relative archetypes (Aunty, Uncle, Cousin) | Same state machine, different cone/speed tells — depth without a rewrite | — Pending |

---
*Last updated: 2026-12-22 after GSD new-project reset*
