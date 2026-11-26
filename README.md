# Tomáš Mozdřeň

## I've moved my repositories

**As of 23 November 2026 all my public and private projects live on my own self-hosted git platform, not on GitHub, after almost eight years there (I joined on 13 January 2019). Updated 26 November 2026 — GitHub has already given me two more reasons not to look back.**

**<https://git.bean247.xyz/bean>**

The platform is [Vetrino](https://git.bean247.xyz) running on my own hardware behind a Cloudflare tunnel. All 41 repositories of my GitHub account were copied
with their full history, every branch and every tag (I compared the branches and tags of every copy with the originals, and checked every copy with `git fsck`).
Public repositories can be browsed, cloned and downloaded without an account.

**Clone and fetch from the new address.** Each repository is at `https://git.bean247.xyz/bean/<name>.git`. In an existing clone:

```bash
git remote set-url origin https://git.bean247.xyz/bean/<name>.git
git fetch origin
```

The repositories on GitHub are no longer updated by me; they stay up for now so existing links keep working. This profile repository (`BeanGreen247`) is the one exception I keep current here.

Short version of why, in my own words; the long version with every source is in [WHY-I-LEFT-GITHUB.md](WHY-I-LEFT-GITHUB.md):

1. **Reliability.** GitHub's own status feed lists 50 incidents between 1 October and 19 November 2026, 19 of them rated major or critical, with Actions affected
   in 22. An unofficial tracker that rebuilds uptime from GitHub's own status reports puts the last 90 days at 92.9% when every incident counts
   (99.4% for Git operations alone, 98.5% for Actions). The same tracker shows 2024 at 97.5% and 2026 at 90.7%. These are strict measures and I explain
   their limits in the long text, but the direction is not in doubt, and GitHub itself publishes monthly reliability reports about it. **I did not even
   have to wait a week to make the point for me:** on 25 November 2026 GitHub had a *critical*, platform-wide incident ("Investigating degraded experiences
   across GitHub products") that touched API Requests, Issues, Pages, Git Operations, Webhooks, Actions, Packages *and* Pull Requests at once, plus a
   separate critical outage of Code Completions, and a third LFS degradation that ran into the morning of the 26th — the day I'm writing this update.
   Three incidents, one of them nearly all-services-down, in under 36 hours. This is not a one-off; it is the pattern I left for.
2. **Direction of the product.** The Zig project, which left in November 2025, wrote that "Actions has inexcusable bugs while being completely neglected"
   and that GitHub was "aggressively pushing" Copilot features. AI-generated pull requests are a burden for maintainers, and GitHub's own blog
   now describes giving maintainers the option to "limit pull request creation to collaborators or disable pull requests entirely".
3. **Business practices.** GitHub was folded into Microsoft's CoreAI organisation in 2025. Since 24 April 2026, interaction data from Copilot Free, Pro and Pro+ is used
   to train AI models **unless the user opts out**. A new fee for self-hosted Actions runners was announced in December 2025 and then postponed so GitHub could "re-evaluate our approach".
   I do not agree with these choices, and the code I write is mine.
4. **Frustrations of my own.** GitHub's contribution graph pushed me to change how I commit and, in the end, to rewrite the history of 14 repositories to make it look better, and one of
   my repositories still credits an AI assistant as a contributor in GitHub's cached list, which only GitHub Support can purge. I do not want my history to be a scoreboard, and I want to decide who is credited.
5. **Control.** I want my source of truth, my backups, my access control and my uptime in my own hands, on hardware I can see, with every
   security decision written down and tested.

I am not telling anyone else what to do; GitHub works for many people. This is simply where my own code lives from now on. **I'm not leaving GitHub itself** — I'll still open issues and send pull requests to other people's projects here, this account stays active for that. It's just that nothing of mine gets hosted here anymore. More detail on the move and on Vetrino itself is on [my site](https://beangreen247.xyz/).
