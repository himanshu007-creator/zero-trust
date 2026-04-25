# Pre-launch Reddit — Dani (r/SideProject + r/opensource)

> **Posting time:** T-10, 8:30 AM PT (best for r/SideProject engagement).
> **Subreddits:** r/SideProject (primary), r/opensource (mirror with adjusted title).
> **Framework:** *Show, don't sell.* Honest tone. Asks for feedback, not upvotes. No PH link in pre-launch posts — just repo and waitlist.
> **Author:** Dani · u/dani_akash_ (or whatever handle)

---

## Title (r/SideProject)

> I built a macOS terminal that detects your AI coding agents and shows their state in a live status bar — open source, MIT, looking for feedback before launch

## Title alternate (r/opensource)

> [Show & Tell] Agent Terminal — a Tauri+Rust terminal with a plugin system that detects Claude Code / Codex and surfaces their state, model, and git context in real time

---

## Body (paste as-is)

Hey r/SideProject,

I've been working on a terminal app for the last few months and we're 10 days out from a Product Hunt launch. I'd love feedback from this community before we ship.

**What it is**

Agent Terminal — a macOS terminal app, native (Tauri v2 + Rust + xterm.js), open source under MIT. It's built around a single thesis: terminals weren't designed for the way we run AI coding agents now (multiple at once, long-running, across multiple projects), and the terminal should *tell us what's going on* without us having to ask.

**What's actually different**

- **Project-scoped tabs** that remember CWDs across launches. No `.tmux.conf`, no config files.
- **MOD system** — a Rust-native plugin layer. Each MOD subscribes to PTY output + shell hook events and emits structured data. Today we ship MODs for: Claude Code detection (extracts `--model`, flags `--dangerously-skip-permissions`), Codex detection (flags `--yolo`), generic shell process tracking (memory aggregated across the subtree, listening TCP ports including grandchildren), git context (branch, ahead/behind, dirty), and CWD tracking via OSC 7.
- **Live status bar** updated every 2s with the above.
- **Self-healing PTY reconnection** — close the window mid-agent-session, reopen, session keeps going. We re-attach to the existing child via cloned master FD if it's still alive, fresh PTY if not.
- **Zero-setup shell integration** — we auto-source two scripts on startup (one for OSC 7, one for OSC 133), wired into zsh via `ZDOTDIR` and bash via `--init-file`. No "paste this into your `.zshrc`" step.

**What it isn't**

- Not a Warp clone — we're local, MIT-licensed, no cloud, no subscription.
- Not a tmux replacement — no remote multiplexing.
- Not an "AI in your terminal" thing — there's no LLM in the binary. We *detect and visualize* the agents you already run.

**Stack**

Tauri v2 backend (Rust, `portable-pty`, `tokio`, `sysinfo`), React 19 + TypeScript + Vite frontend, xterm.js WebGL renderer, Tailwind v4 + shadcn/ui, Bun. About 12 weeks of evenings and weekends.

**The repo:** {{REPO_URL}} — the README is honest about it being early stage.
**Launch ping:** {{WAITLIST_URL}} — we go live on Product Hunt {{LAUNCH_DATE}}.

**What I'm asking for**

- Roast it. The architecture, the feature set, the README, the pitch. We're early enough to change things.
- If you run multiple AI coding agents — what's the *one* status thing you wish your terminal would tell you that this doesn't?
- Issues are welcome: {{REPO_URL}}/issues. The MOD system is built so the next plugin can be a contribution.

Happy to answer questions in the comments. I'll be on for the next several hours.

— Dani

---

## Voice notes

- Reddit doesn't reward marketing language. Every claim is verifiable in the repo.
- The "What it isn't" section is borrowed from the PayPing playbook — candid maker tone earns trust.
- No PH link in the pre-launch post (would feel premature; saves the upvote ask for launch day).
- Don't cross-post the same body verbatim to r/opensource — adjust the first paragraph: "Posting in r/opensource because I'd value review from people who care about plugin architectures and shell-integration idioms."
