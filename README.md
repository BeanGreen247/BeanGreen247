<div align="center">

# Tomáš Mozdřeň

**Analytics & Data Platforms Specialist @ ČEZ Distribuce a.s.**

Open-source advocate. Focused on automation and monitoring tools for Linux and hybrid infrastructure.

[![Website](https://img.shields.io/badge/Website-beangreen247.xyz-1f6feb?style=flat-square&logo=firefox-browser&logoColor=white)](https://beangreen247.xyz/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Tomáš_Mozdřeň-0a66c2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/tom%C3%A1%C5%A1-mozd%C5%99e%C5%88-3382b71a6/)
[![Linktree](https://img.shields.io/badge/Linktree-BeanGreen247-43e55e?style=flat-square&logo=linktree&logoColor=white)](https://linktr.ee/BeanGreen247)
[![CV](https://img.shields.io/badge/CV-PDF-555?style=flat-square&logo=readme&logoColor=white)](https://beangreen247.xyz/documents/cv.pdf)

[![Email](https://img.shields.io/badge/Email-mozdrent@gmail.com-ea4335?style=flat-square&logo=gmail&logoColor=white)](mailto:mozdrent@gmail.com)
[![Secondary email](https://img.shields.io/badge/Secondary-mozdrent.main@gmail.com-ea4335?style=flat-square&logo=gmail&logoColor=white)](mailto:mozdrent.main@gmail.com)
[![Business email](https://img.shields.io/badge/Business-mozdrent.business@outlook.com-0078d4?style=flat-square&logo=microsoft-outlook&logoColor=white)](mailto:mozdrent.business@outlook.com)

</div>

## I've moved my repositories

**As of 23 November 2026 all my public and private projects live on my own self-hosted git platform, not on GitHub, after almost eight years there (I joined on 13 January 2019):**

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
   their limits in the long text, but the direction is not in doubt, and GitHub itself publishes monthly reliability reports about it.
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

I am not telling anyone else what to do; GitHub works for many people. This is simply where my code lives from now on. More detail on the move and on Vetrino itself is on [my site](https://beangreen247.xyz/).

## Stack

![Linux](https://img.shields.io/badge/Linux-222?style=flat-square&logo=linux&logoColor=white)
![Git](https://img.shields.io/badge/Git-f05032?style=flat-square&logo=git&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-ee0000?style=flat-square&logo=ansible&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599c?style=flat-square&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776ab?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=flat-square&logo=postgresql&logoColor=white)
![Data Engineering](https://img.shields.io/badge/Data_Engineering-444?style=flat-square)

## Goals

- [ ] Get proficient in C++ by the end of 2027, or the beginning of 2028, with a focus on performance-oriented programming.
- [ ] Advance infrastructure automation with Ansible and enhance data-driven operations across platforms (part of my profession).
- [x] Reach an advanced level of AI tool usage.

## Open-source support

![Projects Backed](https://img.shields.io/badge/dynamic/json?url=https://gist.githubusercontent.com/BeanGreen247/9d4390c70565eeda217a4a2e72d33fec/raw/sponsored_projects.json&label=projects%20backed&query=$.totals.count&style=flat-square)
![One-Time Donations](https://img.shields.io/badge/dynamic/json?url=https://gist.githubusercontent.com/BeanGreen247/9d4390c70565eeda217a4a2e72d33fec/raw/sponsored_projects.json&label=one-time%20donations&query=$.totals.oneTimeUsd&prefix=$&style=flat-square)
