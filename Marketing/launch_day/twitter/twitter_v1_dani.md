# Launch-day Twitter — Dani (hero tweet + maker thread)

> **Posting time:** T-0, 12:10 AM PT (right after PH submission goes live; pin immediately).
> **Doubles as:** the Product Hunt **maker comment** — paste tweets 2–8 (without tweet 1's hook framing) into the PH first comment as a single block of text.
> **Assets:** Tweet 1 → A2 (status-bar GIF). Tweet 5 → A4 (project-scoped tabs). Tweet 8 → A7 (launch banner).
> **Framework:** Hero tweet (curiosity hook + PH link) → maker thread (story → product → 4 features → CTA → ask).
> **Author:** Dani Akash · @dani_akash_

---

## Tweet 1 — Hero (PIN THIS)

> We're live on @ProductHunt today.
>
> Agent Terminal — the terminal built for AI coding agents.
>
> Open source. MIT. Native macOS. No tmux.
>
> {{PH_URL}}
>
> Story below ↓

[Attach A2 — status-bar GIF, 8s autoplay]

---

## Tweet 2 (the story)

> A year ago I started running 3-4 AI coding agents at once.
>
> The agents got smart.
>
> The terminal didn't.
>
> Tabs forgot which directory they were in. I had no idea which one held a Claude Code session that had been waiting on me for 14 minutes. Status was guesswork.

---

## Tweet 3

> The terminal is the part of our stack that everyone has, nobody has redesigned, and *every one of us* feels the friction in.
>
> So we built one that's actually built for the agent era.

---

## Tweet 4 — Project-scoped tabs

> 1/ Tabs that survive everything.
>
> Tabs live under named projects. Each remembers its CWD. Close the app, reopen, every tab is exactly where you left it.
>
> Context survives. You don't have to.

[Attach A4 — project-scoped tabs screenshot]

---

## Tweet 5 — Status bar

> 2/ A status bar that tells the truth.
>
> Updated every 2s:
> · which model your agent is on (✨ `claude-sonnet-4-6`)
> · listening TCP ports (so you know your dev server is up)
> · git ahead/behind + dirty state, refreshed the moment `git push` finishes
> · live memory across the full process subtree

---

## Tweet 6 — Self-healing PTY

> 3/ Self-healing PTY reconnection.
>
> Close the window mid-Claude-Code-session. Reopen.
>
> Session keeps going.
>
> We re-attach to the existing PTY child via cloned master FD. Designed for the dev who closed the window by accident at 3am.

---

## Tweet 7 — Zero setup

> 4/ Zero setup.
>
> No tmux. No `.zshrc` paste. No daemon.
>
> Auto-injected OSC 7 + OSC 133 hooks for zsh and bash. The app opens, it works.

---

## Tweet 8 — CTA

> Open source. MIT. Tauri v2 + Rust + xterm.js WebGL.
>
> ★ {{REPO_URL}}
> 🚀 {{PH_URL}}
>
> If this is useful — an upvote in the first 2 hours decides whether we hit the front page. Indie OSS projects live and die by that window.

[Attach A7 — launch banner]

---

## Tweet 9 — Builders' credit

> Built with @_himanshu_325, who shipped most of the recent MOD work. The shell-process telemetry + the git-monitor refresh path are both his.
>
> Open source means the contributors get the credit too.

---

## PH first-comment block (paste this on PH directly)

(Use the body of tweets 2–8 as-is, lightly paragraph-flowed. The maker comment best practice from the launch playbook is "tell your story, not your feature list" — the story arc is built in.)

> A year ago I started running 3–4 AI coding agents at once. The agents got smart. The terminal didn't.
>
> Tabs forgot which directory they were in. I had no idea which one held a Claude Code session that had been waiting on me for 14 minutes. I'd run `lsof` to check the dev server, then run `git status`, then tab through nine windows to find the actual error.
>
> So we built Agent Terminal — the terminal we wished we had.
>
> 1. **Project-scoped tabs.** Tabs live under named projects. Each remembers its CWD across app restarts.
> 2. **Live status bar.** Process, memory, listening ports, git ahead/behind + dirty, the active model — updated every 2 seconds.
> 3. **Self-healing PTY reconnection.** Close the window mid-agent-session. Reopen. Session is still alive — we re-attach instead of killing the child.
> 4. **Zero setup.** No tmux, no daemon, no `.zshrc` paste. Auto-injected OSC 7 + OSC 133 hooks. Works on zsh and bash out of the box.
>
> Open source under MIT. Tauri v2 + Rust + xterm.js WebGL. {{REPO_URL}}.
>
> Honest disclosure: it's early. The README says "early stage, under heavy active development" because that's true. We're shipping today because we'd rather get it in your hands and improve with feedback than polish in private.
>
> Built with Himanshu (@_himanshu_325) — most of the recent MOD work is his.
>
> If you run AI agents the way the rest of us check Slack — constantly, in parallel — try it and tell us where it falls short. Issues, PRs, and roasts all welcome.
>
> — Dani (@dani_akash_)

---

## Voice notes

- Tweet 1's "Story below ↓" is the curiosity-gap hook that signals "this is more than a launch announcement."
- The PH maker comment opens with story, not features. This is the *single* most important piece of copy in the whole kit.
- Bottom of tweet 9 credits Himanshu before he's tagged in the v2 RT-quote — community-building 101.
- Pin tweet 1, not the thread. The thread reads from the pinned tweet.
