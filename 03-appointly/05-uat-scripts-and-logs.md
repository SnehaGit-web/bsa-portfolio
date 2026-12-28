# UAT scripts, defect triage and logs

**Status: ready for cycle 1.** The logs are empty because formal UAT has not been run. The features worked in development checks and demos, which are not recorded here as UAT passes. The examples in section 4 are illustrations, not defects found in the product.

## 1. Test data

All invented.

| Item | Value |
|---|---|
| Business A | "Test Studio North", America/Toronto, open 09:00 to 17:00, 15-minute slots |
| Business B | "Test Studio South", used only to check isolation |
| Staff at A | Staff 1, Staff 2, Staff 3 |
| Service | "Standard service", 45 minutes, performed by all three |
| Customer 1 | Same test email at Business A and B, no history |
| Customer 2 | One earlier no-show at Business A |

## 2. Cycle 1 scripts

Test leads create pending requests through the API or test data, so cycle 1 does not depend on the public page.

### APP-UAT-01 Sign up and onboard

| Step | Action | Expected |
|---|---|---|
| 1 | Sign up with a new email and confirm it | Onboarding opens |
| 2 | Enter name, category, address, timezone and link name | Saved |
| 3 | Set Monday to Friday 09:00 to 17:00 and close one date | Both saved |
| 4 | Add a 45-minute service and choose 15-minute slots | Both saved |
| 5 | Finish | Dashboard shows the business with its hours, service and booking link |

Ask the tester: did you need help at any point? (APP-BO-04)

### APP-UAT-03 Staff cannot see others' requests

Setup: one pending request for Staff 1, one for Staff 2.

| Step | Action | Expected |
|---|---|---|
| 1 | Sign in as Staff 1 and open requests | Only Staff 1's request is listed |
| 2 | Open the calendar and appointments | Nothing for Staff 2 |
| 3 | Paste the direct link to Staff 2's request | Access refused, no details shown |

### APP-UAT-07 Accept and decline

Setup: requests at 10:00 and 13:00 for Staff 1.

| Step | Action | Expected |
|---|---|---|
| 1 | Accept the 10:00 request | Status is accepted; customer receives a confirmation email |
| 2 | Decline the 13:00 request | Status is declined; customer receives a decline email |
| 3 | As owner, start a new booking for Staff 1 | 13:00 is offered; 10:00 is not |

### APP-UAT-08 Owner decides instead

Setup: one pending request for Staff 2.

| Step | Action | Expected |
|---|---|---|
| 1 | As owner, open the request and choose "Decide myself" | Accept and decline are offered |
| 2 | Accept | Status is accepted, and the record shows the owner decided |
| 3 | Sign in as Staff 2 | The booking shows as accepted and cannot be decided again |

### APP-UAT-09 Alert and expiry

| Step | Action | Expected |
|---|---|---|
| 1 | Create a request for 3 days ahead; advance to just before 12 hours | No alert |
| 2 | Advance past 12 hours | Owner alerted once; request flagged; status still pending |
| 3 | Advance past 24 hours | Status is expired; slot offered again; customer emailed |
| 4 | Create a request that starts in 6 hours; advance past its start | Expired at start time. **Record whether the owner was ever alerted (APP-F-01)** |

### APP-UAT-10 Reliability badge

Setup: Customer 2 has one no-show and an accepted booking at Business A that started 5 minutes ago.

| Step | Action | Expected |
|---|---|---|
| 1 | As the assigned staff member, open the attendance prompt and choose "No-show" | Status is no-show; count is 2 |
| 2 | As owner of A, open the client record | Red badge |
| 3 | As owner of B, add a customer with the same email | No badge and no history |

### APP-UAT-12 Walk-in booking

Setup: Staff 1 has an accepted booking from 10:00 to 10:45.

| Step | Action | Expected |
|---|---|---|
| 1 | As owner, book Customer 1 with Staff 1 | 09:15 and 10:45 are offered; 09:30 to 10:30 are not |
| 2 | Choose 10:45 and save | Booking created |
| 3 | Check the dashboard, calendar, appointments and client record | The same time, service and staff member in all four |

### APP-UAT-13 Hours and time off

Setup: Staff 3 has no bookings on the test date.

| Step | Action | Expected |
|---|---|---|
| 1 | As Staff 3, add time off from 13:00 to 15:00 | Saved |
| 2 | As owner, start a booking for Staff 3 that day | 12:15 and 15:00 are offered; nothing in between |
| 3 | As Staff 3, change the finish time to 16:00 | The last start offered is 15:15 |

## 3. Severity

| Severity | Meaning | Response |
|---|---|---|
| 1 Critical | Data loss, security breach, double-booking, or a core flow blocked | Stop testing; triage the same day |
| 2 High | A core flow is wrong with no workaround | Fix before sign-off |
| 3 Medium | Wrong behaviour with a workaround | Fix, or defer with an owner and date |
| 4 Low | Cosmetic or wording | Backlog |

Severity describes the harm. Priority is the product owner's choice of what to fix first.

## 4. Calibration examples (illustrative)

Agree on these before testing, so everyone scores the same way.

| Example | Severity | Why |
|---|---|---|
| Two accepted bookings overlap | 1 | Breaks APP-BO-01 |
| A staff member opens a colleague's request by link | 1 | Security breach |
| An expired request still blocks time | 2 | Core flow wrong, no workaround |
| The owner is alerted twice for one request | 3 | Wrong, but nothing is lost |
| The calendar filter resets on reload | 3 | Can be set again |
| A label is misaligned | 4 | Cosmetic |

## 5. Triage process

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

## 6. Execution log

| Scenario | Build | Tester | Date | Result | Defect IDs | Retest result |
|---|---|---|---|---|---|---|
| APP-UAT-01 | | | | Not run | | |
| APP-UAT-03 | | | | Not run | | |
| APP-UAT-07 | | | | Not run | | |
| APP-UAT-08 | | | | Not run | | |
| APP-UAT-09 | | | | Not run | | |
| APP-UAT-10 | | | | Not run | | |
| APP-UAT-12 | | | | Not run | | |
| APP-UAT-13 | | | | Not run | | |

Results: Passed, Failed, Blocked or Not run. A scenario passes only when every step matches.

## 7. Defect log

| ID | Found in | Traces to | Summary | Expected | Actual | Severity | Type | Owner | Status | Fixed in build | Retested by |
|---|---|---|---|---|---|---|---|---|---|---|---|
| DEF-01 | | | | | | | | | | | |

- **Type:** requirement, design, code, data or environment. "Requirement" defects show what the analysis missed and feed the practice playbook.
- **Status:** New, Triaged, In fix, Ready to retest, Closed, Deferred.

## 8. Closing summary

| Measure | Result |
|---|---|
| Scenarios planned / run / passed | 8 / – / – |
| Defects by severity (1 / 2 / 3 / 4) | – / – / – / – |
| Defects deferred, with owner and date | – |
| Requirement defects | – |
| Tester comments on ease of use | – |

## 9. Sign-off

**Release under test:** ________  **Cycle:** 1, owner and staff core

- [ ] Every scenario passed, or was waived in writing
- [ ] No severity 1 or 2 defect is open
- [ ] Deferred defects have an owner and a date
- [ ] Known limits and open findings (APP-F-01 to APP-F-11) were reviewed

**Decision:** ☐ Accepted  ☐ Accepted with conditions  ☐ Rejected

Conditions or waivers: ________________________________

| Role | Name | Date | Signature |
|---|---|---|---|
| Product owner (approver) | | | |
| Test lead | | | |
| Engineering lead | | | |
