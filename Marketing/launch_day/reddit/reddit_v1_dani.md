# Launch-day Reddit — Dani (r/macapps + r/SideProject)

> **Posting time:** T-0, 8:00 AM PT (first wave; r/macapps morning audience).
> **Subreddits:** r/macapps (primary), r/SideProject (T-0 + 4h).
> **Framework:** Genuine launch announcement, low-pressure ask, lead with the visual. Each subreddit gets a tailored title — no copy-paste-across-subreddits.
> **Author:** Dani · u/dani_akash_

---

## Title (r/macapps)

> [Launch] Agent Terminal — open-source macOS terminal that detects Claude Code / Codex and shows their state, model, ports, and git context live in the status bar (Tauri + Rust, MIT)

## Title (r/SideProject)

> Today we shipped Agent Terminal on Product Hunt — open-source terminal built for running multiple AI coding agents at once. 12 weeks of evenings + weekends.

---

## Body (paste; works for both subreddits)

We're live on Product Hunt today: {{PH_URL}}

**What it is**

Agent Terminal — a macOS terminal app, native (Tauri v2 + Rust + xterm.js WebGL), open source under MIT.

**The 30-second pitch**

Built for the way developers actually work with AI coding agents now: multiple sessions, multiple projects, all running simultaneously and all needing context at a glance. The terminal detects Claude Code and Codex, surfaces their model and danger flags, shows live process metrics + listening ports + git ahead/behind in a status bar that updates every 2 seconds, and survives an app restart with the agent session still running.

**Five things it does that other terminals don't**

1. Project-scoped tabs that remember CWDs across launches.
2. Auto-detects Claude Code / Codex; shows `--model` flag in the status bar; flags `--dangerously-skip-permissions` / `--yolo` mode with a danger badge so you don't accidentally hand a full-perms agent a production credential.
3. Live status bar (every 2s): process + memory across the full subtree, listening TCP ports including grandchildren, git branch + ahead/behind + dirty, the active model.
4. Self-healing PTY reconnection. Close the window, reopen, your running agent is still alive — we re-attach to the existing child via cloned master FD instead of killing it.
5. Zero setup. No tmux, no daemon, no `.zshrc` changes you have to make. Auto-injected OSC 7 + OSC 133 hooks for zsh and bash.

**Stack**

Tauri v2 backend (Rust, `portable-pty`, `tokio`, `sysinfo`), React 19 + TypeScript + Vite frontend, xterm.js WebGL, Tailwind v4 + shadcn/ui, Bun. The MOD system (the Rust-native plugin layer that detects agents and emits structured data) is the part I'm proudest of — it's the bit that makes everything else possible.

**Honest disclosures**

- It's early. The README literally says "early stage, under heavy active development." We mean it.
- macOS only at v0.1. Linux + Windows on the roadmap.
- It's mouse-first today. Keyboard-only mode is on the roadmap.
- We have no LLM in the binary. The intelligence is in *detecting and visualizing* the agents you're already running. That's a deliberate scope decision.

**The repo:** {{REPO_URL}}
**The PH link:** {{PH_URL}}

If you have 10 seconds, an upvote in the first few hours genuinely matters for indie launches. If you'd rather just look at the repo or open an issue — that helps too.

I'll be here for the next several hours answering questions. Roast welcome.

— Dani

---

## Voice notes

- "Honest disclosures" section before the CTA — Reddit cultural pre-emptive transparency. Disarms the inevitable "what about X" comments.
- Ask is soft, listed *after* the disclosures, paired with non-upvote alternatives.
- Don't post identical body to r/SideProject and r/macapps without changing the *first* paragraph (Reddit auto-throttles cross-posts that look like spam).
- For r/SideProject, replace the opening "We're live" with "Took 12 weeks of evenings and weekends" to fit the build-in-public ethos there.
