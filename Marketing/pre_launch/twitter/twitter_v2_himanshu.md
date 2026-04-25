# Pre-launch Twitter — Himanshu (build-log thread)

> **Posting time:** T-7, 6:30 PM IST (peak Twitter scroll window in India + lunch in US).
> **Assets:** Tweet 1 → A3 (glyph state morph GIF). Tweet 5 → A6 (git-monitor refresh Loom, 15s).
> **Framework:** Build-log + value hook. Each tweet is a "ship". Cadence: punchy, lots of em-dashes, occasional gaming reference.
> **Author:** Himanshu · @_himanshu_325

---

## Tweet 1 (the hook)

> a terminal that knows which model your agent is on, when your dev server binds, and what your git branch is doing — all live, all without you running a command
>
> we ship in {{LAUNCH_DAY_OFFSET}} days
>
> here's the build log of the last 4 weeks ↓

[Attach A3 — glyph state morph GIF]

---

## Tweet 2

> week 1: agent glyphs.
>
> when Claude Code is running in a tab, the tab gets a tiny Anthropic sunburst. when Codex is running, an OpenAI hex. they animate based on state — idle / thinking / waiting on you / done.
>
> i can finally tell at a glance which agent is mid-turn

---

## Tweet 3

> week 2: shell process MOD.
>
> the status bar used to only track agent processes. now it tracks ANY process running in a tab.
>
> bonus: memory aggregated across the whole process tree, so `bun run dev` reports the *real* server's memory, not the launcher's.
>
> port scanning includes grandchildren too — `npx http-server` finally surfaces correctly.

---

## Tweet 4

> week 3: self-healing PTY reconnection.
>
> close the window mid-Claude-Code-session. reopen. session keeps going.
>
> we clone the master FD, spin a fresh reader thread, confirm the child is alive via sysinfo. if it isn't, fresh PTY.
>
> closest analog: tmux survival, but you didn't have to install tmux

---

## Tweet 5

> week 4: git monitor refresh on OSC 133;D.
>
> used to wait 60s after a `git push` for the periodic poll. now it refreshes the *instant* the command finishes — because the shell tells us via OSC 133;D.
>
> 50ms defer on CWD reads to dodge the `cd` race condition. small, perfect.

[Attach A6 — git refresh Loom]

---

## Tweet 6

> the whole thing is open source. MIT. native macOS. Tauri v2 + Rust + React + xterm.js WebGL. no tmux, no config files, no plugins to install.
>
> ★ {{REPO_URL}}
> ✉ launch ping: {{WAITLIST_URL}}
>
> launching on @ProductHunt {{LAUNCH_DATE}}.

---

## Tweet 7

> if you've made it this far — comment "agent" and i'll DM you a sneak link to the build.
>
> if you've made it this far AND you're a student dev or first-time OSS contributor: comment "first PR" and i'll personally walk you through your first contribution.
>
> mission status: in progress 🪄

---

## Voice notes

- All-lowercase opener for tweets 1, 2, 3, 5, 7 — Himanshu's voice. (Capitalized first letters for the more "deliverable" tweet 4 and the CTA tweet 6.)
- Em-dashes everywhere — that's the rhythm.
- "small, perfect" + "mission status: in progress" + "🪄" sign — Himanshu-specific tokens you won't find in Dani's posts.
- "first PR" hook is true to who Himanshu is (GitHub Campus Expert, AnitaB mentor) — and it generates conversion that pure RTs don't.
