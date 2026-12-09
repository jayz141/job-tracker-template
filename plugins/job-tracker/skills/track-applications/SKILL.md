---
name: track-applications
description: Keep a job-application tracker up to date. Use when the user applies to a job, hears back from an employer or recruiter, asks what's still in play or what to follow up, wants a weekly job-search check-in, or wants a backup file for the Job Tracker web page.
argument-hint: "log <job URL> | update | follow-ups | weekly | export"
---

# Track Applications

Keeps one tracker of every job application: what was sent, how each form was answered, what happened next, and what to do now. It works alongside the `proficiently` skills (job-search, tailor-resume, cover-letter, apply) and produces a backup file that the Job Tracker web page (`index.html` in this repo) can import.

It came out of a real entry-level IT job search: 120+ applications in about two months across company career sites, agencies and job boards. The rules below are the lessons from that search.

## Quick start

- `/job-tracker:track-applications log https://...`: record an application you just sent, or one the `apply` skill just submitted.
- `/job-tracker:track-applications update`: check the inbox and job boards for replies, then update statuses.
- `/job-tracker:track-applications follow-ups`: list applications that need a nudge or an action from the user.
- `/job-tracker:track-applications weekly`: weekly check-in on progress against the user's target.
- `/job-tracker:track-applications export`: write a backup `.json` file for the web page's **Import backup** button.

## Where the data lives

Use the same data folder as the proficiently skills (`shared/references/data-directory.md` in that plugin): `.proficiently/` in the working folder, otherwise `~/.proficiently/`. If neither exists, create `.proficiently/` in the working folder and tell the user. Never use an ephemeral session folder: ask the user to pick a persistent folder first.

The tracker is `DATA_DIR/tracker.json`, in the same shape the web page exports:

```json
{
  "exportedOn": "YYYY-MM-DD",
  "jobs": [
    {
      "id": "company-role-slug",
      "num": 1,
      "company": "Company (or 'Agency name (agency) - client description')",
      "role": "Exact job title from the ad",
      "location": "City, hybrid 3 days",
      "salary": "As advertised, or 'Not stated (asked £33k)'",
      "appliedOn": "YYYY-MM-DD",
      "status": "toapply | applied | screening | interview | offer | rejected | noreply | withdrawn",
      "confirmation": "What proved it was sent, e.g. 'Greenhouse thank-you page' or a reference number",
      "nextStep": "The one thing that happens next, with a date if known",
      "notes": "What the role needs, how screening questions were answered, which CV was used",
      "link": "https://job ad URL",
      "updatedAt": "ISO timestamp"
    }
  ]
}
```

`num` only goes up and is never reused, so APP-012 always means the same application. Keep one entry per application: a second application to the same company for a different role is a new entry.

## Logging an application (`log`)

1. Get the posting: from the URL, the most recent `DATA_DIR/jobs/` folder, or the open browser tab.
2. Fill every field. Agency ads: put the agency in `company` with the client described the way the ad describes it, e.g. `Hays (agency) - financial services client`.
3. Record **what was actually submitted**, not what was planned:
   - the salary expectation given, the notice period, and the start date;
   - every yes/no screening answer that might come up at interview (years of experience, on-call, shifts, weekend rota, days in the office, travel, driving licence);
   - which CV and cover letter went in (the job folder name);
   - the confirmation shown (thank-you page, email, reference number).
4. Only mark an entry `applied` once there is a confirmation. If the user still has to do something (make an account, sign a declaration, answer questions that ban AI-written text), set `toapply` and say exactly what is left in `nextStep`.
5. If a form was answered wrongly, say so in `nextStep` (e.g. "Answered No to driving licence by mistake: correct it if they call") so the user is ready for the call.

## Honest-application rules

These apply whenever this skill, or the `apply` skill, fills in a form for the user:

- Never claim experience, certifications or tools the user doesn't have. If a role is a stretch, apply honestly and note `Stretch: wants X` in `notes`.
- Freelance or self-employed work counts as experience only if the user agrees. Note how it was described so they can explain it at interview.
- Ask the user before answering anything about right to work, nationality or immigration, criminal records, health or disability, and before signing any declaration. Default diversity and equal-opportunities questions to "Prefer not to say" unless the user has chosen otherwise.
- If a form says AI-written answers are not allowed, stop. Prepare the CV, set the entry to `toapply`, and hand the questions back to the user.
- Don't create accounts on employer portals, accept terms, or opt into talent pools or job alerts without the user's OK.
- Respect the user's deal-breakers from `preferences.md` (for example: no gambling companies, a maximum commute, no driving between sites). If a role breaks one after applying, mark it `withdrawn` with the reason, and offer to draft a polite withdrawal message without sending it.

## Updating from replies (`update`)

1. Search the user's email (use a mail connector if one is connected; otherwise ask the user to paste messages) for replies since the last update, from the companies, agencies and applicant tracking systems in the tracker (Greenhouse, Lever, Workday, Ashby, Pinpoint, Teamtailor, Workable, SmartRecruiters, Reed, LinkedIn…).
2. Match each message to an entry by company, agency, role title or reference. If unsure, ask rather than guess.
3. Update `status`, `nextStep` and `updatedAt`, and add one dated line to `notes`, e.g. `Rejected 14 Oct: online assessment below benchmark`.
   - Interview invitation: `interview`, with date, time, format and interviewer names and roles in `nextStep`.
   - Recruiter call or screening questions: `screening`, with the deadline.
   - "Role filled", "not progressing", "other candidates": `rejected`. Keep any "can reapply after…" or "kept on file" detail.
   - "Delayed until the new year": keep `applied`, note the delay.
   - A second rejection for an entry that's already rejected: add the note only.
4. Report back in a few lines: new interviews first, then actions with deadlines, then rejections as a count. Rejections are normal: report them plainly, without drama.

## Follow-ups (`follow-ups`)

List, most urgent first:

- **Actions with deadlines:** screening questions, assessments, interviews to confirm, temp roles (which move within a day or two).
- **`toapply` entries:** what the user has to do for each.
- **Stale applications:** `applied` for 14+ days with no reply. Suggest a short follow-up only where there is a named recruiter or agency contact. Don't chase the same person twice within a week.
- After 30+ days with no reply, offer to mark the entry `noreply`.

Draft follow-up messages for the user to send. Never send them yourself.

## Weekly check-in (`weekly`)

Cover: applications sent this week against the user's weekly target (ask once and store it in `preferences.md`), replies received, interviews coming up, current response rate, and one concrete suggestion. For example, if stretch roles keep getting rejected, shift effort to true entry-level and agency roles. Keep it to one screen.

## Export (`export`)

Write `DATA_DIR/job-tracker-backup-YYYY-MM-DD.json` in the format above. Tell the user to open the Job Tracker page and use **Import backup**. Importing replaces what's saved in that browser, so tell them to export from the page first if they've edited there.

## Privacy

The tracker holds personal details: salary expectations, right-to-work answers, recruiter names, email addresses. Keep it in `DATA_DIR`. Never commit `tracker.json` or a backup file to a repository, and never paste it into a public page. If the user asks to share their tracker, offer an export with `notes`, `confirmation` and `nextStep` removed.
