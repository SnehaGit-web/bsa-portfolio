# Governance workflows and human decisions

The AI drafts. A person decides at every step that changes a rule, a plan or a compliance result.

## The rule-change loop

```mermaid
flowchart TD
    subgraph S1[Step 1: the rule changes]
        A[Load new policy version] --> B[Align old and new clauses]
        B --> C{Text changed?}
        C -->|Only number or typography| D[Keep the check ID; no re-review]
        C -->|Yes| E[Plain code compares obligation words: must or should]
        E --> F[AI drafts the changed checks]
        F --> G{Officer who did not last edit approves?}
        G -->|No| F
    end
    subgraph S2[Step 2: find who is affected]
        G -->|Yes| H[Impact map lists systems, such as Level II and above]
        H --> I[No impact level ranks first]
        I --> J{Lead confirms the plan?}
        J -->|Yes| K[One ServiceNow task per system]
    end
    subgraph S3[Step 3: evidence and re-check]
        K --> L[Owner submits evidence]
        L --> M[Engine drafts a verdict, confidence, clause and evidence]
    end
    subgraph S4[Step 4: decide and seal]
        M --> N{Reviewer decides}
        N -->|More evidence| L
        N -->|Accept, reject or change verdict| O[Seal in SHA-256 hash-chained log]
        N -->|Accept with remediation| P[Seal, then create OSCAL POA&M item and ServiceNow task]
        P --> Q[Fix submitted; engine re-checks]
        Q --> N
    end
    J -->|No| H
```

A passed re-check goes back to a reviewer. The proposal let it close automatically, which conflicts with GOV-RULE-01. See GOV-F-01 in the [findings](03-requirements-and-oscal-spec.md#review-findings).

### Example

The system name and data are invented.

| Step | What happens | Requirements |
|---|---|---|
| 1 | A directive update says notice "must", not "should", be given on every service channel. Plain code flags it | GOV-FR-01, GOV-FR-02, GOV-FR-05 |
| 2 | The impact map lists a Level II "Benefits Triage Assistant". Its owner gets a task | GOV-FR-03, GOV-FR-11 |
| 3 | The owner uploads online notice templates. Draft verdict: partially met, confidence 0.72, nothing found for telephone or in person | GOV-FR-14, GOV-FR-15 |
| 4 | An officer accepts with remediation, due December 25. The decision is sealed and a fix is tracked | GOV-FR-19, GOV-FR-20, GOV-FR-21 |

## Why plain code checks obligation words

| Change in the text | English | French | Result |
|---|---|---|---|
| Stronger duty | should → must | devrait → doit | Flag as an obligation change |
| Weaker duty | must → should | doit → devrait | Flag as an obligation change |
| Same duty, new number | 6.2.1 → 6.2.2 | Same | Renumbered; no re-review |
| AI draft differs from the source | Source "must", draft "should" | Same | Flag the draft for review |

The two languages can disagree. If English says "must" and French says "devrait", the hub should send both to an officer. The documents I reviewed do not cover this case, so it is recorded as GOV-F-08.

## Reviewer capacity

The hub forecasts the work **before** a new rule version is published.

```mermaid
flowchart TD
    A[New rule version ready] --> B[Count findings by impact level]
    B --> C[Hours = findings x department's recorded minutes per finding / 60]
    C --> D{Hours within department capacity?}
    D -->|Yes| E[Lead confirms one release]
    D -->|No| F[Propose waves: no level, IV and III first]
    F --> G{Lead confirms the waves?}
    G -->|Change| F
    G -->|Confirm| H[Release wave 1]
    H --> I[Queue the rest; extend due dates and log the delay]
    E --> J[Reviewers work the ranked queue]
    I --> J
    J --> K{Past due?}
    K -->|Yes| L[Escalate to the governance lead]
    K -->|No| M[Record review time for the next forecast]
```

**Worked example, with invented numbers.** A change creates 240 findings. The department's recorded rate is 15 minutes each, and it has 20 reviewer hours a week.

`240 × 15 ÷ 60 = 60 hours`, which is three weeks of capacity, so the release is staged.

| Wave | Systems | Findings | Hours |
|---|---|---|---|
| 1 | No impact level (8), Level IV (12), Level III (60) | 80 | 20 |
| 2 | Level II, first half | 80 | 20 |
| 3 | Level II, second half | 80 | 20 |

**First use:** a new department has no recorded rate. The lead enters an estimate, and the hub labels the forecast as an estimate.

## Who decides what

| Decision | Who | Cannot be |
|---|---|---|
| Approve a drafted check | Governance officer | The last person who edited it |
| Confirm the rollout plan | Governance lead | The system |
| Decide a finding | Reviewer | The person who supplied the evidence |
| Close a fix | Reviewer | The re-check on its own |
| Verify the log | Auditor | — |

**Batch approval** is allowed only for "met" findings with high confidence and low impact. Each finding still gets its own log record.

## Finding states

```mermaid
stateDiagram-v2
    [*] --> Drafted: engine writes a verdict
    Drafted --> AwaitingEvidence: reviewer asks for more
    AwaitingEvidence --> Drafted: evidence added and re-checked
    Drafted --> Decided: accept, reject or change verdict
    Drafted --> InRemediation: accept with remediation
    InRemediation --> Drafted: fix submitted and re-checked
    Decided --> [*]
```
