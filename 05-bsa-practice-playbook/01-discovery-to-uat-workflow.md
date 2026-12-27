# From discovery to UAT sign-off

```mermaid
flowchart LR
    A[1 Raw notes] --> B[2 Pain point to feature] --> C[3 User stories] --> D[4 Decision records] --> E[5 Traceability matrix] --> F[6 Test and sign-off]
    D -.->|a decision changes a story| C
    F -.->|a requirement defect| B
```

| Step | Output | Move on when |
|---|---|---|
| 1. Raw notes | Notes with who said it, by role | The problem is confirmed in writing |
| 2. Pain point to feature | One row per problem, with its requirement | Every requirement points to a real problem or obligation |
| 3. User stories | Given/When/Then for normal, edge and failure cases | Each story passes the [ready check](templates/02-user-story.md#ready-check) |
| 4. Decision records | Choice, reason and consequences | No story in the next sprint depends on an open decision |
| 5. Traceability matrix | Requirement to story, rule and test | No blank cell without a reason |
| 6. Test and sign-off | Automated results, UAT results, defects | The [go or no-go list](templates/03-uat-checklist.md#4-go-or-no-go) is complete |

Small change? Use steps 1, 3 and 6, and log the decision.

## One requirement, start to finish

This is a real thread from [Appointly](../03-appointly/README.md).

| Step | What it looked like |
|---|---|
| 1. Raw note | Owners said that unanswered requests were forgotten |
| 2. Feature | APP-BR-07: requests escalate, then expire |
| 3. Story | APP-FR-21: "Given a request pending for 12 hours, when the job runs, then I am alerted once and the request is flagged" |
| 4. Decision | APP-D-02: alert at 12 hours; expire at the earlier of 24 hours or the start time |
| 5. Trace | APP-BR-07 → APP-FR-21, 22 → APP-RULE-05, 06 → APP-UAT-09 |
| 6. Test | APP-UAT-09, step 4: a request that starts in 6 hours |

**What it caught:** a request made at 09:00 for 15:00 expires before the 12-hour alert. The owner never hears about it. Reading the two rules together raised the question (APP-F-01), and a check of the built product confirmed it.

## Step notes

### 1. Raw notes
- Ask for the last time it went wrong, not for a wish list.
- Send a summary within one working day.
- A decision counts only once it is confirmed in writing.

### 2. Pain point to feature

| Pain point (their words) | Who | What it costs them | Requirement | Not solving |
|---|---|---|---|---|
| | | | | |

"Not solving" is part of the answer. It stops scope growing without a decision.

### 3. User stories
- Write at least one normal, one edge and one failure case.
- State every number: hours, limits, attempts.
- Keep an open question out of the sprint.

### 4. Decision records

Use one for any choice that is hard to reverse or that someone will question later.

```text
ID and title:
Status:         Proposed / Decided / Replaced by __
Date and owner:
Context:        what forces a choice now
Options:        at least two, including "do nothing"
Decision:
Reason:         write it on the day
Consequences:   what gets better, what gets harder, what must be checked
Affects:        requirement, rule and test IDs
```

Example: [APP-D-01, from SMS to email codes](../03-appointly/01-product-decisions-and-rules.md#app-d-01-from-sms-to-email-codes).

### 5. Traceability matrix

| Requirement | Story | Rule | Integration | Automated test | UAT | Status |
|---|---|---|---|---|---|---|
| | | | | | | Specified / Built / Tested |

Check it in both directions. A requirement with no test is unproven. A test with no requirement is either a missing requirement or wasted work.

### 6. Test and sign-off
- Automated tests come first, on a recorded build.
- UAT is run by people who do the job and did not build the product.
- Results stay blank until someone runs the script.
- Sign-off names the person, the date and any conditions.

## Extra checks for Canadian enterprise and public sector

| Check | Ask at step |
|---|---|
| Does this collect, use or move personal information? Does it need a privacy impact assessment? | 1 |
| Must it work in English and French? Who approves the French? | 1 |
| Where does **each provider** store the data, not only the database? | 4 |
| Which accessibility standard applies, and who does the manual test? | 3 |
| How long are records and evidence kept? | 3 |
| Which approvals come before release, such as security or a change board? | 5 |
