# BETA, WHEN?

A browser-playable social-stealth arcade game about surviving an Indian family function. You are the cousin everyone wants to grill: dodge relatives' vision cones, redirect the gossip, fake an office call, say NO. once, grab a samosa, and escape before they corner you.

Built for **LARPATHON 2026** (Turn Your Real Problem Into a Playable Game).

**Play now:**
- https://beta-when.vercel.app
- https://ansonboby.github.io/beta-when/

**90-second demo video:** https://ansonboby.github.io/beta-when/media/beta-when-demo.mp4

## The real problem, and how the game solves it

| Real problem | Game element | How you solve it |
| --- | --- | --- |
| Relatives patrol the room and spot you | Vision cones with line-of-sight occlusion | Stay out of the cones, break line of sight behind cover |
| The BETA! meter fills while you are seen | Detection meter + chase | Get out of sight before it fills, or outrun the question |
| Everyone converges on you at once | **DISTRACT** (3 charges) | Drop a gossip line that lures relatives to the stage |
| You need a moment to breathe | **FAKE CALL** (hold) | Relatives ignore you, but the battery drains; at zero the ringtone gives you away |
| Someone won't take no for an answer | **"NO." boundary** (1 per function) | Shockwave shoves and stuns nearby relatives, at a score cost |
| You can't leave empty-handed | Samosas + locked exit | Eat a samosa to unlock the exit |
| It never ends | 8 named functions | Each function is harder; best score persists |

## Controls

| Action | Desktop | Mobile |
| --- | --- | --- |
| Move | WASD / arrow keys | Drag anywhere on the hall |
| DISTRACT | `E` | DISTRACT button |
| FAKE CALL | Hold `Space` | Hold CALL button |
| NO. boundary | `Q` | NO. button |
| Mute | `M` | Sound button |

## How to run

Open `index.html` in a browser. That is the whole game: one file, Canvas 2D, DOM overlays, WebAudio and localStorage. No build step, no packages, no network calls, no AI.

## Devpost

**BETA, WHEN?**

Every Indian family function is already a stealth game: relatives patrol with question-shaped vision cones and the only exit is past aunty's favourite question. BETA, WHEN? turns dodging "beta, when?" into an arcade game where you distract with gossip, fake an office call, say NO., eat a samosa, and escape.
