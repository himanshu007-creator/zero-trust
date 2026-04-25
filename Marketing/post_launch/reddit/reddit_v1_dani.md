# Post-launch Reddit — Dani (r/programming retrospective)

> **Posting time:** T+5, 8:30 AM PT (Tuesday or Wednesday — best r/programming engagement).
> **Subreddits:** r/programming (primary), cross-post option to r/devops or r/macprogramming with adjusted title.
> **Framework:** "What launching on Product Hunt actually looked like" — long-form, post-mortem-shaped, mostly numbers + lessons. Reddit punishes anything that feels like a follow-up sales pitch; this post is positioned as *useful for the reader*, not a recap of our success.
> **Author:** Dani · u/dani_akash_

---

## Title (r/programming)

> What launching an open-source dev tool on Product Hunt actually looked like — numbers, channels, what worked, what didn't (post-mortem)

## Title alternate (r/devops or r/macprogramming)

> Post-launch retrospective: shipping an open-source macOS terminal on Product Hunt. Channel-by-channel breakdown of what generated upvotes vs noise.

---

## Body (paste as-is)

I'm one of the makers of Agent Terminal — an open-source macOS terminal we launched last week. We hit #{{X}} of the day, finished with {{N}} GitHub stars and {{N_PRS}} community PRs merged in the first 48 hours.

This is a write-up of what actually generated upvotes vs what didn't, because every Product Hunt post-mortem I've read is either "buy my consultancy" or vague platitudes. I'd rather give the data.

**Channel-by-channel attribution (rough — based on UTM tags + manual time-stamping)**

| Channel | First-hour upvotes | Total | Notes |
|---|---|---|---|
| Personal WhatsApp DMs | ~{{X1}} | ~{{T1}} | Highest first-hour per-message conversion. Genuinely the unlock. |
| Twitter (hero + thread) | ~{{X2}} | ~{{T2}} | Worked because we'd been build-in-publicing for 4 weeks. Cold tweets won't replicate this. |
| LinkedIn | ~{{X3}} | ~{{T3}} | Surprisingly strong day-2 tail. The first comment having the link mattered (LinkedIn suppresses outbound links in the body). |
| Reddit (r/macapps, r/SideProject, r/commandline) | ~{{X4}} | ~{{T4}} | Slow burn. Better as a 24-hour signal than a launch-hour one. |
| WhatsApp group chats | ~{{X5}} | ~{{T5}} | Concentrated in the first 4 hours. Avoid broadcast lists; quality > quantity. |
| Email/waitlist (we'd had {{N_WAITLIST}} signups pre-launch) | ~{{X6}} | ~{{T6}} | Highest *signup-to-upvote* conversion of any channel (~{{P}}%). |

**What worked**

1. **Pre-launch warmth.** We'd been posting build-log threads for 4 weeks. The day-of upvotes from "people who knew us" outpaced cold-traffic upvotes 4-to-1.
2. **The first 2 hours.** PH's algorithm is well-known on this — first-2-hour velocity dictates front-page placement. We had a 25-person "circle" pinged personally for that window. It worked.
3. **Owning the maturity story.** Our README literally says "early stage, under heavy active development." We didn't try to hide it. The launch did *better*, not worse, for the honesty. Comments like "appreciate the candor" outnumbered any actual concerns about maturity.

**What didn't work**

1. **Dev podcasts / borrowed-channel outreach in the last 7 days.** Not enough lead time for it to convert by launch. This needs to start 4-6 weeks out, minimum.
2. **Generic Twitter tagging.** I deliberately did not "@-spray" big AI-twitter accounts. The few I did test in v1 of the thread got zero traction.
3. **Cross-posting the same body across subreddits.** Reddit auto-throttles this. Each subreddit needed a tailored opening paragraph — copying-pasting cost us upvotes.

**What I'd do differently next time**

- Start the pre-launch waitlist 8 weeks out, not 2.
- Write the maker comment 72 hours in advance (we wrote ours at T-30h and revised it 4 times in the last 6 hours; that revision cycle should be over by T-48h).
- Schedule the launch on a Tuesday or Wednesday (we did Tuesday — confirmed). Avoid Mondays and Fridays.
- Have the video done 2 weeks out, not 2 days out. Half the LinkedIn reach we got was driven by the hero film embed.

**The product (since this is r/programming and you'll ask anyway)**

Agent Terminal is a macOS terminal built around running multiple AI coding agents at once. Tauri v2 + Rust backend, React 19 frontend, xterm.js WebGL renderer. MIT licensed. Plugin layer for detecting agents (Claude Code, Codex), live status bar (process + memory + ports + git + model, every 2s), self-healing PTY reconnection, zero shell-config setup via OSC 7 + OSC 133.

Repo: {{REPO_URL}}

Happy to answer questions about the technical architecture or the launch operations. Will be on for several hours.

— Dani

---

## Voice notes

- Lead with the data. Reddit rewards specificity — vague "we did well" gets ignored, hard numbers get upvoted.
- The "what didn't work" section is the most important part. Reddit punishes pure success theater; honest failure earns trust.
- Product gets one paragraph at the bottom. The post is *primarily* a useful retrospective for fellow indie makers.
- Don't post this on T+1 — looks like victory lap. T+5 to T+7 reads as digested, considered.
