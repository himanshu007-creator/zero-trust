# Launch-day LinkedIn — Himanshu

> **Posting time:** T-0, 10:00 AM PT / 10:30 PM IST (4 hours after Dani's post — sustained second wind for evening IST + late afternoon US).
> **Asset:** A4 (project-scoped tabs) + A8 (vertical hero clip).
> **Framework:** Contributor perspective — "I helped build this" → what I shipped → community ask. Builds on Dani's post; doesn't compete with it.
> **Author:** Himanshu · @_himanshu_325

---

## Body (paste as-is)

A few months ago I jumped into an open-source project as a contributor. Today, that project is live on Product Hunt.

It's called **Agent Terminal**. It's a macOS terminal built specifically for the way developers run AI coding agents now — multiple at once, across multiple projects, all needing context at a glance.

Open source. MIT. Native (Tauri + Rust + xterm.js). No tmux, no config files, nothing to install beyond the app.

Some things I personally shipped that I'm proud of:

→ Generalised the shell-process MOD so the terminal tracks live metrics (memory, CPU, listening ports, elapsed time) for *any* process, not just AI agents.
→ Fixed port attribution to include grandchildren — so when `bun run dev` forks the actual server, the status bar reports the right port instead of the launcher.
→ Tightened the git-monitor refresh path so git state updates the moment a `git push` finishes, not 60 seconds later.

Joining a fast-moving open-source project as a contributor is one of those things that's harder to start than it should be. If you've been on the fence — pick a `good first issue` on any active OSS repo and just open the PR. Worst case, you learn something. Best case, you find a project where the team becomes friends.

The launch is live. Link in the first comment.

If you run AI agents constantly — try it. If you're a student dev or a first-time contributor — open an issue and tag me, I'll help you ship your first PR.

— Himanshu

---

## First comment (paste immediately)

🚀 Live now: {{PH_URL}}
★ Repo: {{REPO_URL}}
🪄 First-issue tracker: {{REPO_URL}}/labels/good%20first%20issue

If this helped, an upvote in the first 3-4 hours genuinely matters for indie open-source projects on PH. 🙏

---

## Voice notes

- The arrow bullets (→) instead of dots — Himanshu visual signature.
- The "first-time contributor" pivot is true to who Himanshu is (GitHub Campus Expert, AnitaB mentor) and earns LinkedIn engagement that pure "go upvote us" posts don't.
- Sign-off has a 🪄 in the first comment but not in the body — restraint matters on launch day.
- 4-hour stagger from Dani's post avoids the two posts competing for the same impressions in the same feed window.
