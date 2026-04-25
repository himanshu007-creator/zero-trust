# Agent Terminal — Hero Film Script
**Working title:** *"At a glance"*
**Runtime:** 75s hero · 30s social cut · 9:16 vertical recut points marked
**Format:** 4K · 24fps · ProRes 422 master, H.265 web masters
**Audience:** developers running AI coding agents (Claude Code, Codex), GenZ-relatable rhythm, cinematic posture
**Tonal references:** Linear launch films · Arc Browser launches · Apple "Shot on iPhone" rhythm · Casey Neistat-grade pacing edits
**Brand frame:** OLED-noir base (`#0e0f10`), Claude-rust accent (`#D97757`), Codex silver, terminal-green flashes (`#9ece6a`), terminal-red sparingly (`#f7768e`). Geist sans for all on-screen typography.

---

## Logline (one sentence)

> A developer drowning in 9 terminal tabs and 4 AI agents finds a terminal that finally *sees* what they're doing — and the chaos becomes calm without anything actually slowing down.

## Theme (the one feeling we want)

The film is about *legibility*. Not "fast." Not "powerful." Legible. The viewer should leave thinking: *I want to be able to see what every part of my work is doing, at a glance.*

## What the viewer should be able to repeat after watching

- "It's a terminal that knows what your AI agents are doing."
- "Open source."
- "It's beautiful."

That's it. Three things. Don't fight the brain for more.

---

## The 75-second hero film

### ACT I — The chaos (0:00 → 0:15)

**Beat:** *"I have 9 tabs open and I've lost the thread."*

#### Scene 1 · 0:00 → 0:03 · Cold open

- **Shot:** Slow push-in on a developer's face in a darkened room, OLED reflections on glasses. Eyes flicking between screens. We never show the screen yet.
- **Camera:** 50mm-equivalent, shallow depth, push-in 0.3 seconds before the shot ends.
- **Lighting:** key light is the unseen monitor — cool blue-cyan with a flicker of warm rust. *The monitor is the only light source.*
- **Sound:** A single low tone (110 Hz pad). One distant terminal-bell SFX. No music yet.
- **On-screen text:** none.
- **Rationale:** The viewer leans in because the face is doing the work the screen would normally do.

#### Scene 2 · 0:03 → 0:08 · The chaos reveal

- **Shot:** Reverse cut. The screen. Whip-tilt up to reveal **9 disorganized terminal tabs** in iTerm/Terminal.app — overlapping windows, blinking prompts, a stuck spinner. Quick rapid micro-cuts (8 cuts in 5 seconds) showing:
  - a Claude Code session waiting on input ("Apply this change? (y/n)")
  - a `bun run dev` log scrolling without the dev knowing the port
  - a `git status` output revealing 12 unstaged files
  - a Codex prompt mid-thought
  - a window with a forgotten `pwd` showing somewhere weird
  - a tab where the agent crashed half an hour ago
  - a build job that finished but no one noticed
  - a `git push` whose status the dev doesn't know
  - a Claude Code session 14 minutes into "thinking" with no indicator
- **Camera:** locked-off screen captures, hard cuts.
- **Sound:** layered terminal-bells, keystroke clatter, building synth-pulse at 90 BPM. Pad rises.
- **On-screen text overlay (kinetic, Geist Bold, white, 8% screen height):**
  - 0:04 — `tab 1: ?`
  - 0:05 — `tab 4: ?`
  - 0:06 — `tab 7: ?`
  - 0:07 — `tab 9: ?`
  - 0:08 — `?`
  *The "?" is the key motif. Save it; we'll callback.*
- **Rationale:** GenZ-relatable beat — "POV: you have 30 tabs open and no idea." Slight comedic exaggeration for tribal recognition.

#### Scene 3 · 0:08 → 0:12 · The breaking point

- **Shot:** Wide of the dev now visibly defeated. Hand over face. Background out of focus.
- **Camera:** locked, slight handheld breath. Pull back ~10cm during the shot.
- **Sound:** the synth-pulse drops out, leaving silence + one slow exhale of the dev (foley).
- **On-screen text:** none.
- **Rationale:** Negative space. Viewers feel it.

#### Scene 4 · 0:12 → 0:15 · The bridge

- **Shot:** Match-cut from the dev's eye to the icon of Agent Terminal in the macOS dock as the cursor approaches it.
- **Camera:** macro-feel, OLED dock chrome.
- **Sound:** the cursor click (UI SFX, processed). Pad reintroduces, lower, warmer.
- **On-screen text:** none yet.

---

### ACT II — The reveal (0:15 → 0:50)

**Beat:** *"Oh. The terminal can just… tell me."*

#### Scene 5 · 0:15 → 0:20 · App opens

- **Shot:** Native macOS `tauri.window().show()` animation. Window expands from dock into focus. Title bar reads `Agent Terminal`.
- **Camera:** locked, full screen capture, 4K.
- **VFX cue (matches in-app):** the `pulse-ring` animation (`src/index.css` keyframe `pulse-ring`, 1.6s) lights briefly around the active tab as if the app is taking inventory. This is **already in the product** — capture it as a clean plate.
- **Sound:** soft synth pad warms; *bzzt* — a single subtle UI-confirm SFX.
- **On-screen text:** none.

#### Scene 6 · 0:20 → 0:28 · Project-scoped tabs reveal

- **Shot:** The sidebar lights up. Tabs are clearly grouped under named projects (e.g. `agent-terminal`, `client-x`, `personal`). Each project group expands gently.
- **Camera:** slow dolly across the sidebar (synthetic — accomplished by zooming into a high-res capture and panning).
- **VFX cue:** Geist-typeset project names appear with a 220ms easing transition (matches the in-app `transition: filter, transform 220ms` in `src/index.css`).
- **Sound:** crystalline arpeggio, 4 notes mapped to 4 project labels appearing.
- **On-screen text overlay (under the sidebar, lower-third):**
  - **`Tabs that remember every project.`**
  - Geist Light, 7% screen height, white at 92% opacity.
- **9:16 vertical recut point:** this scene is the strongest 9:16 cut frame. Crop centered on the sidebar.

#### Scene 7 · 0:28 → 0:36 · Status bar comes alive

- **Shot:** Push in to the bottom status bar.
- **VFX cue (matches in-app, capture from real session):**
  - Left side glyphs typeset *active agents · active tasks · failed*.
  - Right side updates in real time: `pid 14322` · memory `412 MB` · `:3000` · `main +2/-0` · `✨ claude-sonnet-4-6`.
  - A `git push` happens off-screen and the `+2/-0` snaps to `+0/-0` *instantly*. (Captured live; this is the GitMonitorMod refresh on OSC 133;D.)
- **Camera:** macro-style, 90mm-equivalent, sharp focus on the status bar.
- **Sound:** each metric as it appears triggers a soft pluck (5 notes total, ascending).
- **On-screen text overlay:**
  - **`A status bar that tells the truth.`**
  - Underneath, smaller: `process · memory · ports · git · model · every 2s`.
- **Rationale:** This is the single best feature shot in the whole film. Hold it.

#### Scene 8 · 0:36 → 0:42 · Agent glyphs morph

- **Shot:** Cut to the tab bar. A specific tab has a Claude Code glyph (Anthropic sunburst, color `#D97757`).
- **VFX cue (matches in-app exactly — `AgentGlyph.tsx` lines 49–276):**
  - State 1: Idle → dim, desaturated.
  - State 2: In-progress → full opacity + pulsing rust ring at 1.6s loop.
  - State 3: Awaiting → ring stops; amber chat-bubble breathes (1.8s, `agent-breathe` keyframe) at the top-right corner.
  - State 4: Completed → green check badge fades in at the bottom-right.
- **Camera:** locked, very slow Ken-Burns push (3% over 6s) — gives the still glyph cinematic motion without distracting from the state animation.
- **Sound:** four soft tones, mapped to the four states.
- **On-screen text overlay:**
  - **`See every agent. At a glance.`**
- **Rationale:** This is the spec-style "art" shot of the film. It is also a real screen capture from the product, not a render. Shot on iPhone-style truth.

#### Scene 9 · 0:42 → 0:50 · The "callback"

- **Shot:** Quick montage. Each "?" from Act I returns — but each is now *answered* by the real status bar / glyph data.
  - 0:42 — `tab 1: ?` overlays the glyph showing **completed ✓**.
  - 0:43 — `tab 4: ?` overlays a tab showing **port :3000 bound**.
  - 0:44 — `tab 7: ?` overlays a tab showing **`+0/-0` — pushed**.
  - 0:45 — `tab 9: ?` overlays **claude-sonnet-4-6 ✨ thinking**.
  - 0:46 → 0:50 — all four "?" symbols simultaneously dissolve into typeset answers across the screen, choreographed.
- **Camera:** synthetic, kinetic typography composition. Use After Effects + the actual screen captures as plates.
- **Sound:** the synth-pulse from Act I returns — but resolved into a major chord. Tension → release.
- **Rationale:** The viewer's brain closes the loop. *This* is the moment of category creation.

---

### ACT III — The calm (0:50 → 1:15)

**Beat:** *"The chaos is gone. Nothing slowed down. The dev is happy."*

#### Scene 10 · 0:50 → 0:58 · The restart moment (self-healing PTY)

- **Shot:** The dev accidentally hits `⌘W` (the wrong shortcut). The window closes. Beat of dread.
- **Cut to:** The dev re-opens the app. Every tab restores. The Claude Code session in tab 1 is *still running* — its turn-state is mid-progress.
- **VFX cue (matches in-app):** a small `pty:reconnected` banner slides in from the top-right with a quiet 220ms ease, then dismisses on its own.
- **Camera:** locked.
- **Sound:** held breath, the click of the close, a beat of silence, the `pty:reconnected` chime — the same low pad releases another major-chord note.
- **On-screen text:**
  - **`Sessions that survive what your hand does.`**
- **Rationale:** GenZ-relatable: "POV: I cmd-W'd by accident at 3am." Lands every time.

#### Scene 11 · 0:58 → 1:05 · The dev's posture changes

- **Shot:** Back on the dev's face. Same lighting setup as Scene 1 — but now the eyes are still. They blink at the screen, lean back. A small smile.
- **Camera:** 50mm, push-in matching Scene 1.
- **Sound:** pad alone. Single soft chord.
- **On-screen text:** none.
- **Rationale:** Mirror-shot resolves the opening. Same composition, different feeling.

#### Scene 12 · 1:05 → 1:12 · The product mark

- **Shot:** Black frame. Type-on of the wordmark.
- **VFX cue:** Geist Bold, 10% screen height. Centered. The "A" of "Agent Terminal" inherits a tiny glyph mark (the same Claude-rust pulse from Scene 8) for a fraction of a second.
- **Sound:** pad resolves. One terminal-bell SFX, processed long-tail, soft.
- **On-screen text:**
  - **`Agent Terminal`**
  - Below: **`The terminal built for AI coding agents.`** (Geist Light, 4% screen height, 70% opacity)

#### Scene 13 · 1:12 → 1:15 · End-card

- **Shot:** Wordmark holds. URL types on under it.
- **On-screen text:**
  - **`{{REPO_URL}}`** *(Geist Mono, 3% screen height)*
  - **`Open source · MIT · macOS`**
  - **`Live on Product Hunt {{LAUNCH_DATE}}`**
- **Sound:** silence + the lingering long-tail of the bell.

---

## The 30-second social cut

Compress to:

| Time | Use scene | Note |
|---|---|---|
| 0:00 → 0:04 | Scene 2 (chaos reveal) abridged | 4 micro-cuts, not 8 |
| 0:04 → 0:06 | Scene 3 (the exhale) | Hold 2 seconds |
| 0:06 → 0:09 | Scene 5 (app opens) | Cleaner cut |
| 0:09 → 0:14 | Scene 7 (status bar comes alive) | The hero shot |
| 0:14 → 0:18 | Scene 8 (glyph state morph) | Highlight reel |
| 0:18 → 0:22 | Scene 9 ("?"-answer callback) abridged | 2 callbacks instead of 4 |
| 0:22 → 0:26 | Scene 10 (PTY reconnect) | Quick |
| 0:26 → 0:30 | Scene 12 + 13 (mark + URL) | Same |

**Cut to use on:** Twitter native, LinkedIn native, PH thumbnail loop (loop seamlessly), Instagram feed.

---

## 9:16 vertical recut points (for WhatsApp Status, Reels, Shorts, TikTok)

Three seamless 15-second vertical cuts can be recut from this film:

1. **0:20 → 0:35** — *Project-scoped tabs* — best for "look how organized this is" social cut.
2. **0:36 → 0:50** — *Glyphs + status-bar callback* — best for "the terminal that *sees*" social cut.
3. **0:50 → 1:05** — *Self-healing reconnect + dev's smile* — best for the relatable cut.

For 9:16: crop centered, with the active UI element on the upper-third (so captions don't overlap).

---

## Sound design — total spec

### Music

- **Composer brief:** Cinematic synth-pulse score with arpeggiated overlay. References: Hans Zimmer for *Interstellar*'s quietest moments, the slow-build of OPN's *Uncut Gems*, the resolution warmth of Brian Eno's *Music for Airports*.
- **Tempo:** 90 BPM. Rises in Act I (90→104), drops to silence at the breaking-point, returns at 84 BPM (slower, calmer) in Acts II and III.
- **Key:** D minor → resolves to D major in the callback at 0:46.
- **No vocal samples.** Music is supportive, never the lead.

### SFX library

- **Terminal bell** — sample the actual macOS Terminal.app bell, EQ-trimmed. Used 4 times: 0:04, 0:05, 0:13, 1:13.
- **Keystroke clatter** — clean mechanical-keyboard recording, layered subtle in Act I only.
- **UI confirm** — synthesized pluck at C5, 80ms tail. Used at 0:18, 0:30, 0:38, 0:53.
- **`pty:reconnected` chime** — same UI confirm, doubled, with a major-third overlay. Used once at 0:54.
- **Long-tail bell** — sample of the terminal bell processed with reverb (RV7 plate, 4s tail). Used at 1:12.

### Voiceover

**None.** This film is dialogue-free. The on-screen typography and the screen-capture itself carry the message. Adding VO would soften the "show, don't tell" register that the brand requires.

(If a 60s "founder cut" is requested *additionally*, Dani's narration over Acts II + III in his actual voice — calm, paced, no enthusiasm performance. Lines TBD; not in this script.)

---

## VFX cues that mirror in-app animations

The following VFX in the film are not CGI fakery — they are *captured directly from the product*. The marketing team should record clean plates from a real running build. This makes the film feel like the product, not "ad about the product."

| Film moment | In-app animation | Source |
|---|---|---|
| Scene 5 — pulse-ring around active tab | `pulse-ring` keyframe (1.6s loop) | `src/index.css` |
| Scene 6 — sidebar typography fade | `transition: filter, transform 220ms` | `src/index.css` |
| Scene 7 — status-bar live update | The MOD system emitting at the 2s tick | `src-tauri/src/mod_engine/mods/shell_process.rs` |
| Scene 7 — git refresh on push | OSC 133;D handler in `GitMonitorMod` | `src-tauri/src/mod_engine/mods/git_monitor.rs` |
| Scene 8 — glyph state morph | `AgentGlyph.tsx` state transitions (idle/in-progress/awaiting/completed) + `agent-breathe` (1.8s) keyframe | `src/components/AgentGlyph.tsx`, `src/index.css` |
| Scene 10 — `pty:reconnected` banner | Real `pty_manager.rs` emission on reattach | `src-tauri/src/pty_manager.rs` |

Capturing these as 4K screen recordings *of the actual product* (not After Effects mocks) is the single most important production decision. The brand becomes the film.

---

## Color grading

- **Base LUT:** Custom — push blacks to a dim warm coal (`#0e0f10`-equivalent), preserve OLED highlights, very subtle teal-shift in shadows.
- **Skin tones:** preserve neutrality — slightly warm. The dev should look human, not Instagram-filtered.
- **Screen captures:** *do not regrade*. Capture them already-correct from a calibrated display and composite onto graded backdrop. The color-truth of the product is the brand.

---

## Title cards / typography

| Where | Text | Font | Size | Color | Rationale |
|---|---|---|---|---|---|
| 0:24 | `Tabs that remember every project.` | Geist Light | 7% | `#FFFFFF` 92% | Concise, declarative |
| 0:30 | `A status bar that tells the truth.` | Geist Light | 7% | `#FFFFFF` 92% | Honest brag |
| 0:32 | `process · memory · ports · git · model · every 2s` | Geist Mono | 4% | `#FFFFFF` 60% | Insider tokens |
| 0:40 | `See every agent. At a glance.` | Geist Bold | 8% | `#FFFFFF` | The thesis line |
| 0:55 | `Sessions that survive what your hand does.` | Geist Light | 6% | `#FFFFFF` 92% | Relatable |
| 1:08 | `Agent Terminal` | Geist Bold | 10% | `#FFFFFF` | The mark |
| 1:09 | `The terminal built for AI coding agents.` | Geist Light | 4% | `#FFFFFF` 70% | Locked tagline |
| 1:13 | `{{REPO_URL}}` + `Open source · MIT · macOS` + `Live on Product Hunt {{LAUNCH_DATE}}` | Geist Mono | 3% | `#FFFFFF` | URL + meta |

---

## GenZ-relatable beats (deliberate, sparse)

The film is cinematic, not memey. But three intentional beats land for the GenZ-coded developer audience without breaking the tone:

1. **Scene 2's "9 tabs no idea what's happening"** — tribal-recognition humor; the viewer laughs because they live this.
2. **Scene 10's accidental `⌘W`** — *POV: 3am, you closed the wrong window* — the entire developer-on-Twitter audience knows this exact feeling.
3. **Scene 11's small smile** — the resolution-beat. No words. The film *trusts* the GenZ audience to get the emotional pivot without having it announced.

That's three beats in 75 seconds. Restraint is the point. Award-target films don't beg.

---

## Award-target references (for the film team)

- **Linear's launch films** — pacing, typography, restraint.
- **Arc Browser launches** — sense of category creation.
- **Apple's "Shot on iPhone" series** — color, truth, no-filter posture.
- **Casey Neistat-grade cut speed in Act I** — for the chaos beat.
- **The Linear "Cycles" film** — for the "look how organized this is" sidebar shot.
- **Notion's "Make it yours" film** — for the resolution beat at the end.

If we hit the rhythm of these references, the film will be considered for: Awwwards SOTD, Communication Arts Interactive, FWA, Webby Best Product Video, Brand New's daily showcase. Not because we're chasing awards — because the audience that watches award-winning brand films is also the audience that runs Claude Code.

---

## Production deliverables checklist

- [ ] **Hero film master** — 75s, ProRes 422 4K, 24fps, with stems (music + SFX + dialogue separate).
- [ ] **Social cut master** — 30s, ProRes 422 4K + H.265 web masters at 1080p.
- [ ] **9:16 vertical recuts** — three 15s cuts, ProRes + H.265.
- [ ] **6s pre-roll loop** — seamless loop using Scene 7 (status bar comes alive). For PH thumbnail.
- [ ] **Still-frame poster** — frame at 0:34 (the status-bar hero shot), exported at 4K.
- [ ] **End-card still** — frame at 1:13, exported at 4K.
- [ ] **Captions / SRT** — for accessibility on every cut.
- [ ] **No-watermark master + mid-watermark master** — for distribution flexibility.
- [ ] **Audio-bed only master** — for site embed (autoplay-muted) and PH thumbnail.

---

## Production budget notes (informational, not binding)

This script is intentionally producible at a wide cost band:
- **Indie ($5-10k):** capture every screen plate yourself, hire one director-of-photography for a half-day shoot for the dev-face B-roll, license the music, edit in-house with After Effects + Resolve. The script is designed to make this viable.
- **Mid ($25-50k):** retain a small studio for edit + sound design + grading. Custom score from an indie composer. One day of B-roll.
- **High ($75-150k):** full cinematic studio production. Custom-composed score. Multiple variants.

The script delivers the same emotional outcome at every band. Don't let "we don't have $100k" stop the shoot.

---

## What we explicitly do *not* do in the film

- No talking-head founder interview.
- No "1, 2, 3, 4" on-screen feature numbering.
- No "trusted by Y customers" social-proof slide.
- No competitor name-drops.
- No subscription pricing card.
- No "AI-powered ✨" anywhere.
- No "revolutionary" word, sign, gesture, or implication.

---

## Sign-off

*The film is the product. The product is the film. If those two are saying the same thing, we will have made something that is hard to ignore.*

— Drafted as part of the launch kit for **Agent Terminal**.
