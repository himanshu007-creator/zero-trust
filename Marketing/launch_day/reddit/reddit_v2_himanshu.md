# Launch-day Reddit — Himanshu (r/commandline + r/opensource)

> **Posting time:** T-0, 12:00 PM PT (lunchtime US; primetime r/commandline).
> **Subreddits:** r/commandline (primary), r/opensource (mirror), maybe r/rust (secondary; only if v0.1 is *clean* enough to handle scrutiny).
> **Framework:** Show-HN-style — technical, demo-first, links the engineering story to the launch.
> **Author:** Himanshu · u/_himanshu_325

---

## Title (r/commandline)

> Show & Tell: Agent Terminal — a terminal where the status bar tells you which model your agent is on, when your dev server binds, and what your git branch is doing — live, updated every 2s

## Title alternate (r/opensource)

> Launching today: an open-source terminal with a Rust-native plugin system for detecting AI coding agents and surfacing their state in a live status bar

---

## Body (paste as-is)

Hey r/commandline,

We're launching **Agent Terminal** on Product Hunt today: {{PH_URL}}

I'm one of the contributors. Posting because the technical guts of what we built are interesting on their own — even if you don't run AI coding agents.

**The architecture in one paragraph**

A native macOS app (Tauri v2 — Rust backend, WebView frontend) wraps `portable-pty` directly (no tmux, no daemon). xterm.js with the WebGL renderer handles drawing. On top of that, there's a Rust plugin layer we call the **MOD system** — each MOD subscribes to PTY output and shell-hook events, parses what it cares about, and emits structured data to the frontend. MODs are non-blocking: they cannot sleep, they cannot do I/O on the hot path, and they hold no mutable state between calls.

**MODs we ship today**

- `DirTrackerMod` — CWD via OSC 7.
- `ProcessTrackerMod` — shell-process lifecycle via OSC 133 (`133;A` start, `133;B` prompt, `133;C` command, `133;D exit_code`).
- `ClaudeCodeMod` — detects Claude Code, parses the `--model` flag, raises a danger badge for `--dangerously-skip-permissions`.
- `CodexMod` — same shape, for Codex CLI's `--yolo`.
- `ShellProcessMod` — generic per-tab process telemetry. Memory aggregated across the full subtree (so `bun run dev`'s real server gets reported, not the launcher). Port scanning includes grandchildren (because `npx`-style launchers fork the actual server one level deeper than naive scans look). Filters transient commands by `etimes >= 2s` so `ls` and friends don't pollute the bar.
- `GitMonitorMod` — branch, ahead/behind, dirty, worktree info. Refresh triggers: CWD change, OSC 133;D (so `git push` updates state instantly instead of after the 60s poll), 60s periodic fallback.

**Self-healing PTY reconnection** — close the window, reopen, your running agent is still alive. We clone the master FD and spin a fresh reader thread on it; child never receives SIGHUP. If the child has exited, we spawn fresh. There's a small subtlety where naive reconnect can race with the reader-thread teardown — we solved it with a shared `Arc<Mutex<Option<Channel>>>` and a state check in the reconnect path.

**Zero shell-config setup** — we ship two scripts (`osc7.sh` for CWD and `osc133.sh` for process lifecycle) and auto-source them at startup via `ZDOTDIR` (zsh) and `--init-file` (bash). The user changes nothing in their dotfiles.

**Stack** — Tauri v2, Rust + tokio + portable-pty + sysinfo, React 19 + Vite, xterm.js (WebGL), Tailwind v4, Bun.

**License** — MIT.

**Repo** — {{REPO_URL}}

**Launch (today)** — {{PH_URL}}

The MOD system is designed so the next plugin can be a contribution. If you run an agent or a process this terminal doesn't already understand, the smallest useful PR is a 100-line MOD that subscribes to PTY output and emits one struct of state. Issue tracker has examples and a `good first issue` label.

If anyone has questions about the OSC 133 path, the reconnection state machine, or just wants to pick a fight with Tauri — comment below, I'll be on for the next several hours.

If you have 10 seconds and the project sounds useful, an upvote on Product Hunt today helps small open-source projects get found. {{PH_URL}}

— Himanshu (@_himanshu_325)

---

## Voice notes

- The technical body is *more* technical than Dani's launch-day Reddit on purpose — different subreddit, different audience, different version of "earning trust."
- "Pick a fight with Tauri" — Himanshu's irreverent voice, lands here, would feel off in r/programming.
- Ask is buried at the very end, *after* the technical content. Reddit punishes the inverse order.
- Cross-post to r/opensource with the alt title and a slightly modified opener. Skip r/rust unless the v0.1 build has zero clippy warnings — r/rust will find anything you missed.
