# Launch-day LinkedIn — Dani

> **Posting time:** T-0, 6:00 AM PT / 6:30 PM IST (after the first PH velocity surge — by this point you want LinkedIn driving sustained upvotes through midday US).
> **Asset:** A1 (hero screenshot) + A2 (status-bar GIF as a second image — LinkedIn carousel-style).
> **Framework:** Founder narrative — Story → Why we built → What it does → Ask. Loss-aversion close.
> **Author:** Dani Akash · @dani_akash_

---

## Body (paste as-is)

Today we're launching Agent Terminal on Product Hunt.

Twelve months ago, I started running AI coding agents the way most people run their browser. Constantly. In parallel. Multiple sessions, multiple projects, all at once.

The terminal stopped keeping up.

Tabs forgot which directory they were in. I had no idea which tab held a Claude Code session that had been waiting on my input for 14 minutes. I'd run `lsof` to check whether the dev server was up, then run `git status` to see whether my last push went through, then tab through nine windows to find the one with the actual error.

So we built one that doesn't make us do any of that.

Agent Terminal is a macOS terminal that:

· Organizes tabs under named projects, with each tab remembering its working directory across launches.
· Detects Claude Code and Codex automatically. Surfaces the model in use. Flags `--dangerously-skip-permissions` mode so you don't accidentally vibe-code into production.
· Shows live process metrics, listening ports, and git ahead/behind status — updated every 2 seconds — so you always know what every tab is doing.
· Survives an app restart with your agent session still running. We re-attach to the existing PTY child instead of killing it.

Open source. MIT. Native (Tauri + Rust + xterm.js). No tmux. No config files. No subscription.

If you've been quietly tolerating your terminal because the rest of your stack got faster, today's the day.

Product Hunt link in the first comment. An upvote in the first hour matters more than ten later — if it sounds useful, that's the highest-leverage way to support an open-source launch.

— Dani

---

## First comment (paste immediately)

🚀 We're live: {{PH_URL}}
★ Repo: {{REPO_URL}}

Built with Himanshu, who shipped most of the recent MOD work. Receipts: {{REPO_URL}}/commits.

---

## Voice notes

- "vibe-code into production" — one half-joke, surgically placed, because launch posts that read 100% serious read as corporate.
- The bullet list uses `·` (middle dot) instead of `-` to look intentional — small thing, reads premium on LinkedIn.
- "An upvote in the first hour matters more than ten later" is the soft-CTA that converts on launch day.
- Em-rule sign-off `— Dani` matches Dani's signature.
