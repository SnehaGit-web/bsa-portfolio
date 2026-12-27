# AI governance hub: one-page summary

A prototype for a Government of Canada challenge on AI governance. It finds which AI systems a policy change affects, sends tasks to their owners, and records every human decision. This page is a summary only, because the proposal is confidential.

**My role:** business analyst and developer. I gathered the requirements from the challenge notice and policy documents, and through email, calls and demos. I worked with an AI coding assistant, and every change was reviewed and tested before it was merged.

**Status:** prototype built and proposal submitted. The outcome is pending. It has run only on invented data and test accounts.

## Problem

Departments track AI compliance by hand in spreadsheets, documents and email. When a directive changes, staff must read it, work out which systems it affects, and redo each assessment.

## How it works

```mermaid
flowchart LR
    A[Policy changes] --> B[Compare old and new clauses]
    B --> C[List affected systems, highest impact first]
    C --> D[Person confirms the plan]
    D --> E[One ServiceNow task per system, in English and French]
    E --> F[AI drafts a finding with its evidence]
    F --> G[Reviewer decides and gives a reason]
    G --> H[Decision log that shows any later edit]
```

## How I made a broad brief testable

| Step | Result |
|---|---|
| Listed the outcomes in the challenge notice | 22 outcomes: 18 mandatory, 4 additional |
| Split them into claims that can be proved or disproved | 75 claims, each linked to its evidence |
| Tracked the position of each claim | 50 proven by automated tests, 23 built and waiting for real data or outside review, 2 cut with the reason recorded |
| Demoed at the end of each milestone | 13 milestones |
| Logged each decision and its reason | 185 decisions |

## Rules that mattered most

| Rule | Why |
|---|---|
| The AI drafts; a person decides | Accountability stays with people |
| The person who last edited a draft cannot approve it | Separation of duties |
| A reviewer cannot decide on evidence they supplied | Conflict of interest |
| A renumbered clause is not treated as a changed one | Avoids needless re-assessment |
| A system with no impact level is ranked first | Missing data is treated as risk |
| Every write to ServiceNow is read back | A dropped field fails the run instead of passing unnoticed |

## What is not proven

- **UAT:** 10 cases are written, and none has been run with business users.
- **French:** the wording is a draft and waits for a qualified translator.
- **Policy content:** the checks for the five Canadian frameworks wait for expert review.
- **Security and accessibility:** automated checks pass. An assessor and a manual accessibility test are still needed.

## Review findings

I found these while preparing this summary.

| Finding | Recommendation |
|---|---|
| The proposal says a fix can close automatically after a re-check, but the core rule says nothing closes without a person | Let the re-check recommend closure, and have a reviewer confirm it |
| UAT must pass in both languages, but the French case repeats only 7 of the other 9 | Add the edited-log and two-person-approval cases in French |
| Sign-in by role is in the UAT scope, but no case tests it directly | Add one case per role, including a refused action |
