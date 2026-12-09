# Job Tracker

A simple, single-page tracker for job applications, plus a set of Claude skills that find jobs, tailor your CV, apply and keep the tracker up to date for you.

## 1. The tracker page

Open the GitHub Pages link for this repo (https://jayz141.github.io/job-tracker-template/), or download `index.html` and open it in your browser.

- **+ Add application** – company, role, location, salary, date, link, next step and notes.
- **Update** on any card – change the status, next step or notes, or delete it.
- Tap a number at the top to filter by status; search and sort below it.
- Cards still on "Applied" after two weeks get a follow-up nudge.

### Your data

Everything is saved **only in your own browser on your own device**. Nothing is uploaded anywhere, and nobody else who opens the page can see your applications.

That also means clearing your browser data, or switching device or browser, starts you from empty. Use **Export backup** regularly to download a `.json` copy, and **Import backup** to restore it.

## 2. Claude skills

This repo is also a Claude plugin marketplace with two plugins:

| Plugin | Skills | What it does |
|---|---|---|
| `job-tracker` | `track-applications` | Logs each application with what you actually submitted, updates statuses from recruiter emails, lists follow-ups, gives you a weekly check-in and exports a backup file for the tracker page. |
| `proficiently` | `setup`, `job-search`, `tailor-resume`, `cover-letter`, `apply`, `network-scan`, `jobsearch-telegram` | Finds matching jobs, tailors your CV and cover letter, and fills in Greenhouse, Lever and Workday forms. A bundled copy of [Proficiently's open-source skills](https://github.com/proficientlyjobs/proficiently-claude-skills) (MIT). |

### Install

**Claude Code CLI**

```bash
claude plugin marketplace add https://github.com/jayz141/job-tracker-template.git
claude plugin install job-tracker@job-tracker-kit
claude plugin install proficiently@job-tracker-kit
```

**Claude desktop app**

Download this repo as a ZIP (**Code → Download ZIP**), then upload `plugins/job-tracker` and `plugins/proficiently` as plugins.

### A typical loop

1. `/proficiently:setup` – once: your CV, preferences and a short work-history interview.
2. `/proficiently:job-search` – find roles that match.
3. `/proficiently:tailor-resume` and `/proficiently:cover-letter last` – for a role you like.
4. `/proficiently:apply last` – fill in the form.
5. `/job-tracker:track-applications log` – record exactly what was sent.
6. `/job-tracker:track-applications update` – every day or two, pick up replies.
7. `/job-tracker:track-applications export` – then **Import backup** on the tracker page to see it all.

The skills keep your data in a `.proficiently/` folder on your own computer. Don't commit that folder, or any backup file, to a public repo.

## Credits and licence

`plugins/proficiently/` is © Proficiently, MIT licence – see `THIRD_PARTY_NOTICES.md`.
