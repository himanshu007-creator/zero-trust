# Pre-launch Reddit — Himanshu (r/commandline + r/programming)

> **Posting time:** T-5, 2:00 PM ET (peak r/commandline engagement window).
> **Subreddits:** r/commandline (primary, technical), r/programming (mirror, broader).
> **Framework:** *Earn credibility through technical depth.* This isn't a launch post — it's a "how we built this thing" post that happens to mention there's a launch.
> **Author:** Himanshu · u/_himanshu_325 (or your reddit handle)

---

## Title (r/commandline)

> How we built self-healing PTY reconnection in Rust so long-running agent sessions survive a window restart

## Title alternate (r/programming)

> Building a terminal where the PTY stays alive when the WebView dies — what I learned about reconnection, race conditions, and OSC 133

---

## Body (paste as-is)

Hey,

I've been contributing to a side project called Agent Terminal — an open-source macOS terminal built around running AI coding agents — and I want to write up the part I had the most fun with: making the PTY survive when the WebView doesn't.

This is technical. If you wanted to read marketing copy, this is not it.

**The problem**

When you run a long-lived agent (think Claude Code or Codex on a 90-minute task), the agent's process is the child of a PTY. The PTY is owned by the Tauri Rust backend. The frontend is a WebView that renders xterm.js.

If the WebView reloads — HMR during dev, accidental window close + reopen, OS hibernate, you name it — the reader thread that pumps PTY output into the frontend dies. By default, two bad things happen:

1. The frontend re-mounts and tries to *spawn a new PTY*, killing your running agent.
2. Even if you keep the old PTY, no one's reading from its master FD, and pretty soon the kernel buffer fills, the child blocks on write, and the session is effectively frozen.

**What we did**

We made reconnect a first-class operation. The PTY manager keeps a registry of `(tab_id → ChildHandle)`. On window mount:

1. Look up the tab id in the registry.
2. If a `ChildHandle` exists, check liveness with `sysinfo` (`Pid::from(child_pid)` + `system.process(...)`). If the process is alive, **clone the master FD** and spin up a fresh reader thread on the cloned FD. The original child never receives a SIGHUP. We emit a `pty:reconnected` banner so the user knows.
3. If the child has exited, spawn a fresh PTY normally.
4. If the registry was wiped (e.g., backend restarted), we fall back to a fresh PTY.

The reader thread holds the channel inside an `Arc<Mutex<Option<Channel>>>` so the reconnect path can swap channels without races. The original PR fixed a race where reconnect arrived *before* the reader thread detected the dead channel — we solved it by having the reader publish its liveness state and gating reconnect on a quick state check.

**The OSC 133 piece (related, also fun)**

We piggyback on OSC 133 (`133;A` start, `133;B` prompt, `133;C` command, `133;D exit_code`) for shell-process lifecycle. When you run `git push` and the command finishes, the shell emits `OSC 133;D 0` and our `GitMonitorMod` sees it and re-reads git state on the spot.

Used to wait for a 60s periodic poll. Now it's instant.

There's a small subtlety: when you `cd /some/path && git status`, the CWD-changed event (OSC 7) and the command-done event (OSC 133;D) fire essentially simultaneously, and naively re-reading git from the *old* CWD races against the `cd`. We defer the CWD-aware refresh by 50ms after a `133;D` to let OSC 7 win the race. Tiny, ugly, works.

**Why I'm posting this**

We're launching on Product Hunt {{LAUNCH_DATE}}, but I genuinely think the *engineering* is the interesting story. If anyone here has a smarter pattern for PTY-FD lifecycle in a Rust+Tauri app, I'd love to hear it — we're going to keep iterating on this.

**Code:**

- PTY manager: `src-tauri/src/pty_manager.rs` — `try_reattach`, `ReattachResult` enum.
- Git monitor with OSC 133;D handling: `src-tauri/src/mod_engine/mods/git_monitor.rs`.
- Repo: {{REPO_URL}} (MIT, contributions welcome — open issues with `good first issue` if you want to dip in).

Happy to answer anything in the comments. Bonus points if you yell at us about a bug.

— Himanshu

---

## Voice notes

- Technical-first. The MOD-level mention of OSC 133;D is *exactly* the kind of insider token that earns r/commandline upvotes.
- Self-deprecating ("Tiny, ugly, works") — Himanshu's voice handles this well; Dani's wouldn't.
- The "we're launching" mention is buried near the bottom — Reddit's rules + Reddit's culture both reward this.
- Cross-post to r/programming with the alternate title; do *not* cross-post to r/rust (different culture, more sceptical, save for after launch when there's a v0.2).
