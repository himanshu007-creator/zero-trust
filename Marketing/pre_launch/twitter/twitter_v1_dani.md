# Pre-launch Twitter — Dani (7-tweet thread)

> **Posting time:** T-12, 7:30 AM PT (catches US morning + IST late-evening).
> **Assets:** Tweet 1 → A2 (status-bar GIF). Tweet 4 → A4 (project-scoped tabs). Tweet 7 → A7 (launch banner).
> **Framework:** Story hook → pain → product → 4 features → CTA. Loss-aversion + identity-driven copy.
> **Author:** Dani Akash · @dani_akash_

---

## Tweet 1 (the hook — this is the only one that needs to *land*)

> I'm shipping a terminal in {{LAUNCH_DAY_OFFSET}} days.
>
> Not because the world needs another terminal.
>
> Because the one we have wasn't built for running 4 AI coding agents at once.
>
> ↓ what we did instead

[Attach A2 — 8s status-bar GIF]

---

## Tweet 2

> Stack today: Claude Code in tab 1. Codex in tab 4. `bun run dev` in tab 6. Three more shells whose `cwd` I forgot. A git push I lost track of.
>
> Every existing terminal makes me context-switch *to another tool* to know what any of them are doing.
>
> That's the bug.

---

## Tweet 3

> So we built Agent Terminal.
>
> Open source. MIT. Native macOS (Tauri v2 + Rust + xterm.js). No tmux. No config files.
>
> The whole point: the terminal *tells you* what every tab is doing — agents, processes, git, ports, model — without you having to ask.

---

## Tweet 4

> 1/ Project-scoped tabs.
>
> Tabs live under a named project. Each one remembers its CWD. Close the app, reopen, every tab restores.
>
> Context survives. You don't.

[Attach A4 — project-scoped tabs screenshot]

---

## Tweet 5

> 2/ A live status bar that tells you the truth.
>
> Updates every 2s:
> · process + memory across the whole subtree (not just the launcher)
> · listening TCP ports (so you know the dev server is up)
> · git branch + ahead/behind + dirty
> · the active model when an agent is running

---

## Tweet 6

> 3/ Self-healing PTY reconnection.
>
> Close the window. Reopen it. Your Claude Code session is still alive — we re-attach to the existing child via cloned master FD.
>
> Long agents survive app restarts. Designed for the dev who closed the window by accident at 3am. (You.)

---

## Tweet 7 (the CTA)

> Launching on @ProductHunt {{LAUNCH_DATE}}.
>
> ★ Repo: {{REPO_URL}}
> ✉ Launch ping: {{WAITLIST_URL}}
>
> If you run AI agents the way most of us check Slack — constantly, in parallel — this is for you. RT to help us hit the front page.

[Attach A7 — launch banner 1200×675]

---

## Voice notes

- No more than 1 emoji per tweet (and even that is rare).
- Loss-aversion frame in tweet 6: "the dev who closed the window by accident at 3am" instead of "always works."
- Identity-driven tokens: `cwd`, `OSC`, `master FD`, `etimes` — these are insider signals.
- The "↓ what we did instead" line on tweet 1 is the curiosity-gap hook from `social-content` — gives readers a reason to scroll the thread.
- *Do not* tag every AI/dev account hoping for an RT. Quote-tweet 2-3 *real* mutuals later in the day instead.
