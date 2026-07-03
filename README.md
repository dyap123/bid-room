# Bid Room — Job Pursuit Tracker

Single-file job-application tracker + prospect comparison. Live at **https://dyap123.github.io/job-tracker/**.

No build step, no framework — one `index.html`, vanilla JS, Firebase Realtime Database (shared project `gen-lang-client-0119642855`, everything namespaced under `job-tracker/`).

## Tabs

- **Pipeline** — kanban columns Wishlist → Applied → Screening → Interview → Offer + a Closed column (accepted / rejected / ghosted / withdrawn). Next-action strip on top; overdue actions flagged orange.
- **All Jobs** — sortable, filterable table of everything.
- **Compare** — weighted 0–100 scoring of active pursuits on Pay / Location / Fit / Excitement (sliders persist to `config/weights`), plus a side-by-side table of up to 5 selected jobs.

## Email sync

The app never reads Gmail. Run `/job-sweep` in Claude Code from this repo — it searches dyap123@gmail.com for confirmations, interview invites, and rejections, then PATCHes statuses + activity into the DB via the RTDB REST API. Idempotent via `sweep/processed/<gmailMessageId>`. See `.claude/skills/job-sweep/SKILL.md`.

## Data schema (`job-tracker/` namespace)

```
config/            pinHash (sha256 of PIN), weights {pay,location,fit,excitement}
jobs/<pushId>/     company, companyDomain, title, category (construction|tech), url, source,
                   status, interviewRound, dateApplied, nextAction, nextActionDate,
                   contactName, contactEmail,
                   pay {salaryMin,salaryMax,bonus,benefitsNotes},
                   loc {city, mode(remote|hybrid|onsite), commuteMins},
                   fit {score 1-5, notes}, excitement 1-5, notes,
                   createdAt, statusSince, updatedAt,
                   activity/<pushId> {ts, type(created|status|email|note), from, to, note, by(app|sweep), emailId?}
sweep/             lastRun, processed/<gmailMessageId> {jobId, ts}
```

## Compare scoring

- **Pay**: salary midpoint normalized across the compared set (missing → 50, flagged `*`)
- **Location**: remote 100 / hybrid 70 / onsite 40, minus up to 40 pts for commute (capped at 90 min)
- **Fit** and **Excitement**: 1–5 score × 20
- Total = weighted average using the sliders.

## Privacy

⚠️ The shared RTDB has **no server-side auth**. The PIN gate is client-side only (sha256 hash stored in `config/pinHash`, never in the repo). Anyone with the DB URL could technically read the `job-tracker/` namespace — keep notes professional, and consider RTDB security rules or Firebase Auth if the hunt gets serious.

## Deploy

Repo root of `main` serves via GitHub Pages. One-time setup:

```sh
gh repo create dyap123/job-tracker --public --source=. --remote=origin
git push -u origin main
gh api -X POST /repos/dyap123/job-tracker/pages -f source.branch=main -f source.path=/
```

After that: commit + push to `main` deploys.
