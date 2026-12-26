# UAT and traceability

**Status: planned.** Features were approved after demos, but no scripted UAT results are on file.

## 1. Plan

| Item | Detail |
|---|---|
| Purpose | Confirm that homeowners, businesses and operations staff can complete real tasks |
| Testers | One homeowner, one claimed business, one operations team member |
| Coordinator | Business systems analyst |
| Approver | Platform owner |
| Devices | Phone, tablet and desktop |
| Entry | Automated tests pass; accessibility scan is clean; F-01, F-03 and F-04 are decided |
| Exit | Every Must case passes; no open severity 1 or 2 defect; platform owner signs |

Severity levels and the triage process are the same as in the [booking case study](../02-appointment-booking-saas/04-defect-triage-and-signoff.md).

## 2. Test cases

UAT-20 to UAT-26 were added for this case study.

| ID | Traces to | Scenario | Expected result | Priority |
|---|---|---|---|---|
| UAT-01 | FR-01 | Search a trade with a local postal code | Matching businesses are listed | Must |
| UAT-02 | FR-01 | Use each of the 8 sort options | The order is right each time | Should |
| UAT-03 | FR-02 | Open a listing | Hours, rates, services and reviews show | Must |
| UAT-04 | FR-04 | Claim a listing with proof | Claim is pending; operations is emailed | Must |
| UAT-05 | FR-04 | Sign up under 18 | Refused | Must |
| UAT-06 | FR-05 | Approve a claim | Owner has control; documents are gone | Must |
| UAT-07 | FR-05 | Reject a claim | Owner is emailed the reason; documents are gone | Must |
| UAT-08 | FR-06 | Submit a quote with, then without, an email | Both saved; confirmation sent only for the first | Must |
| UAT-09 | FR-07 | Send a quote to a claimed and an unclaimed business | First reaches the business; second reaches operations | Must |
| UAT-10 | FR-08 | Review from the invitation email | Review appears on the page | Must |
| UAT-11 | FR-08 | Submit a review that looks like spam | Held, not published | Must |
| UAT-12 | FR-10 | Staff sign-in without the second step | No access | Must |
| UAT-13 | FR-10 | Approve a claim, then open the audit log | Decision and name are recorded | Must |
| UAT-14 | FR-11 | View ads on desktop, tablet and phone | Right banner in each place | Should |
| UAT-15 | FR-11 | Scroll an ad into view, then use the site switch | One view counted; all ads stop | Should |
| UAT-16 | FR-12 | Ask an unclear, then a clear question | Follow-up question first; then real listings only | Must |
| UAT-17 | FR-12 | Ask while the AI service is off | Keyword search answers | Must |
| UAT-18 | FR-14 | Use key pages in each of the 12 languages | No untranslated labels; choice is kept | Should |
| UAT-19 | NFR accessibility | Search and request a quote by keyboard and screen reader | Both can be completed | Must |
| UAT-20 *(added)* | FR-03 | Register; search before and after approval | Hidden, then visible | Must |
| UAT-21 *(added)* | FR-09 | Change hours; then try another business's profile link | Public page updates; access refused | Must |
| UAT-22 *(added)* | FR-13 | Share a business page; open the sitemap | Preview is right; approved page is listed | Should |
| UAT-23 *(added)* | FR-07, F-01 | Operations cannot reach an unclaimed business | Limit applies; the customer is told | Must |
| UAT-24 *(added)* | FR-05 | Two people claim the same listing | One approved after a call; the other rejected with a reason | Must |
| UAT-25 *(added)* | FR-08 | Open a review link twice, and after 14 days | Clear message; no second review | Must |
| UAT-26 *(added)* | FR-08 | Unsubscribe, then have a business invite again | No email is sent | Must |

UAT-23 cannot pass until F-01 is decided and built.

### Example script: UAT-24

Setup: one unclaimed listing with a phone number the tester controls, and two test accounts.

| Step | Action | Expected |
|---|---|---|
| 1 | Account A claims the listing with proof | Claim A is pending |
| 2 | Account B claims it and enters a different phone number | Claim B is pending |
| 3 | Operations opens both claims | Both show; each document view is logged |
| 4 | Operations calls the number on the listing | The tester confirms Account A |
| 5 | Operations approves A and rejects B with a reason | A controls the listing; B is emailed the reason |
| 6 | Operations reopens both claims | No documents remain; the decisions are in the audit log |

## 3. Traceability

In the original matrix, FR-02, 03, 09, 13 and 14 were missing. FR-03, 09, 13 and 14 had no story, and FR-03, 09 and 13 had no test. This version closes those gaps.

| BR | Function | Story | Rule | Integration | UAT |
|---|---|---|---|---|---|
| BR-01 | FR-01 Search and sort | US-01, 02 | RULE-01 | INT-02 | UAT-01, 02 |
| BR-01 | FR-02 Business page | US-02 | None | None | UAT-03 |
| BR-02 | FR-03 Import and registration | US-13 | RULE-01 | INT-01, 02 | UAT-20 |
| BR-03 | FR-04 Claim a listing | US-03 | RULE-02, 03 | INT-03 | UAT-04, 05 |
| BR-03, 11 | FR-05 Decide a claim | US-04 | RULE-02, 03, 04, 09 | INT-03 | UAT-06, 07, 24 |
| BR-04 | FR-06 Quote request | US-05 | RULE-09 | INT-02, 03 | UAT-08 |
| BR-04 | FR-07 Quote routing | US-06 | RULE-05 | INT-03 | UAT-09, 23 |
| BR-05 | FR-08 Reviews | US-07, 08 | RULE-06, 07 | INT-03 | UAT-10, 11, 25, 26 |
| BR-06 | FR-09 Business dashboard | US-14 | None | None | UAT-21 |
| BR-07, 11 | FR-10 Operations console | US-08, 11, 12 | RULE-06 | None | UAT-12, 13 |
| BR-08 | FR-11 Advertising | US-09 | RULE-08, 10 | INT-05 | UAT-14, 15 |
| BR-09 | FR-12 Help assistant | US-10 | None | INT-04 | UAT-16, 17 |
| BR-10 | FR-13 Brand and sharing | US-15 | None | None | UAT-22 |
| BR-12 | FR-14 Languages | US-16 | None | None | UAT-18 |
| BR-01, 04 | Accessibility, WCAG 2.1 AA (quality requirement) | US-01, 05 | None | None | UAT-19 |

## 4. Change log

Real requests from the project. Each was agreed before building.

| ID | Source | Request | Affects | Outcome |
|---|---|---|---|---|
| CR-001 | Demo screenshot | Add sorting to search results | FR-01 | Accepted |
| CR-002 | Demo screenshot | Logo colours do not match the brand file | FR-13 | Accepted |
| CR-003 | Demo screenshot | No ads on phones or tablets | FR-11 | Accepted |
| CR-004 | Demo screenshot | Ask for documents when someone claims a listing | FR-04, FR-05 | Accepted; led to RULE-03 |
| CR-005 | Compliance checklist | Add privacy, copyright, consumer and security requirements | FR-10, BR-11 | Accepted after sign-off |

## 5. Sign-off

**Release under test:** ________  **Dates:** ________

- [ ] Every Must case passed or was waived in writing
- [ ] No severity 1 or 2 defect is open
- [ ] Findings F-01 to F-08 were reviewed
- [ ] Legal review is complete

**Decision:** ☐ Accepted  ☐ Accepted with conditions  ☐ Rejected

| Role | Name | Date | Signature |
|---|---|---|---|
| Platform owner (approver) | | | |
| Operations lead | | | |
| Test coordinator | | | |
