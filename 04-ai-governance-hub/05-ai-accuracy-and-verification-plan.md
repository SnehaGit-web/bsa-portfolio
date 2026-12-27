# AI accuracy and verification plan

**Status:** the test method is built. **No accuracy results are published**, because the annotators and translator have not finished the golden set. Formal UAT has not been run.

## Golden set

The golden set is a hand-made answer key: the five frameworks turned into checks by people, in both languages.

```mermaid
flowchart LR
    A[Official text in EN and FR] --> B[Annotator 1]
    A --> C[Annotator 2]
    B --> D{Same answer?}
    C --> D
    D -->|Yes| F[Golden set]
    D -->|No| E[Third person decides] --> F
    F --> G[Score the AI, separately in EN and FR]
```

- Annotators work independently. Their agreement rate is the realistic ceiling for the AI.
- The set also records which sample systems each check applies to.
- AI-drafted wording enters only after a person approves it, and its origin is recorded.
- IDs stay frozen when clauses are renumbered.

## Seven measures

Each one is reported separately in English and French.

| ID | Measure | Question | Calculation |
|---|---|---|---|
| GOV-MET-01 | Requirement recall | Does the AI find every real requirement? | Golden requirements drafted ÷ all golden requirements |
| GOV-MET-02 | Draft precision | Does it invent any? | Drafts that match a golden requirement ÷ all drafts |
| GOV-MET-03 | Obligation accuracy | Does "must" stay "must"? | Matched drafts with the right obligation word and conditions ÷ matched drafts |
| GOV-MET-04 | Impact-mapping precision and recall | Are the right systems flagged? | Precision: correct flags ÷ all flags. Recall: correct flags ÷ all systems that should be flagged |
| GOV-MET-05 | Verdict agreement | Do reviewers agree with the draft? | Verdicts accepted unchanged ÷ all reviewed, next to agreement between two people |
| GOV-MET-06 | Calibration | Does high confidence mean usually right? | Acceptance rate in each confidence band |
| GOV-MET-07 | Speed and hardware | Can government hardware run it? | Time per assessment and hardware used, per model size |

**Worked example, with invented numbers.** The golden set has 50 requirements. The AI drafts 48, and 45 match. Of those 45, 43 keep the right obligation word.

| Measure | Result |
|---|---|
| Recall | 45 ÷ 50 = 90% |
| Precision | 45 ÷ 48 = 94% |
| Obligation accuracy | 43 ÷ 45 = 96% |

The 5 missed requirements matter most, because nobody is prompted to look for them.

**A limit of GOV-MET-05:** reviewers see the AI's verdict first and may simply agree. A weekly sample is therefore checked again by someone who cannot see it.

## Release gate

```mermaid
flowchart TD
    A[New model, prompt or policy version] --> B[Run the golden set in EN and FR]
    B --> C{Any measure below the current release, in either language?}
    C -->|Yes| D[Do not release; keep the results]
    C -->|No| E{Agreed minimum met?}
    E -->|No| D
    E -->|Yes| F[Governance officer approves the release]
```

The "agreed minimum" step is **my recommendation** (GOV-F-04). The current gate only compares with the previous release.

Passing the gate never lets the AI close a finding.

## From 22 outcomes to about 1,200 tests

```mermaid
flowchart LR
    A[22 challenge outcomes] --> B[75 testable claims] --> C[About 1,200 automated tests]
    B --> D[Expert review, real data and UAT]
```

A **claim** is one statement that can be proved or disproved. Some outcomes need several, so there are 75.

| Position | Claims | Meaning |
|---|---|---|
| Proven | 50 | An automated test passes on the current build |
| Waiting | 23 | Built, but needs real data or an outside expert |
| Cut | 2 | S3 storage and message queue, with the reason logged |
| **Total** | **75** | |

| Test type | Tool | Proves | Example |
|---|---|---|---|
| Logic, API and data | `pytest` | Rules, calculations and department isolation | A repeat sync creates no duplicate (GOV-RULE-13) |
| Browser flows | Playwright | A user can finish the task | Accept with remediation is refused without a due date (GOV-RULE-10) |
| Accessibility | axe-core | No automatically detectable WCAG fault | Every screen has zero violations (GOV-NFR-04) |
| Accuracy | Golden set | The AI's drafts are good enough | GOV-MET-01 to 07 |

Automated accessibility tools find only part of the possible problems. A person using a keyboard and screen reader still has to test the screens.

## UAT

Business users run these on the demo setup, with invented data. **Every result is blank because UAT has not been run.**

| ID | Role | Test | Expected | Function | Result |
|---|---|---|---|---|---|
| GOV-UAT-01 | Governance officer | Compare two directive versions | The renumbered clause is labelled; "should" to "must" is flagged | GOV-FR-01, GOV-FR-02 | |
| GOV-UAT-02 | Governance officer | Open the impact report | Ranked list; no-level system first; retired system absent | GOV-FR-03, GOV-FR-09, GOV-FR-10 | |
| GOV-UAT-03 | Governance lead | Confirm the plan and sync twice | One bilingual task per system; the second sync changes nothing | GOV-FR-11 | |
| GOV-UAT-04 | Reviewer | Accept with remediation, no due date | Refused | GOV-FR-19 | |
| GOV-UAT-05 | Reviewer | Accept with remediation, reason and due date | Decision logged; POA&M item created | GOV-FR-15, GOV-FR-19, GOV-FR-21 | |
| GOV-UAT-06 | Reviewer who supplied evidence | Try to decide that finding | Refused: conflict of interest | GOV-FR-18, GOV-FR-19 | |
| GOV-UAT-07 | Auditor | Verify the log | Passes | GOV-FR-20 | |
| GOV-UAT-08 | Auditor | Upload an edited copy of the log | Fails and shows where | GOV-FR-20 | |
| GOV-UAT-09 | Governance officer | Approve a draft you last edited | Refused | GOV-FR-05 | |
| GOV-UAT-10 | Any | Repeat 01 to 07 in French | All French, with no English generated text | GOV-FR-25 | |

**Cases I propose adding**

| ID | Role | Test | Expected | Function | Result |
|---|---|---|---|---|---|
| GOV-UAT-11 | Auditor | Repeat 08 in French | Same failure, explained in French | GOV-FR-25 | |
| GOV-UAT-12 | Governance officer | Repeat 09 in French | Same refusal, in French | GOV-FR-25 | |
| GOV-UAT-13 | Each role | Sign in, then try an action that belongs to another role | Refused, with no data shown | GOV-FR-22 | |
| GOV-UAT-14 | Governance lead | Publish a change that needs more hours than capacity | Waves proposed, highest impact first; the delay is logged | GOV-FR-04 | |
| GOV-UAT-15 | Reviewer | Submit a fix that passes the re-check | Closure is recommended, and the item stays open until a reviewer confirms | GOV-FR-21 | |

### Entry and exit

| Entry | Exit |
|---|---|
| Automated checks pass on the build | Every case passes in both languages, or has a logged defect with a fix date |
| The demo setup starts clean with invented data | Zero axe violations, and the manual accessibility test is done |
| Each tester has a role and the walkthrough | The governance officer and the project owner sign |

## Still needed before a pilot

| Need | Who | Unblocks |
|---|---|---|
| Agreed golden set | Two annotators and a third reviewer | GOV-MET-01 to 05 |
| French wording | Qualified translator | GOV-FR-07, GOV-FR-25 |
| Security assessment | Security assessor | Use with Protected B data |
| Manual accessibility test | Accessibility tester | GOV-NFR-04 |
| Minimum accuracy levels | Governance officer | GOV-F-04 |
