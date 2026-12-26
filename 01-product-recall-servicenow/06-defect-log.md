# Defect log

These are real problems found during the team's trial and project testing in November 2026. I assigned the severity ratings and types afterwards, for this case study.

| Severity | Meaning |
|---|---|
| 1 Critical | Recalled stock could be missed, or a security breach |
| 2 High | A core function is wrong with no workaround |
| 3 Medium | Wrong, with a workaround |
| 4 Low | Cosmetic |

## Log

| ID | What went wrong | Found by | Severity | Type | Fix | Status |
|---|---|---|---|---|---|---|
| DEF-01 | Two imports ran on the same day. The instance was asleep at 06:00, so the late job and the catch-up check both started | Reviewing the import log, November 17 | 3 | Design | The daily job checks the log first and skips if a run exists | Closed: one run on November 17 and one on 18, with the skip logged |
| DEF-02 | The access rule for creating a recall case was wrong | Automated access tests | 2 | Configuration | Rule corrected | Closed: tests passed November 16 |
| DEF-03 | The access rule for changing the State field was wrong | Automated access tests | 2 | Configuration | Rule corrected | Closed: tests passed November 16 |
| DEF-04 | The CSV backup garbled characters in 53 of 77 rows | Trial load | 3 | Data | Switched to an Excel file with every cell stored as text | Closed: reload had no garbled text |
| DEF-05 | Marking recall number as "unique" on the form created no database rule, and a duplicate was saved | Trial | 2 | Configuration | Added a unique database index | Closed: a second insert was refused |
| DEF-06 | A second edit on the same day would be missed, because every publish time checked was midnight | Trial data review | 1 | Requirement | Added the content fingerprint | Fixed; UAT-03 still to run on the project instance |
| DEF-07 | Task creation did not start a second time for the same recall | Trial | 1 | Configuration | Changed the trigger to run on every update | Closed in the trial |
| DEF-08 | Event names over 40 characters were refused, so the events did not fire | Trial | 2 | Configuration | Shortened the names | Closed in the trial |
| DEF-09 | Dashboard charts are blocked for coordinators | Project testing | 3 | Configuration | Lists work as a workaround | **Open** |

## Root cause in detail: DEF-01

| Question | Answer |
|---|---|
| What happened? | Two imports ran on one day |
| Why? | Two jobs can start an import: the daily job and the 15-minute catch-up check |
| Why did both start? | Only the catch-up check looked at the import log first |
| Why was that missed? | The design assumed the daily job always runs on time |
| Fix | Both jobs now apply the same rule before starting |
| What if they check in the same second? | The unique index and the one-open-task rule still prevent duplicates |

The lesson for requirements: ask "what if this runs late, or twice?" for every scheduled job.

## Patterns

| Type | Count | What to change |
|---|---|---|
| Configuration | 6 | Test platform settings by trying to break them, not by reading the form |
| Design | 1 | Ask the late-or-twice question for every job |
| Data | 1 | Load a real file, with accents and symbols, in week one |
| Requirement | 1 | Profile the source data before writing the matching and update rules |
