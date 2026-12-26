# Requirements and rules

ID chain: **BO** objective → **BR** business requirement → **FR** function and **RULE** → **INT** integration → **UAT** test → **DEF** defect.

## 1. Business requirements

| ID | Requirement | Objective |
|---|---|---|
| BR-01 | Every new or changed recall is captured once | BO-01 |
| BR-02 | Each recall is matched to our products, or decided by a person | BO-01, BO-02 |
| BR-03 | Every affected location gets a task with an owner and a deadline | BO-02 |
| BR-04 | Each location records what it did and how many units | BO-03 |
| BR-05 | Late work is visible and escalated | BO-04 |
| BR-06 | Store staff can report a recalled item they find | BO-03 |
| BR-07 | A recall cannot close while work is outstanding | BO-03 |
| BR-08 | People see and change only their own location's work | BO-03 |
| BR-09 | Leadership can see progress and prove what happened | BO-04 |

## 2. Functional requirements

| ID | The system shall | BR | Priority | Status |
|---|---|---|---|---|
| FR-01 | Import published recalls every day at 06:00 Eastern | BR-01 | Must | Built |
| FR-02 | Skip, update or create a case so that no recall appears twice | BR-01 | Must | Built |
| FR-03 | Retry a recall that fails to save, then pass it to a person after 3 attempts | BR-01 | Must | Built, never triggered |
| FR-04 | Load the same recalls from a backup file | BR-01 | Should | Built |
| FR-05 | Extract model codes, compare them to the catalog and record a result for each code | BR-02 | Must | Built |
| FR-06 | Let the coordinator correct and confirm a match, or close the case as no impact | BR-02 | Must | Not run end to end |
| FR-07 | Create one task per product per affected location, with a deadline | BR-03 | Must | Built |
| FR-08 | Find and create missing tasks without repeating existing ones | BR-03 | Must | Built |
| FR-09 | Require an outcome and its details before a task closes | BR-04 | Must | Built |
| FR-10 | Alert the location and coordinator once when a task is overdue | BR-05 | Must | Built |
| FR-11 | Let a manager request more time, with approval | BR-05 | Could | Next release |
| FR-12 | Provide a form to report a recalled item found | BR-06 | Must | Built |
| FR-13 | Create a task from a linked found-item report | BR-06 | Must | In release 1 design; not on the instance at last check |
| FR-14 | Refuse closure while a task or linked report is open | BR-07 | Must | Built |
| FR-15 | Limit task access to the user's own location | BR-08 | Must | Built |
| FR-16 | Show open, overdue and on-time tasks on a dashboard | BR-09 | Should | Partly: lists work, charts blocked for coordinators |
| FR-17 | Email administrators when an import fails or stops | BR-01 | Must before go-live | Next release |
| FR-18 | Re-match a recall that is republished with changes | BR-02 | Must | Built in script; alert email is next release |
| FR-19 | Email the location when a task is created, and the coordinator when the last task closes | BR-05 | Must | In release 1 design; not on the instance at last check |

## 3. Business rules

### Matching

| ID | Rule |
|---|---|
| RULE-01 | A case is Ready only if at least one model code was found and every code exactly matches an active product |
| RULE-02 | These always go to a person: no code found, any unmatched code, a difference in hyphens or spaces, a bare 4-digit code, a code shared by several of our products, or a recall listing several products |
| RULE-03 | Similar codes never match each other |
| RULE-04 | Product links confirmed by a coordinator are never changed by the system |

| Codes in the recall | Our catalog | Result |
|---|---|---|
| ABC-100 | ABC-100 | Ready |
| abc-100 | ABC-100 | Ready (case is ignored) |
| ABC-100, XYZ-200 | ABC-100 | Needs review: XYZ-200 not found |
| 7927-OZ | 7927OZ | Needs review: linked, but the format differs |
| ABC-100 | ABC-1000 | Needs review: no match |
| 1000 | 1000 | Needs review: short number |
| None found | Any | Needs review |

### Tasks for several locations

| ID | Rule |
|---|---|
| RULE-05 | A task goes to every active store and warehouse with stock above 0, the online shop if the product is sold online, and every returns center |
| RULE-06 | A location has at most one open task for the same recall and product |
| RULE-07 | Deadlines run in calendar hours from task creation: online 4, warehouse 24, store 48, returns center 48 |
| RULE-08 | Task creation is complete only when tasks created equal tasks expected, and more than 0 are expected |

**Worked example.** A recalled product becomes Ready, and tasks are created on Friday at 06:05.

| Location | Stock | Task? | Due |
|---|---|---|---|
| Online shop | Sold online | Yes | Friday 10:05 |
| East Warehouse | 200 | Yes | Saturday 06:05 |
| Store 12 | 14 | Yes | Sunday 06:05 |
| Store 31 | 0 | No | |
| Returns Center | Not counted | Yes, customers can return it anywhere | Sunday 06:05 |

Expected tasks: 4. If only 3 exist, the product shows "Partial" and names the missing location.

### Completion and closure

| ID | Rule |
|---|---|
| RULE-09 | Closing a task needs an outcome: removed or quarantined with a quantity above 0, or not found. Quantity removed cannot exceed the expected quantity |
| RULE-10 | "Not found" needs a reason, an explanation and a search date that is not in the future |
| RULE-11 | A recall cannot close while a task or a linked found-item report is open |
| RULE-12 | The overdue alert is sent once per deadline |

### Access

| ID | Rule |
|---|---|
| RULE-13 | A user reaches a task only through the group assigned to its location; coordinators and administrators reach all; auditors read all |
| RULE-14 | A found-item report can be filed only for a location the reporter belongs to |

## 4. Access rights

| Data | Store staff | Location manager | Coordinator | Auditor | Administrator |
|---|---|---|---|---|---|
| Recall cases | Read | Read | Read, change | Read | Full |
| Recall tasks | None | Own location: read, record outcome | All | Read all | Full |
| Found-item reports | Create for own store; read own | Create and read for own location | All | Read all | Full |
| Import log and retry list | None | None | None | Read | Full |
| Locations | Read | Read | Read | Read | Full |
| Products and stock | None directly | None directly | Read | Read | Full |

Recall cases are readable by every app user on purpose: they are public data, and store staff look them up. The import log and the products and stock rows are a proposed baseline, because the project documents do not state them line by line.

**Enforcement.** The server checks access through record-level access controls (ACLs) that all call one shared check. The list filter only tidies what people see; it is not the protection. The same rule covers the portal, a direct link, the REST API and attachments.

## 5. Acceptance criteria for the core functions

**FR-02, no duplicates**
- Given a recall that is saved and unchanged, when it is imported again, then it is skipped.
- Given a saved recall whose content changed on the same day, when it is imported, then the existing case is updated.

**FR-07, tasks**
- Given a matched product with stock at two stores, when the case becomes Ready, then each store has one task with a due date 48 hours later.

**FR-14, closure**
- Given one task is open, when the coordinator closes the recall, then closure is refused and the reason is shown.

**FR-15, access**
- Given a task at Store 12, when a Store 31 manager opens its direct link, then access is denied and no data is shown.

## 6. Review findings

I found these while preparing the case study. Each needs a product owner's decision.

| ID | Finding | Why it matters | Recommendation |
|---|---|---|---|
| F-01 | No deadline applies while a recall waits for review | The 4-hour online deadline starts only when tasks exist. A recalled item can stay on sale while the case sits in review. The project instance had 148 cases there | Add a review deadline and an ageing alert |
| F-02 | A failed import alerts nobody | Someone must open the log to notice | Make FR-17 a condition of go-live |
| F-03 | A task can close with fewer units than expected. RULE-09 needs only a quantity above 0 | A store expecting 14 units can record 3 and close | Require an explanation when the count is below expected |
| F-04 | Matching ignores the brand | A code identical to an unrelated product's code would go straight to Ready and pull good stock | Compare the brand; send differences to review |
| F-05 | The closure block ignores a found-item report that is not linked yet. The team moved this check to the next release | A recall could close while a store's report about it is waiting | Until then, the coordinator checks unlinked reports before closing |
| F-06 | Online and returns tasks cannot be closed as "removed". Their expected quantity is always 0, "removed" needs a quantity above 0, and it cannot exceed the expected quantity | The online manager takes a listing down but has no outcome that fits | Add a "listing removed" outcome for online, and drop the upper limit for returns centers |
| F-07 | The acceptance test for an API error still expects an administrator email, but that email moved to the next release | The test cannot pass as written | Split the test: checkpoint now, email with FR-17 |
