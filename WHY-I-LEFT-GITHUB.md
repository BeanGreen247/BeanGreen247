# Why I left GitHub, and why it was the right move for me

*Written 23 November 2026, updated 26 November 2026. This is a personal opinion piece with sources (and, in section 2a, my own notes). Facts carry a link and a date; opinions are marked as mine. Every number from a
status page or tracker can be recomputed with [`github-uptime.py`](github-uptime.py) (it downloads the same public data), and the "Method and limits" section
says what each number does and does not mean. Where I could not verify something myself I say so, or I left it out.*

## Who is writing this

I created my GitHub account on **13 January 2019**, so on the day of this move I have been a GitHub user for **7 years and 10 months** (2,870 days; GitHub's own API reports the
creation date). My first repository there is from August 2019, I have 34 public repositories (and 7 private ones), 76 followers, and I follow 55 accounts. I did not leave a platform I barely knew;
I left one I used every day for almost eight years.

## In one page

I moved all 41 repositories of my GitHub account to a git server I run myself. I did not do it in anger on a single bad day. I did it because several
things lined up, and because the cost of moving turned out to be small:

1. **GitHub got measurably less reliable over the last year and a half, and it did not slow down for my announcement.** GitHub's own status feed lists 50 incidents in the 49 days from 1 October to
   19 November 2026, 19 of them rated *major* or *critical* (together about 32 hours, overlaps not merged), and Actions is named in 22 of the 50. An unofficial tracker
   that rebuilds uptime from GitHub's own status reports shows the platform at 97.5% in 2024, 93.8% in 2025 and 90.7% in 2026 so far. By that strict
   measure the last 90 days are 92.9%; looking only at Git operations it is 99.4%, for Actions 98.5%, for pull requests 98.7%. GitHub itself publishes monthly
   reports about the problem and a trade-press analysis counts roughly one significant disruption a week. In the week after I first published this piece, GitHub added a
   *critical*, nearly all-services-down incident (API Requests, Issues, Pages, Git Operations, Webhooks, Actions, Packages and Pull Requests, all at once, on 25 November),
   a second critical outage of Code Completions the same day, and an LFS degradation that ran into the next morning. See §1.6 for the count as it now stands.
2. **The direction of the product is not mine.** Projects that left before me describe a neglected Actions, Copilot pushed into every corner, and
   a flood of AI-generated pull requests. GitHub was folded into Microsoft's CoreAI organisation in 2025. I want a tool whose roadmap is "host and
   protect my code", not "sell AI".
3. **Business practices I do not agree with.** From 24 April 2026, interaction data from Copilot Free, Pro and Pro+ trains GitHub's models by default unless
   the user opts out. A per-minute fee for self-hosted Actions runners was announced in December 2025 and postponed after pushback. A large part of my work is
   security and infrastructure tooling, and I would rather not have the platform that holds it decide what happens to my data by default.

4. **Personal frustrations (section 2a).** A contribution graph that I started to adapt my work to, history that I rewrote on 14 repositories to make that graph look better, and an AI-assistant attribution on one repository
   that I could not remove myself because only GitHub Support can purge it.

The move itself: 41 repositories, 320 MB, copied with every branch and tag; I compared the branches and tags of all 41 copies against the originals and ran
`git fsck` on every one. A few things do not come across with git (issues, release downloads, gists) and I list them honestly below.

To be clear about what this is and is not: I am not deleting my GitHub account or stepping away from GitHub as a place I show up. I will keep opening issues
and sending pull requests to other people's projects here, same as before. What changes is that none of *my own* repositories are hosted here anymore, and
I won't be maintaining or updating the copies that are still visible under my account.

---

## 1. Reliability

### 1.1 What GitHub's own status page says

GitHub's status page has a public JSON API that returns the newest 50 incidents (<https://www.githubstatus.com/api/v2/incidents.json>, fetched 23 November 2026).
Those 50 incidents span **1 October to 19 November 2026 (49 days)**:

| | |
|---|---|
| Incidents | 50 |
| Days with at least one incident | 29 of 49 |
| Rated *major* or *critical* | 19 (12 different days) |
| Summed duration of those 19 (not merged; overlaps possible) | about 32 hours |
| Components named most often | Actions 22, Pull Requests 11, Webhooks 11, Issues 9, Pages 8, Git Operations 5, API Requests 5 |

Examples from that feed: on 10 November a *critical* incident with Git operations and Pull Requests lasted 104 minutes; on 13 November a *major* pull request
incident lasted 162 minutes; on 4 November a *major* incident hit Pull Requests, Git operations and Issues for 120 minutes; on 9 November Actions and webhooks
were affected three times in one day.

### 1.2 What GitHub's own reliability reports say

GitHub publishes monthly availability reports. The October 2026 report (Jakub Oleksy, 12 November 2026) opens with: *"In October, we experienced eight incidents
that resulted in degraded performance across GitHub services."* and describes the work behind it: *"we added substantial independently scalable Azure capacity and removed
several ways that failures could escalate. However, write outages, monitoring gaps during data migrations, and a regional network disruption reinforced the need for
capacity growth to be paired with safer operations, stronger isolation, and validated regional recovery."*
(<https://github.blog/news-insights/company-news/github-availability-report-october-2026/>). The September 2026 report (14 October 2026) counts two incidents and says
that *"significant incidents, a capacity pause, and a missed migration target show that the work is"* not finished (same blog, <https://github.blog/news-insights/company-news/github-availability-report-september-2026/>).

Two fair remarks. First, GitHub is clearly working on this and says so in public; I give it credit for the openness. Second, the reports and the status feed count differently:
for October the report says eight incidents while the status feed holds 25 entries for the same month, and for September the report says two while the unofficial tracker
(below) lists 14 non-maintenance incidents. The reports cover incidents that met GitHub's own threshold for a write-up; the feed is everything that was posted. Both are
"true". Which of them matches your experience depends on what you use.

### 1.3 Independent and third-party views

* **The unofficial tracker.** "The Missing GitHub Status Page" by Marek Šuppa (<https://mrshu.github.io/github-statuses/>) rebuilds minute-level downtime from GitHub's
  own status feed, because, in its words, GitHub stopped publishing aggregate uptime numbers on its status page. It was covered by The Register on 10 February 2026
  (Richard Speed, *"GitHub appears to be struggling with measly three nines availability"*, <https://www.theregister.com/2026/02/10/github_outages/>).
* **Trade press, May 2026.** Charles Humble in LeadDev (7 May 2026, <https://leaddev.com/software-quality/whats-gone-wrong-at-github>): *"In 2024, GitHub logged 119 service
  incidents, including 26 major ones. The average resolution time was around 106 minutes."* Then, *"between May 2025 and April 2026, incident monitoring service IncidentHub tracked
  257 separate incidents on GitHub, of which 48 were classified as major outages. That's roughly one significant disruption per week, with February's 37 incidents making it
  the worst month on record."* Actions was *"the most battered service"* with 57 outages in those twelve months. The same article notes that GitHub's leadership has shifted
  to *"an availability first mandate"*.
* **A person who left because of it.** Jonas Hietala (28 April 2026, revised 21 October 2026) says there is *"empirical data to back up GitHub's unreliability"* and
  shows uptime logs from third-party sites *"since the official status page predictably lies"* (<https://jonashietala.se/blog/2026/04/28/from_github_to_codebergforgejo>).
  That is his view; I quote it as his.

### 1.4 The unofficial tracker's numbers (recomputed by me)

I downloaded the tracker's data (874 non-maintenance incidents from March 2022 to 19 November 2026) and recomputed uptime the way the tracker does:
uptime = 1 − merged non-maintenance downtime ÷ length of the period.

| Period | Everything | Excluding Copilot/AI-model incidents | Actions | Git Operations | Pull Requests |
|---|---|---|---|---|---|
| Last 90 days | 92.87% (154.0 h) | 94.55% (117.6 h) | 98.45% (33.4 h) | **99.41%** (12.7 h, 5 incidents) | 98.70% (28.0 h) |
| Last 180 days | 92.84% (309.3 h) | 94.15% | 98.29% | 99.68% | 99.26% |
| Last 365 days | 90.93% (794.3 h) | 92.30% | 98.69% (114.5 h) | **99.72%** (24.6 h, 11 incidents) | 99.32% (59.5 h) |

By calendar year, all incidents: **2022 97.0% (101 incidents) · 2023 97.0% (164) · 2024 97.5% (124) · 2025 93.8% (202) · 2026 so far 90.7% (283)**.
Incidents per month (non-maintenance): Oct 2025 22, Nov 17, Dec 17, Jan 2026 24, Feb 36, Mar 32, Apr 27, May 22, Jun 24, Jul 27, Aug 27, Sep 14, Oct 25, Nov (to the 19th) 25.

### 1.5 Method and limits (please read this before quoting any number)

* **The "everything" figure is deliberately strict.** The tracker counts *every* incident, minor ones and degradations of a single feature (for example an AI model provider inside Copilot),
  as downtime of *the platform* for the whole window. It does not mean git was unreachable 7% of the time. That is why I also give the per-area lines. For plain
  Git operations the last 90 days come to 99.41%, which is not great (about 12.7 hours) but is a very different statement from 92.9%.
* **Per-area lines are my approximation:** I select incidents whose *title* names the area. An incident titled "Disruption with GitHub services" is in the "everything" line only.
* **Different tools disagree.** In May 2026 LeadDev quoted 99.79% for GitHub's official page and 84.88% for the tracker's 90-day figure, and notes that they are measured differently.
  My own recomputation for the 90 days ending 19 November is 92.87%. The tracker's number moves with the window (it was 84.88% in the spring and is higher now); GitHub's
  recent availability work may be part of that, but I cannot tell from the data.
* **Not measured:** my own experience of any given outage, how many of these incidents affected *my* repositories, and whether unreported degradations exist.

My opinion, clearly marked: I do not need a platform to be perfect, I need it to be predictable, and a year in which Actions alone had 55 incidents, weekly major events,
and a status page I have to cross-check against third parties is not what I want as the home of my only copy of my work.

### 1.6 What happened since I wrote this (20–26 November 2026)

I said above that the trend is what matters, not any single week. Here is the week right after I moved, from GitHub's own status feed
(<https://www.githubstatus.com/api/v2/incidents.json>, re-checked 26 November 2026) and from the tracker's `parsed/downtime_windows.csv`
(<https://raw.githubusercontent.com/mrshu/github-statuses/master/parsed/downtime_windows.csv>):

| Date (UTC) | Incident | Impact | Duration |
|---|---|---|---|
| 24 Nov | Degraded availability for MAI Code 2 in Copilot | minor | 30 min |
| 25 Nov, 00:08–01:15 | Disruption with Code Completions and Next Edit Suggestions | **critical** | 67 min |
| 25 Nov, 11:58–12:03 | "MAI Code 2 Degredation" (GitHub's own spelling) | minor | 5 min |
| 25 Nov, 15:55–16:52 | Investigating degraded experiences across GitHub products — API Requests, Issues, Pages, Git Operations, Webhooks, Actions, Packages, Pull Requests | **critical** | 57 min |
| 25–26 Nov, 23:06–00:43 | LFS degradation for some customers | minor | 97 min |

That is five more incidents in six days, two of them critical, one of the critical ones naming eight affected components at the same time, which by GitHub's own
severity scale is about as close to "most of the site is down" as the status page admits to. This is not me cherry-picking a bad week to make a point after the
fact: it is the first week after the point was already made. My opinion, now even more clearly marked: I left a platform that cannot go six days without a
critical incident, and nothing about this one week gives me a reason to regret it. If anything, I regret not doing this sooner.

---

## 2. The direction of the product

* **Zig** left GitHub for Codeberg on 26 November 2025. Their announcement (<https://ziglang.org/news/migrating-from-github-to-codeberg/>) says: *"Most importantly, Actions has inexcusable
  bugs while being completely neglected."* It says that after the CEO of GitHub said to *"embrace AI or get out"* the *"lackeys at Microsoft took the hint"*, and that GitHub Actions
  *"started 'vibe-scheduling'; choosing jobs to run seemingly at random"*; and it complains about *"GitHub aggressively pushing the 'file an issue with Copilot' feature in everyone's face"*.
  These are the Zig project's words and their account of the CEO's statement; I have not checked that statement against its original. They also name the cost: GitHub Sponsors
  *"provides a substantial part of the Zig Software Foundation's income"* (DevClass, Tim Anderson, 27 November 2025, <https://www.devclass.com/ci-cd/2025/11/27/zig-project-ditches-github-for-codeberg-but-move-could-be-costly/1727053>).
* **BookStack** (Dan Brown, 28 April 2026, <https://www.bookstackapp.com/blog/project-migrated-to-codeberg/>): *"GitHub has been losing focus on being a good code management platform, and has instead
  been focused on pushing AI tooling in ways that I believe could be counterproductive, and a general hindrance to open source maintainership."*
* **AI-generated pull requests.** GitHub's own blog (Ashley Wolf, 12 February 2026, *"Welcome to the Eternal September of open source"*,
  <https://github.blog/open-source/maintainers/welcome-to-the-eternal-september-of-open-source-heres-what-we-plan-to-do-for-maintainers/>) announces options for maintainers, including to
  *"limit pull request creation to collaborators or disable pull requests entirely"*. The Register (Tim Anderson, 18 February 2026, *"Godot maintainers struggle with 'draining and demoralizing'
  AI slop submissions"*, <https://www.theregister.com/2026/02/18/godot_maintainers_struggle_with_draining/>) reports maintainers saying GitHub itself is to blame for the volume. I give GitHub credit for
  shipping tools in response; I note that a platform whose answer to the flood is "turn off pull requests" is a platform whose central feature has become a liability.
* **Ownership.** The CEO, Thomas Dohmke, announced in August 2025 that he was leaving, and GitHub was placed under Microsoft's CoreAI organisation (The Register, Thomas Claburn, 11 August 2025,
  *"Code hosting biz takes a back seat within Microsoft's CoreAI division"*, <https://www.theregister.com/2025/08/11/github_head_ankles_as_microsoft/>; TechCrunch, Aisha Malik, the same day,
  <https://techcrunch.com/2025/08/11/github-ceo-to-step-down/>). The Register quotes GitHub: *"GitHub and its leadership team will continue its mission as part of Microsoft's CoreAI organization."*

My opinion: a code host should be boring infrastructure with a roadmap driven by its users' needs. When the organisational home of the product is an AI division and the loudest feature work
is AI, I conclude that my needs are not what is being optimised.

## 2a. What frustrated me personally (from my own notes)

Everything above is public and checkable. These are the frustrations that are mine, taken from the notes I keep about my own work (dates are from those notes).
*(Draft note to the author: I wrote this section in your voice from your own notes. Read it and change any sentence that is stronger or weaker than how you actually feel; the facts and dates come from the notes, the wording of the opinions is mine.)*

* **A graph that judges how I work (5 to 11 November 2026).** GitHub's contribution graph and commit counts made my way of working look wrong: my profile showed 215, 1,372 and 620 commits in November,
  October and September 2026 (and about 300 in August), in bursts, with quiet days in between. I noted on 5 November that *"frequent commits make it look like we commit and work too fast"* and changed how I work: commit
  once when a task is done or at the end of the day, then, on 11 November, cap it at one or two major commits per repository and at most one or two commits a day across all repositories. Then I went further and
  rewrote the history of **14 of my repositories** so that the default branch became at most 40 bucketed commits (for example fleetwm 446 to 8, xylonic 202 to 12, xylonic-electron 201 to 12) and force-pushed it,
  because, in my note, *"the contribution graph looked bad"*. I did it without faking dates (each squashed commit keeps the real date of the last original commit in its bucket), and I kept full mirrors of the old history, but
  the point stands: I was reshaping my real history to please a scoreboard. I do not want my software history to be a performance metric. My own note from that day ends: *"User plans their own git hosting that tracks activity differently."*
* **Attribution I could not remove (20 October 2026).** In my notes for hootedit: the GitHub web contributors list still showed an AI assistant (`@claude`) as a contributor, although the REST contributors API listed only my own
  account and no branch, tag, fork or pull request contained a `Co-Authored-By` line. The cause I found was a commit that had been force-pushed away but was still retrievable by its SHA on GitHub, and the cached contributor view
  kept counting it. Nothing in the repository settings or the API deletes such a commit; my note's conclusion is that *"only GitHub Support can purge it."* On my own repository, on my own platform, I expect to be able to decide who is
  credited. (To be clear: I do not claim bad intent from GitHub here. This is how unreachable objects and caches behave; it is exactly why I want to run the machine myself.)
* **Rewriting history is a dance with the platform.** In October I removed a file from the whole history of two repositories with `git filter-repo` and force-pushed (15 October), moved release tags by force and re-synced
  release notes by hand (20 October), and when I wanted to shrink 14 histories in November I had to unarchive an archived repository, push, and archive it again. Each of these worked, but each time the platform kept its own idea of the past
  (release pages, caches, SHAs reachable by URL). On a server I run, a repository is a directory I can look at.

## 3. Business practices I do not agree with

* **Training on Copilot interaction data, opt-out by default.** GitHub's blog post of 25 March 2026 (Mario Rodriguez, *"Updates to GitHub Copilot interaction data usage policy"*,
  <https://github.blog/news-insights/policy-news-and-insights/updates-to-github-copilot-interaction-data-usage-policy/>) states that from 24 April onward, interaction data, *"specifically inputs, outputs,
  code snippets, and associated context"*, from Copilot Free, Pro and Pro+ *"will be used to train and improve our AI models unless they opt out"*. Business and Enterprise plans are not affected, according to the post.
  I know the details and the opt-out exist. My objection is to the default: what happens to my data should be what I chose, not what I failed to switch off.
* **A fee for self-hosted runners, announced and then postponed.** In December 2025 GitHub announced a per-minute platform charge of $0.002 for Actions, including for runners that customers host themselves.
  On 15 December 2025 it postponed the change (<https://github.com/resources/insights/2026-pricing-changes-for-github-actions>): *"We've read your posts and heard your feedback. We're postponing the announced
  billing change for self-hosted GitHub Actions to take time to re-evaluate our approach."* and *"we missed the mark with this change by not including more of you in our planning."* It is fair to note
  that GitHub reversed course quickly and said so plainly. The lesson I take is about the incentives: a platform that considers charging for compute you provide yourself is a platform whose pricing I cannot plan around.
* **Dependence.** Everything above is possible because my code, my CI definitions and my issue history sat in one vendor's product. I do not blame GitHub for being a company. I blame myself for not having
  an exit; this move is my exit.

*(Add here anything else you personally object to; I only included items I could source.)*

## 4. Other people's experience

I looked for people who left and said why, and I looked for people who argued the other side. I found fewer first-hand experiences than I expected that I could verify myself, so I list only those:

| Who | When | Where to | Their reasons, in their words | Source |
|---|---|---|---|---|
| Zig project | 26 Nov 2025 | Codeberg | Actions neglected and buggy; AI features pushed; "vibe-scheduling" | <https://ziglang.org/news/migrating-from-github-to-codeberg/> |
| Jonas Hietala (individual) | 28 Apr 2026 | Codeberg / Forgejo | wants to *"reduce my usage and dependence of Google/Facebook/Apple/Microsoft/Amazon etc"*; reliability | <https://jonashietala.se/blog/2026/04/28/from_github_to_codebergforgejo> |
| BookStack (project) | 28 Apr 2026 | Codeberg | GitHub *"losing focus on being a good code management platform"*; AI tooling pushed | <https://www.bookstackapp.com/blog/project-migrated-to-codeberg/> |

Leads I could not verify and therefore do not rely on: a report that Gentoo started using Codeberg (a Phoronix article; the page refused my automated request), and a single secondary report of a government
instance of Forgejo. If you are reading this and know of other first-hand write-ups, I would be glad to link them.

## 5. What I give up, honestly

* **The network effect.** GitHub is where most contributors already have an account and where most people search. A self-hosted server has no public sign-up (I create accounts by hand), no stars, no
  discovery. For my own projects the audience that matters finds them through links; for a project that wants drive-by contributions this would be a real loss.
* **Funding paths.** Zig names GitHub Sponsors as a substantial part of its income. I do not currently rely on Sponsors, which is why this cost me nothing.
* **Things git does not carry.** Open issues (6 across 5 repositories), release downloads (20 releases in xylonic, fleetwm, lestrix and hootedit), and 4 gists did not move with the 41 repositories.
  I will copy the issues by hand and host the release files myself; until then they stay on GitHub.
* **CI.** I did not rely on GitHub Actions for my own work. For others: Vetrino sends webhooks, so an external runner such as Woodpecker can build, but there is no built-in CI.
* **Features GitHub has and my server does not:** forks, rebase-merge, code search across repositories, wiki, releases and packages, notifications beyond mail, high availability.
* **I now own the outages.** My server is one virtual machine. Today it has no off-site backup yet (a security check on the server itself reports that, and I will fix it before relying on it), and
  if my VM is down my repositories are unreachable. I accept that trade knowingly. GitHub's uptime is imperfect, but a single VM at home is not better by default; it is *mine*, and I can see it.

## 6. How I moved, in case you want to

* **Server:** Vetrino (a small C++ git server I run), on a Debian 13 VM on my Proxmox host, reachable only through a Cloudflare tunnel, firewalled to SSH only, hardened with a CIS-style baseline, two-step
  verification required for every account, with its own security self-check and a test suite (19 tests passing, also run under AddressSanitizer and UBSan).
* **Migration:** I first pushed every pending change to GitHub one last time (five repositories had uncommitted work; I committed it with explicit messages), refreshed local mirrors of all 41 repositories,
  verified that the branches and tags of each mirror equalled GitHub's current state, copied the mirrors to the server, and imported them under my user. Then I checked that every imported repository has exactly the
  same branches and tags as the mirror and passes `git fsck`. Each repository also has a second, checked copy on separate replica volumes.
* **Visibility:** private repositories stayed private; archived ones stayed archived.
* **Cost:** nothing beyond hardware and electricity I already pay for.
* The setup steps are in [`../SETUP-GUIDE.md`](../SETUP-GUIDE.md).

## 7. Counter-arguments I take seriously

* *"Outages happen to everyone."* True, and a self-hosted VM will have its own. My complaint is the trend (97.5% in 2024 to 90.7% in 2026 by a strict measure; roughly one significant disruption a week according to
  LeadDev's reading of IncidentHub's numbers) and that the biggest-affected area, Actions, is described by an outgoing project as neglected.
* *"The unofficial tracker is unfair."* It is strict (see 1.5); I give the per-area numbers for that reason, and GitHub's own reports give a lower count for the same months. I also state GitHub's improvements.
* *"You lose reach."* Yes (section 5).
* *"Self-hosting is a security risk."* It is a different risk. I wrote down every decision, tested it, and fixed the problems the review found before moving; I will also keep mirrors so that a failure of my server does not
  lose the code (mirrors on GitHub and elsewhere are one command away).

## 8. Sources (all retrieved 23 November 2026)

* GitHub status API, latest incidents: <https://www.githubstatus.com/api/v2/incidents.json>
* The Missing GitHub Status Page and its data: <https://mrshu.github.io/github-statuses/> (`parsed/incidents.jsonl`, `parsed/downtime_windows.csv`; data to 19 November 2026)
* GitHub availability reports: <https://github.blog/news-insights/company-news/github-availability-report-october-2026/>, <https://github.blog/news-insights/company-news/github-availability-report-september-2026/>
* The Register, 10 Feb 2026 (Richard Speed): <https://www.theregister.com/2026/02/10/github_outages/>
* LeadDev, 7 May 2026 (Charles Humble): <https://leaddev.com/software-quality/whats-gone-wrong-at-github>
* Zig, 26 Nov 2025: <https://ziglang.org/news/migrating-from-github-to-codeberg/>; DevClass, 27 Nov 2025: <https://www.devclass.com/ci-cd/2025/11/27/zig-project-ditches-github-for-codeberg-but-move-could-be-costly/1727053>
* BookStack, 28 Apr 2026: <https://www.bookstackapp.com/blog/project-migrated-to-codeberg/>
* Jonas Hietala, 28 Apr 2026 (revised 21 Oct 2026): <https://jonashietala.se/blog/2026/04/28/from_github_to_codebergforgejo>
* GitHub blog, 25 Mar 2026, Copilot interaction data policy: <https://github.blog/news-insights/policy-news-and-insights/updates-to-github-copilot-interaction-data-usage-policy/>
* GitHub, 15 Dec 2025, Actions pricing: <https://github.com/resources/insights/2026-pricing-changes-for-github-actions>
* GitHub blog, 12 Feb 2026, maintainers and AI pull requests: <https://github.blog/open-source/maintainers/welcome-to-the-eternal-september-of-open-source-heres-what-we-plan-to-do-for-maintainers/>
* The Register, 18 Feb 2026 (Tim Anderson), Godot: <https://www.theregister.com/2026/02/18/godot_maintainers_struggle_with_draining/>
* The Register, 11 Aug 2025 (Thomas Claburn), CoreAI: <https://www.theregister.com/2025/08/11/github_head_ankles_as_microsoft/>; TechCrunch, 11 Aug 2025: <https://techcrunch.com/2025/08/11/github-ceo-to-step-down/>
