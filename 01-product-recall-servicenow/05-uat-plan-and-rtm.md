# UAT plan and traceability

**Status:** the team ran system and acceptance checks in November 2026. Formal UAT with business users has not been run, and nobody has signed off. Section 5 separates what has evidence from what does not.

## 1. Entry and exit criteria

**Entry**
- Automated access and import tests pass on the build under test.
- Products, locations, stock and one user per role are loaded.
- The features under test are built. Next-release features are left out of the cycle, not failed.

**Exit**
- Every Must scenario passed, or was waived in writing by the product owner.
- No open severity 1 or 2 defect.
- FR-17 (failure email) is delivered or its manual daily check is accepted.
- The sign-off in section 7 is complete.

## 2. Automated or manual

| Automated with ServiceNow's test framework (ATF) | Manual |
|---|---|
| Access: 5 tests, each run as a different user | Two imports at the same time |
| Import and matching: 1 test on prepared data | API failure, oversized window, backup file |
| | Overdue alert, task recovery, closure refusal |
| | Whether a store manager can follow the task without help |

Automated tests use prepared data and never call the live API, so an outage cannot fail them.

## 3. Test scenarios

| ID | Scenario | Expected result | Priority | Method |
|---|---|---|---|---|
| UAT-01 | Import a new recall | One case is created | Critical | ATF |
| UAT-02 | Import the same recall again | Skipped; no duplicate | Critical | ATF, manual |
| UAT-03 | Import a recall that changed the same day | Existing case updated | Critical | ATF |
| UAT-04 | Every model code matches | All products linked; Ready | Critical | ATF |
| UAT-05 | One code does not match | Needs review; the code is named | Critical | ATF |
| UAT-06 | No model code in the text | Needs review; reason shown | Critical | ATF |
| UAT-07 | One recall covers several products | One task per product per eligible location | Critical | Manual |
| UAT-08 | Task creation stops part-way | Missing tasks created; none repeated | Critical | Manual |
| UAT-09 | Two imports run at once | No duplicate case or open task | High | Manual |
| UAT-10 | Manager opens another store's task | Denied by portal, link, API and attachment | Critical | ATF, manual |
| UAT-11 | Close a recall with an open task | Refused, with the reason | Critical | ATF |
| UAT-12 *(next release)* | Close with a request for more time pending | Refused | High | ATF |
| UAT-13 | Report a found item | Coordinator links it; the store gets a task | High | Manual |
| UAT-14 *(next release)* | A recall is republished with a new model | Product linked, tasks created, coordinator emailed | High | ATF, manual |
| UAT-15 | The API returns an error | Run fails and the date is held. Administrator email joins this test with FR-17 (finding F-07) | High | Manual |
| UAT-16 | A window exceeds the record limit | Split and completed, or stopped with the date held | High | Manual |
| UAT-17 | Load the backup file after an API run | Same results; 0 created | High | Manual |
| UAT-18 | A task passes its deadline | One alert; no repeat | High | Manual |
| UAT-19 | The 06:00 import has not run when the 15-minute check runs | One import starts; nothing more once a run exists | High | Manual |
| UAT-20 *(next release)* | A request for more time is approved, then another is rejected | Deadline moves only on approval; manager told | High | Manual |
| UAT-21 *(added)* | Coordinator confirms an uncertain match | Case becomes Ready; tasks are created | Critical | Manual |
| UAT-22 *(added)* | Close a task with details missing; then close one as each location type | Refused until complete; every location type has an outcome that fits (finding F-06) | High | ATF, manual |
| UAT-23 *(added)* | Compare dashboard totals with the task list | Totals agree for coordinator and auditor | Medium | Manual |
| UAT-24 *(added)* | A task is created; later the last task closes | Location is emailed, then the coordinator; one email each | High | Manual |

The team's release 1 plan had 17 tests. I added UAT-21 to UAT-24 because their requirements had no test.

### Example script: UAT-10

Setup: one open task at Store 12. Tester signs in as the Store 31 manager.

| Step | Action | Expected |
|---|---|---|
| 1 | Open My Tasks | Store 12's task is not listed |
| 2 | Paste the task's direct link | Access denied; no recall or quantity shown |
| 3 | Request the task through the REST API | No record returned |
| 4 | Open the direct link to its attachment | Access denied |
| 5 | Sign in as the Store 12 manager and open the task | Task opens and can be updated |

## 4. Traceability

| BR | Functions | Rules | Integration | UAT | Defects |
|---|---|---|---|---|---|
| BR-01 | FR-01, 02, 03, 04, 17 | None | INT-01, 02 | UAT-01, 02, 03, 09, 15, 16, 17, 19 | DEF-01, 04, 05, 06, 08 |
| BR-02 | FR-05, 06, 18 | RULE-01 to 04 | INT-01 | UAT-03, 04, 05, 06, 14, 21 | DEF-06 |
| BR-03 | FR-07, 08 | RULE-05 to 08 | None | UAT-07, 08, 09 | DEF-07 |
| BR-04 | FR-09 | RULE-09, 10 | None | UAT-22 | None |
| BR-05 | FR-10, 11, 19 | RULE-12 | None | UAT-18, 20, 24 | None |
| BR-06 | FR-12, 13 | RULE-14 | None | UAT-13 | None |
| BR-07 | FR-14 | RULE-11 | None | UAT-11, 12 | None |
| BR-08 | FR-15 | RULE-13, 14 | None | UAT-10 | DEF-02, 03 |
| BR-09 | FR-16 | None | None | UAT-23 | DEF-09 |

## 5. Evidence so far

| Position | Scenarios | Evidence |
|---|---|---|
| **Evidence recorded** | UAT-01 | First import on the project instance read 95 recalls |
| | UAT-02 | A repeat run created 0 |
| | UAT-09 | Two jobs started together left one task per location; the database refused a second copy of a recall number |
| | UAT-17 | Backup load after an API run created 0 |
| | UAT-19 | The catch-up check started an import on November 17. After the fix for DEF-01, each day had one run |
| **Partly evidenced** | UAT-10 | Five automated access tests passed on November 16 |
| | UAT-15 | A run failed with HTTP 404 on November 13; the next run re-read the same dates and succeeded. The email is next release |
| | UAT-16 | A run stopped on a single-day limit on November 14. A split window is not evidenced here |
| | UAT-04, 05, 06 | Passed in a desk test of 12 controlled cases, outside ServiceNow |
| **No evidence on file** | UAT-03, 07, 08, 11, 18, 21, 22, 23 | To run in the UAT cycle |
| **Blocked, not built** | UAT-13, 24 | Wait for FR-13 and FR-19 |
| **Next release** | UAT-12, 14, 20 | Left out of this cycle |

## 6. Recommendation

**Not ready for go-live.** Import, duplicate control and access have evidence. Five things come first: the unbuilt Must items (FR-13 and FR-19), an outcome that fits online and returns tasks (F-06), the failure email (FR-17), the coordinator review path (UAT-21), and the scenarios with no evidence.

## 7. Sign-off

**Release under test:** ________  **Dates:** ________

- [ ] Every Must scenario passed or was waived in writing
- [ ] No severity 1 or 2 defect is open
- [ ] Findings F-01 to F-07 were reviewed
- [ ] Support checks in the integration spec have an owner

**Decision:** ☐ Accepted  ☐ Accepted with conditions  ☐ Rejected

Conditions: ________________________________

| Role | Name | Date | Signature |
|---|---|---|---|
| Product owner (approver) | | | |
| Recall coordinator | | | |
| Compliance lead | | | |
| Test lead | | | |
