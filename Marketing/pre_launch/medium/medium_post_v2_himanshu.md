# I jumped into an open-source terminal mid-build. Here's what I shipped — and what I learned about agents along the way.

> **Author:** Himanshu · *Engineer, Writesonic · GitHub Campus Expert*
> **Publish:** T-9 · Medium / dev.to
> **Cover image:** A4 (project-scoped tabs screenshot)
> **Estimated read:** 5 min
> **Framework:** Build-in-public retrospective. Value hook → "I joined" → 5 features I love → first-issue invite → CTA.

---

## the short version

A few months ago, I joined Dani Akash on a project called **Agent Terminal** as a contributor.

It's a macOS terminal — open source, MIT, written in Rust + React — built for the way devs run AI coding agents *now*. Multiple at once. Across multiple projects. With actual visibility into what each one is doing.

It launches on Product Hunt {{LAUNCH_DATE}}. This post is what it's been like to build.

If you're a student dev, a hackathon kid, an open-source contributor wondering whether jumping into someone else's project is worth it: yes. Receipts below.

---

## why I jumped in

I run agents a lot. Probably more than I should.

My usual setup before this: iTerm with maybe seven tabs open, no idea which one is doing what, a Claude Code session that's been "thinking" for who knows how long, and `bun run dev` somewhere that I'll find again by Cmd+T-ing through tabs until the right scroll buffer shows up.

I saw Agent Terminal on Dani's timeline, dropped into the repo, and the first thing that hit me was: *the README doesn't lie*. The status bar already worked. The MOD system already worked. The first commit I read was named "fix race condition where reconnect arrived before reader detected dead channel" and I went, ok, these are real engineers. I want in.

That's how I ended up writing Rust at 2am on a Tuesday for fun.

---

## five things that genuinely changed how I work

### 1. project-scoped tabs

You name a project. Tabs live under it. Each one remembers `cwd`. Close the app, reopen, you're exactly where you left off.

This sounds obvious. It's not. Every other terminal makes you remember which window had which `cd` history. After a week of using this, I went back to iTerm for an unrelated thing and felt physical loss.

### 2. the live status bar (it just *tells* you stuff)

Bottom of the window. Updates every 2 seconds. Tells you:

- which model your agent is using (✨ `claude-sonnet-4-6`)
- whether your dev server is up (port `3000` shows up the moment it binds)
- git branch + ahead/behind + dirty state — refreshes the *instant* `git push` finishes
- memory + elapsed time of the actual process, not the launcher

I cannot overstate how much mental load this removes. Every "wait, did the server start?" moment in my life is gone.

### 3. agent glyphs (the part that's secretly art)

When Claude Code is running, the tab gets a tiny Anthropic sunburst. When Codex is running, an OpenAI hex. They animate based on state:

- **Idle** → dim, desaturated.
- **In-progress** → full-opacity with a pulsing ring in brand color.
- **Awaiting your input** → a breathing amber chat bubble in the corner.
- **Completed** → a green check.

I've watched myself check the tab bar instead of clicking through tabs. It works. The state is *legible at a glance*.

### 4. self-healing PTY reconnection

This is the one that made me genuinely respect the codebase.

If your window closes (HMR reload, accidental Cmd+W, OS panic, whatever), the PTY child stays alive. When the app reopens, it clones the master FD and spins a fresh reader thread, so your running agent picks up exactly where it was.

I've now relaunched the dev build of the *terminal itself* mid-Claude-Code-session and watched the session keep going. It's a small kind of magic.

### 5. zero setup. truly zero.

No tmux. No `~/.config/whatever`. No "first paste this into your `.zshrc`."

The app injects shell hooks (OSC 7 + OSC 133) on launch via a tiny script directory it manages itself. zsh and bash are both wired up. You open the app, it works.

The closest comparable thing I've used had a 14-step setup guide. This has zero.

---

## things I personally shipped (because build-in-public)

I'm linking PRs not to flex, but because *I want you to see what an open-source contributor's first month can actually look like*:

- the **shell process MOD** generalisation — used to only track agent processes, now tracks any process running in a tab, with subtree memory aggregation so `bun run dev`'s real server gets reported.
- **port attribution including grandchildren** — because launchers like `npx` fork the actual server one level deeper than naive scans look.
- a **transient command filter** — `ls`, `grep`, etc. don't pollute the status bar (we filter on `etimes >= 2s`).
- bug fixes on the git-monitor refresh path (now triggers on OSC 133;D so git state updates the second a push completes, instead of after a 60-second poll).

It's the most fun open-source work I've done since GSSOC. The codebase is *legible* — Rust idiomatic, comments where the code is non-obvious, no over-engineered abstractions.

If you want to make your first PR somewhere — `good first issue` filter on the repo. {{REPO_URL}}/issues. I'll review yours myself.

---

## what we're shipping on launch

A 0.1.0 that does the things in this post, well, on macOS. We're honest that it's early. The README says so. The roadmap is in the open.

What's next after launch:

- Linux + Windows.
- More MODs — the architecture is built so anyone can add one for the agent or process *they* care about.
- Theme system.
- Keyboard-only mode (it's currently mouse-first).

---

## what I want you to do

1. **Star {{REPO_URL}}** — small projects live and die by stars in week one.
2. **Sign up for the launch ping** — {{WAITLIST_URL}}. Launching on Product Hunt {{LAUNCH_DATE}}; first 2 hours = front page.
3. **Open an issue if you have a thing you want a terminal to do** — best ones become MODs.
4. **DM me on X (`@_himanshu_325`)** if you want help making your first PR. I mean it.

---

mission status: **in progress** ⚡
next checkpoint: **{{LAUNCH_DATE}}**

— himanshu 🪄

*If you've read this far and you're a student dev who's been hesitant to contribute to open source — pick a tiny issue and ping me. The hardest part is opening the PR. The codebase is friendly. So is the team.*
