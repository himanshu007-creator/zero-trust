# Agent Terminal — Product Hunt Launch Kit

Two posters. Three windows (pre-launch / launch day / post-launch). Five surfaces (Medium, LinkedIn, Twitter, Reddit, WhatsApp). One cinematic video.

This kit is **post-ready copy**. Fill the placeholders once, paste, ship.

---

## How to use this kit

1. **Replace placeholders** (find-and-replace across the whole `Marketing/` folder):
   - `{{LAUNCH_DATE}}` → e.g. `Tuesday, May 6` (the human date)
   - `{{LAUNCH_DAY_OFFSET}}` → e.g. `7` for "in 7 days"
   - `{{PH_URL}}` → your Product Hunt page URL
   - `{{REPO_URL}}` → `https://github.com/<org>/agent-terminal`
   - `{{WAITLIST_URL}}` → landing page collecting emails
   - `{{HUNTER_HANDLE}}` → the X handle of your hunter (if you have one)
   - `{{DISCORD_URL}}` → Discord/community invite (optional)
2. **Pick a tagline** (locked at top of this file) and use it consistently everywhere.
3. **Two authors** — `*_v1_dani.md` is for Dani Akash to post; `*_v2_himanshu.md` is for Himanshu. The voices are intentionally different so the two feeds don't read like duplicates.
4. **Stagger** — when both posters publish on the same day, leave a 2-hour gap minimum.
5. **Track upvote velocity** in the first 2 hours on launch day — that window decides the front page.

---

## Locked tagline (≤60 chars — the Product Hunt headline)

> **The terminal built for AI coding agents.** *(43 chars)*

Backup taglines (in case you want to A/B):

1. `Multiple agents. One terminal. Zero config.` *(45)*
2. `Project-scoped terminal for the agent era.` *(43)*
3. `See every agent. Every project. At a glance.` *(46)*

---

## Locked one-liner (the description right under the tagline)

> A mouse-first, project-scoped terminal that detects Claude Code, Codex, and any shell process — and shows their state, model, ports, and git in real time. Open source. MIT. Native. No tmux.

---

## Locked factual anchors (do not deviate from these in any post)

- **What it is:** macOS terminal app, native (Tauri v2 + Rust + xterm.js WebGL).
- **Open source:** MIT.
- **Status:** Early stage, under active development. Honest about that.
- **Differentiators (use these literal phrases):**
  - "Project-scoped tabs that remember every CWD."
  - "MOD system" — a Rust-native plugin layer that detects agents and surfaces their state.
  - "Live status bar updated every 2 seconds" — process, memory, ports, git, model.
  - "Self-healing PTY reconnection" — long agents survive app restart.
  - "OSC 7 + OSC 133 shell integration" — no tmux, no daemon, no config files.
- **Supported agents today:** Claude Code, Codex CLI. *(Gemini CLI / Cursor / Open Code planned — call those "soon," never "supported.")*
- **Brand colors:** `#0e0f10` background, Claude rust `#D97757`, Codex silver, terminal green `#9ece6a`, terminal red `#f7768e`.
- **Brand font:** Geist (matches Linear / Vercel typographic register).

---

## Banned vocabulary (do not use, anywhere)

- `revolutionary`
- `AI-powered` *(say "agent-aware" or "agent-native" instead)*
- `next-gen` / `next-generation`
- `game-changer` / `game-changing`
- `unleash`
- `synergy`
- `seamless` *(unless attached to a specific behavior)*
- `10x faster` *(no benchmark to back it — don't fake numbers)*

---

## Voice cheat-sheet

| | Dani (v1) | Himanshu (v2) |
|---|---|---|
| Posture | Creator. Calm authority. | Contributor. Build-in-public energy. |
| Reference points | OSC 133, Tauri, portable-pty, MOD system | "Mission passed", first-issue link, "POV: …" |
| Sentence rhythm | Short. Declarative. Engineering-grade. | Looser. More punctuation. Occasional slang. |
| Hashtags | None or 1 max | 2–4, casual |
| Emoji | Rare and functional (✨ for `--model`, ✅ for ship) | More expressive but never overused |
| Sign-off | `— Dani` or no sign-off | `— Himanshu` or `— himanshu 🪄` |

When in doubt: Dani sounds like Linear's changelog. Himanshu sounds like a top open-source contributor's Twitter.

---

## Cadence calendar (T = launch day)

### Pre-launch (T-14 → T-1)

| Day | Channel | Author | File |
|---|---|---|---|
| T-14 | Medium | Dani | `pre_launch/medium/medium_post_v1_dani.md` |
| T-12 | Twitter (thread) | Dani | `pre_launch/twitter/twitter_v1_dani.md` |
| T-11 | LinkedIn | Dani | `pre_launch/linkedin/linkedin_v1_dani.md` |
| T-10 | Reddit (r/SideProject) | Dani | `pre_launch/reddit/reddit_v1_dani.md` |
| T-9  | Medium | Himanshu | `pre_launch/medium/medium_post_v2_himanshu.md` |
| T-7  | Twitter (build-log) | Himanshu | `pre_launch/twitter/twitter_v2_himanshu.md` |
| T-6  | LinkedIn (contrarian) | Himanshu | `pre_launch/linkedin/linkedin_v2_himanshu.md` |
| T-5  | Reddit (r/commandline) | Himanshu | `pre_launch/reddit/reddit_v2_himanshu.md` |
| T-3  | WhatsApp status + forwards | Both | `pre_launch/whatsapp/*` |
| T-1  | "Tomorrow" tweet + LI bump | Both | (use launch_day files, post the teaser line at top) |

### Launch day (T-0)

| Time (PT) | Channel | Author | File |
|---|---|---|---|
| 12:01 AM | PH submission goes live | — | (PH UI) |
| 12:05 AM | PH **maker comment** | Dani | (use `launch_day/twitter/twitter_v1_dani.md` — the maker thread is the comment) |
| 12:10 AM | Twitter hero tweet (pinned) | Dani | `launch_day/twitter/twitter_v1_dani.md` |
| 6:00 AM  | LinkedIn launch post | Dani | `launch_day/linkedin/linkedin_v1_dani.md` |
| 7:00 AM  | WhatsApp DMs + status | Dani | `launch_day/whatsapp/whatsapp_v1_dani.md` |
| 8:00 AM  | Reddit r/macapps | Dani | `launch_day/reddit/reddit_v1_dani.md` |
| 9:00 AM  | Twitter RT-quote + DITL thread | Himanshu | `launch_day/twitter/twitter_v2_himanshu.md` |
| 10:00 AM | LinkedIn contributor post | Himanshu | `launch_day/linkedin/linkedin_v2_himanshu.md` |
| 12:00 PM | Reddit r/commandline | Himanshu | `launch_day/reddit/reddit_v2_himanshu.md` |
| Throughout | WhatsApp groups + status | Himanshu | `launch_day/whatsapp/whatsapp_v2_himanshu.md` |

> **Critical:** the *first 2 hours* decide front-page placement. Pre-warm a "circle of 25" who will upvote in the first hour — friends, past colleagues, design-Slack groups. Personal DMs only. No mass blast.

### Post-launch (T+1 → T+30)

| Day | Channel | Author | File |
|---|---|---|---|
| T+1 | Twitter numbers thread | Dani | `post_launch/twitter/twitter_v1_dani.md` |
| T+1 | LinkedIn results post | Dani | `post_launch/linkedin/linkedin_v1_dani.md` |
| T+1 | WhatsApp thank-you | Dani | `post_launch/whatsapp/whatsapp_v1_dani.md` |
| T+2 | Twitter "24h fixes" | Himanshu | `post_launch/twitter/twitter_v2_himanshu.md` |
| T+3 | LinkedIn reflection | Himanshu | `post_launch/linkedin/linkedin_v2_himanshu.md` |
| T+3 | WhatsApp what's-next | Himanshu | `post_launch/whatsapp/whatsapp_v2_himanshu.md` |
| T+5 | Reddit r/programming retro | Dani | `post_launch/reddit/reddit_v1_dani.md` |
| T+7 | Reddit r/SideProject retro | Himanshu | `post_launch/reddit/reddit_v2_himanshu.md` |

---

## Asset cues (record these once, reuse everywhere)

| Asset | Captured from | Used in |
|---|---|---|
| **A1.** Hero screenshot | `docs/assets/screenshot.png` | Medium, LinkedIn, Reddit |
| **A2.** Status-bar GIF (8s, autoplay) | Live capture: agent running + dev server starting + git push | Twitter, LinkedIn, Medium |
| **A3.** Glyph state morph GIF (4s) | `AgentGlyph.tsx` states: Idle → In-progress → Awaiting → Completed | Twitter pre-launch, video |
| **A4.** Project-scoped tabs screenshot | Three named projects, each with multiple tabs | LinkedIn, Reddit |
| **A5.** PTY reconnect demo Loom (30s) | Window close + reopen with running agent | Reddit technical post, video |
| **A6.** Git-monitor refresh Loom (15s) | `git push` → status bar updates the instant the command finishes | Reddit r/commandline, Twitter |
| **A7.** Launch banner (1200×675) | PH thumbnail-style hero | Twitter card, LinkedIn share |
| **A8.** Vertical 9:16 hero clip (15s) | Recut from the 75s hero film | WhatsApp status, Instagram, Reels |

---

## "Circle of 25" template (for launch-day DMs)

Keep this list outside the kit (private). Personalize each DM. Template:

> Hey {{NAME}} — we're going live on Product Hunt today: **Agent Terminal**, the terminal we built for running multiple AI coding agents in parallel.
>
> If it sounds useful, an upvote in the first hour matters more than ten later in the day. Link: {{PH_URL}}
>
> Either way — appreciate you. Genuine feedback or roast is welcome. 🙏

---

## Posting checklist (T-0 morning)

- [ ] PH submission verified live, screenshots loaded.
- [ ] Maker comment scheduled / pasted (`launch_day/twitter/twitter_v1_dani.md` body works as both the comment *and* the Twitter thread).
- [ ] Tagline matches across PH, Twitter pinned tweet, LinkedIn carousel cover, Reddit titles.
- [ ] Pinned tweet pinned.
- [ ] LinkedIn first-comment carries the PH link (LI suppresses links in the body).
- [ ] Reddit posts: separate accounts, no cross-posting same body, each subreddit gets a tailored title (titles are inside each `reddit_*.md`).
- [ ] WhatsApp `whatsapp_v1_dani.md` and `whatsapp_v2_himanshu.md` paragraphs are scheduled to send.
- [ ] Hero film uploaded as native video on every platform (don't link to YouTube — autoplay matters).
- [ ] hunted.space dashboard open for live ranking.
- [ ] Both authors are awake, in DMs, and replying to PH comments within 5 minutes for the first 4 hours.

---

## Frameworks used (citation, for the team to reference)

- **Hook formulas:** Curiosity / Story / Value / Contrarian — `social-content` skill.
- **Headline templates:** `{outcome} without {pain}`, `The {category} for {audience}` — `copywriting` skill.
- **CTA structure:** `[Verb] + [What they get] + [Qualifier]` — `copywriting` skill.
- **Loss-aversion framing:** "Don't ship another sprint without…" — `marketing-psychology` skill.
- **Identity-driven copy:** insider tokens (`OSC 133`, `portable-pty`) as tribal signal — `marketing-psychology` skill.
- **Launch sequence:** ORB channels + 5-phase + PH first-2-hour rule — `launch-strategy` skill.

Source: [skills.sh/coreyhaines31/marketingskills](https://skills.sh/coreyhaines31/marketingskills).

---

## Reference launches benchmarked

- **Krisp** (Voice AI for Meetings) — multi-platform emphasis, social-proof stack.
- **PayPing** — pure problem framing, candid maker tone.
- **Warp 2.0** — "first Agentic Development Environment" category-creation posture.

We mirror Warp's posture but stay open-source / native / mouse-first.
