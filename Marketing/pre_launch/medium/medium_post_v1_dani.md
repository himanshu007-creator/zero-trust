# Why we're building a terminal for AI coding agents

> **Author:** Dani Akash · *Founding Engineer, BrowserOS*
> **Publish:** T-14 · Medium / personal blog / dev.to (cross-post)
> **Cover image:** A1 (hero screenshot)
> **Estimated read:** 6–7 min
> **Framework:** Story hook → Problem → Agitation → Solution → Technical proof → CTA. Copywriting principles: *specific over vague, show over tell, confident over qualified.*

---

## TL;DR

I've spent most of the last year running three AI coding agents in parallel — Claude Code in one window, Codex in another, a long-running build in a third — and watching the terminal slowly become the part of my workflow that hadn't been redesigned for the way I actually work now.

So I'm building one. It's called **Agent Terminal**. It's open source, MIT, native (Tauri + Rust + xterm.js), and it ships in {{LAUNCH_DAY_OFFSET}} days on Product Hunt. {{WAITLIST_URL}} if you want to know the moment it goes live.

This post is the *why*.

---

## The first time I noticed the problem

It was a Tuesday afternoon. I had nine terminal tabs open across two windows. Two of them were running Claude Code — one on a frontend bug, one refactoring a Rust crate. A third was Codex grinding through a migration. A fourth had `bun run dev`. Three more had random shells whose `cwd` I'd already forgotten. The last two were git operations I'd kicked off and lost track of.

I tabbed to the first one and saw a blinking prompt. The agent had been waiting on me for 14 minutes. I'd just left it there.

That's the moment a lot of devs are living in right now. The agents got smart. The terminal didn't.

## What we kept asking the terminal to do

Most of us treat the terminal like a 1985 artifact: a single rectangle that takes commands and prints text. That worked when "running a process" meant a 200ms script.

But this is what *we* now ask it to do, every day:

- Run **multiple** long-lived AI agents that each take 20+ seconds per turn.
- Hold context for **multiple projects** simultaneously.
- Show whether each agent is **idle, thinking, or waiting on us**.
- Surface which **model** an agent is on (Sonnet 4.6? Haiku? Opus?). It matters.
- Tell us if a `--dangerously-skip-permissions` flag is on. *That really matters.*
- Show whether the dev server is up — without making us run `lsof` again.
- Stay alive when we accidentally close the window.

Every existing terminal app forces us to context-switch — to *another* tool — to learn any of these things. Tabs become memory tax. Status becomes guesswork.

We thought: what if the terminal just told us?

---

## What Agent Terminal does differently

Five things. None of them require a config file.

### 1. Project-scoped tabs

Tabs are organized under a named project. Each tab remembers its working directory. When you close the app and reopen, every tab restores to where it was. You don't lose context because you ran out of RAM and the OS killed the window.

### 2. The MOD system

This is the part I'm proudest of.

A **MOD** is a Rust-native plugin that subscribes to PTY output and shell-hook events, extracts structured data, and emits it to the frontend. The terminal ships with several:

- **`ClaudeCodeMod`** — detects Claude Code, extracts the `--model` flag, flags `--dangerously-skip-permissions`.
- **`CodexMod`** — same for Codex CLI, flags `--yolo`.
- **`ShellProcessMod`** — generic process telemetry: PID, memory across the whole subtree (so `bun run dev` reports the *real* server, not the launcher), elapsed time, listening TCP ports.
- **`GitMonitorMod`** — branch, dirty state, commits ahead/behind, and the magic part: it refreshes the *moment* `git push` finishes, because we listen for OSC 133;D and the shell tells us the command is done.
- **`DirTrackerMod`** — keeps the tab's CWD synced via OSC 7.

MODs are non-blocking. They never sleep, never block the PTY reader. The terminal stays responsive whether you're shipping a one-liner or running a 4-hour fine-tune.

### 3. A live status bar

The bottom of the window updates every 2 seconds. Two halves:

- **Left** (workspace overview): how many agents are active, how many tasks are running, how many failed. Across every project, all the time.
- **Right** (the active tab): process name + PID + elapsed time, real-time memory, listening ports, current git branch with ahead/behind counts and a dirty marker, the active model when an agent is running, and the CWD.

It's not a dashboard. It's the *answer to the question your eyes are already asking*.

### 4. Self-healing PTY reconnection

You close the window. The shell process keeps running. You reopen the window. We re-attach to the existing PTY by cloning the master FD, spinning up a fresh reader thread, and confirming the child is still alive via `sysinfo`. No SIGHUP. No lost agent state. A `pty:reconnected` banner tells you it happened.

For the people running 90-minute Claude Code sessions: this is the feature.

### 5. Zero setup

No tmux. No daemon. No plugins to install. We auto-source two scripts on first launch — one for the OSC 7 hook (CWD tracking) and one for OSC 133 (process lifecycle). zsh and bash are wired through `ZDOTDIR` and `--init-file` respectively. You open the app and it works.

---

## Why now

Three things converged.

**One:** AI coding agents went from toys to load-bearing infrastructure for a lot of us. I'm not exaggerating when I say I run agents the way I used to run Vim — constantly, in parallel, with muscle memory.

**Two:** Tauri 2.0 is good. *Really* good. We can ship a native macOS app with a Rust backend and a React UI, and the whole thing weighs less than a Slack tab.

**Three:** xterm.js with the WebGL renderer is fast enough that we can sit a structured intelligence layer on top of a real PTY without making the terminal feel laggy. That used to be a hard tradeoff. It isn't anymore.

The *engineering* moment was right. The *user need* was screaming. We started building.

---

## What it isn't

- It isn't a Warp clone. Warp's a great product. It's also cloud-tethered and subscription-priced. Agent Terminal is local, MIT-licensed, and it'll stay that way.
- It isn't a tmux replacement. It doesn't do remote multiplexing. That's a different shape of problem.
- It isn't an "AI terminal" in the sense of Cursor's terminal panel. There's no LLM in the binary. The intelligence is in *detecting and visualizing* the agents you're already running.
- It isn't done. We're early. The README literally says "early stage, under heavy active development." We mean it.

---

## What I want from you

Three things, in priority order:

1. **Star the repo.** {{REPO_URL}}. Stars genuinely help small open-source projects find their next contributors.
2. **Sign up for the launch ping.** {{WAITLIST_URL}}. We launch on Product Hunt {{LAUNCH_DATE}}; the first two hours decide whether we hit the front page.
3. **File issues.** If you run agents and something feels missing, open an issue and say so. The MOD system is designed for this exact kind of feedback loop — the next MOD might be yours.

---

If terminals haven't surprised you in fifteen years, that's because nobody's asked them to. We're asking now.

See you on launch day.

— Dani

*Built with Himanshu, who's been shipping more than I have lately. He has the receipts: {{REPO_URL}}/commits.*

---

**Agent Terminal — the terminal built for AI coding agents.**
{{REPO_URL}} · {{WAITLIST_URL}} · launching on Product Hunt {{LAUNCH_DATE}}.
