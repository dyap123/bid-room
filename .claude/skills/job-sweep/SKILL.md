---
name: job-sweep
description: Scan Gmail (dyap123@gmail.com) for job-application updates — confirmations, recruiter replies, interview invites, rejections — and sync statuses + activity into the job-tracker Firebase RTDB. Use when Danzel asks to sweep, sync, or update the job tracker from email.
---

# Job Sweep

Sync the Bid Room job tracker (https://dyap123.github.io/job-tracker/) from Gmail. The app never reads email — this skill is the bridge. All DB access is the Firebase RTDB REST API via `curl`.

```
DB=https://gen-lang-client-0119642855-default-rtdb.firebaseio.com
```

All tracker data lives under the `job-tracker/` namespace. **Never write outside `job-tracker/`** — the DB is shared with other apps.

## Safety rules (non-negotiable)

- Read before write. Always load current state first.
- `PATCH`/`POST` only. Never `PUT` a whole job object, never `DELETE` anything.
- Show the full list of planned writes and get Danzel's confirmation before writing.
- Never create a new job or mark a job `ghosted` without asking first.
- Never downgrade a status (see transition rules).

## Procedure

### 1. Load state

```bash
curl -s "$DB/job-tracker/jobs.json"
curl -s "$DB/job-tracker/sweep.json"
```

Build an index of jobs: `{jobId, company, companyDomain, status, interviewRound}`. Note `sweep/lastRun` (epoch ms) and the set of processed Gmail message IDs at `sweep/processed`.

### 2. Choose the search window

- If `sweep/lastRun` exists: `after:YYYY/MM/DD` using that date (Gmail date format, slashes).
- Otherwise: `newer_than:14d`.

### 3. Gmail searches

Run ALL of these via the Gmail MCP `search_threads` tool (append the window to each):

1. Confirmations: `subject:("application received" OR "thank you for applying" OR "we received your application" OR "your application to" OR "application submitted")`
2. Interviews: `subject:(interview OR "phone screen" OR "next steps" OR "schedule a call" OR "your availability" OR assessment)`
3. Rejections: `subject:("unfortunately" OR "not moving forward" OR "other candidates" OR "position has been filled" OR "not selected")`
4. ATS/recruiter senders: `from:(greenhouse.io OR lever.co OR myworkday.com OR ashbyhq.com OR icims.com OR smartrecruiters.com OR taleo.net OR jobs-noreply@linkedin.com OR indeed.com)`
5. Per active (non-closed) job with a `companyDomain`: `from:(<companyDomain>)`

Fetch message bodies with `get_thread` only for messages that pass dedupe and matching — don't bulk-read everything.

### 4. Dedupe

Skip any message whose Gmail message ID already exists at `sweep/processed/<messageId>`. This is what makes re-runs idempotent.

### 5. Match emails to jobs

In priority order:
1. **Sender domain** equals a job's `companyDomain` (compare eTLD+1, ignore subdomains like `mail.` / `notify.`).
2. **ATS mail**: extract the company name from subject/body patterns like "your application to *Acme*", "at *Acme*", "Acme hiring team".
3. **Fuzzy company name** in subject/body: case-insensitive, strip suffixes (Inc, LLC, Corp, Co, Construction, Group, Builders) before comparing.

Unmatched **confirmation** emails likely mean an application not yet logged: propose creating a new job (status `applied`, company/title/date extracted from the email) and **ask before creating**. Other unmatched mail just goes in the summary.

### 6. Classify + transition rules

Pipeline order: `wishlist → applied → screening → interview → offer → accepted`.

- Confirmation email → `applied` (only if currently `wishlist`; otherwise activity-only).
- Screening/recruiter-call email → `screening`.
- Interview invite → `interview`. If already `interview`, do NOT change status — increment `interviewRound` and log activity only.
- Offer language → `offer`.
- Rejection language → `rejected` from ANY state.
- **Forward-only**: never move a job backward. If an email implies an earlier stage than the current one, log activity only.
- Ambiguous email → activity entry `{type:'email'}` with no status change; flag in the summary.

### 7. Write (after confirmation)

For each approved change (`<ms>` = current epoch ms):

```bash
# status change
curl -s -X PATCH "$DB/job-tracker/jobs/<id>.json" \
  -d '{"status":"interview","statusSince":<ms>,"updatedAt":<ms>}'

# interview round bump (instead of status change when already interviewing)
curl -s -X PATCH "$DB/job-tracker/jobs/<id>.json" \
  -d '{"interviewRound":<n+1>,"updatedAt":<ms>}'

# activity entry (always, for every processed email that touched a job)
curl -s -X POST "$DB/job-tracker/jobs/<id>/activity.json" \
  -d '{"ts":<ms>,"type":"status","from":"screening","to":"interview","note":"<subject> (<email date>)","by":"sweep","emailId":"<gmailMessageId>"}'
# for activity-only emails use "type":"email" and omit from/to

# mark processed (every message you acted on OR consciously classified)
curl -s -X PUT "$DB/job-tracker/sweep/processed/<gmailMessageId>.json" \
  -d '{"jobId":"<id or null>","ts":<ms>}'

# new job (only after Danzel approves) — POST returns the pushId
curl -s -X POST "$DB/job-tracker/jobs.json" -d '{"company":"...","companyDomain":"...","title":"...","category":"construction|tech","status":"applied","dateApplied":"YYYY-MM-DD","interviewRound":0,"createdAt":<ms>,"statusSince":<ms>,"updatedAt":<ms>}'

# finally
curl -s -X PUT "$DB/job-tracker/sweep/lastRun.json" -d '<ms>'
```

### 8. Summary

End with a markdown table:

| Company | Old → New | Evidence (subject, date) | Action |
|---|---|---|---|

Plus:
- Unmatched emails that looked job-related (with why they didn't match).
- **Ghost watch**: active jobs with no activity in 14+ days — suggest marking `ghosted`, never do it automatically.
- Proposed new jobs awaiting approval.
