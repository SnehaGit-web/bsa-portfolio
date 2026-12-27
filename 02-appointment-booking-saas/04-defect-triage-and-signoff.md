# Defect triage and sign-off

**Status: ready for cycle 1.** The logs below are empty because formal UAT has not been run. The features worked in development checks and demos, which are not recorded here as UAT passes. The calibration examples in section 2 are illustrations, not defects found in the product.

## 1. Severity

| Severity | Meaning | Response |
|---|---|---|
| 1 Critical | Data loss, security breach, double-booking, or a core flow blocked | Stop testing; triage the same day |
| 2 High | A core flow is wrong with no workaround | Fix before sign-off |
| 3 Medium | Wrong behaviour with a workaround | Fix, or defer with an owner and date |
| 4 Low | Cosmetic or wording | Backlog |

Severity describes the harm. Priority is the product owner's choice of what to fix first.

## 2. Calibration examples (illustrative)

Agree on these before testing, so everyone scores the same way.

| Example | Severity | Why |
|---|---|---|
| Two accepted bookings overlap | 1 | Breaks BO-01 |
| A staff member opens a colleague's request by link | 1 | Security breach |
| An expired request still blocks time | 2 | Core flow wrong, no workaround |
| The owner is alerted twice for one request | 3 | Wrong, but nothing is lost |
| The calendar filter resets on reload | 3 | Can be set again |
| A label is misaligned | 4 | Cosmetic |

## 3. Triage process

```mermaid
flowchart TD
    A[Tester logs the result] --> B{Can it be reproduced?}
    B -->|No| C[Return to tester for detail]
    C --> A
    B -->|Yes| D{Does it break a written requirement?}
    D -->|Yes| E[Defect: set severity]
    D -->|Requirement is unclear| F[Decision log: product owner decides]
    D -->|It is a new idea| G[Change request]
    E --> H{Severity 1 or 2?}
    H -->|Yes| I[Fix and retest in this cycle]
    H -->|No| J[Fix now or defer with owner and date]
```

**Triage meeting:** 15 minutes a day during the cycle, with the test lead, engineering and the product owner. Order: new severity 1 and 2, disputed severity, fixes ready to retest, deferrals.

## 4. Execution log

| Scenario | Build | Tester | Date | Result | Defect IDs | Retest result |
|---|---|---|---|---|---|---|
| UAT-01 | | | | Not run | | |
| UAT-03 | | | | Not run | | |
| UAT-07 | | | | Not run | | |
| UAT-08 | | | | Not run | | |
| UAT-09 | | | | Not run | | |
| UAT-10 | | | | Not run | | |
| UAT-12 | | | | Not run | | |
| UAT-13 | | | | Not run | | |

Results: Passed, Failed, Blocked or Not run. A scenario passes only when every step matches.

## 5. Defect log

| ID | Found in | Traces to | Summary | Expected | Actual | Severity | Type | Owner | Status | Fixed in build | Retested by |
|---|---|---|---|---|---|---|---|---|---|---|---|
| DEF-01 | | | | | | | | | | | |

- **Type:** requirement, design, code, data or environment. "Requirement" defects show what the analysis missed and feed the practice playbook.
- **Status:** New, Triaged, In fix, Ready to retest, Closed, Deferred.

## 6. Closing summary

| Measure | Result |
|---|---|
| Scenarios planned / run / passed | 8 / – / – |
| Defects by severity (1 / 2 / 3 / 4) | – / – / – / – |
| Defects deferred, with owner and date | – |
| Requirement defects | – |
| Tester comments on ease of use | – |

## 7. Sign-off

**Release under test:** ________  **Cycle:** 1, owner and staff core

- [ ] Every scenario passed, or was waived in writing
- [ ] No severity 1 or 2 defect is open
- [ ] Deferred defects have an owner and a date
- [ ] Known limits and open findings (F-01 to F-09) were reviewed

**Decision:** ☐ Accepted  ☐ Accepted with conditions  ☐ Rejected

Conditions or waivers: ________________________________

| Role | Name | Date | Signature |
|---|---|---|---|
| Product owner (approver) | | | |
| Test lead | | | |
| Engineering lead | | | |
