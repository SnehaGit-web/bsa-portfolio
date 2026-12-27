# RecallSync Pro: product recall response on ServiceNow

RecallSync Pro turns each public product recall into owned, dated tasks for every affected store, warehouse, returns center and online channel. A recall cannot be closed while a location still has an open task.

The retailer, its locations and its people are fictional. The recall feed is the real public feed from the U.S. Consumer Product Safety Commission (CPSC).

## My role

This was the final capstone project of a ServiceNow training program, built by a team of four. I owned the project and its architecture, gathered the requirements, and was the developer for the CPSC integration and security. I also built the automated tests, the overdue notification and the found-item form. My teammates built the other parts. I edited the team's documents into this case study and added the review findings.

## Where to look

| If you want to see | Open |
|---|---|
| Problem, options, scope and milestones | [Business case and plan](01-business-case-and-plan.md) |
| The process before and after | [Process flows](02-process-flows.md) |
| Requirements, rules and access rights | [Requirements and rules](03-requirements-and-rules.md) |
| API design, field mapping and error handling | [Integration spec](04-integration-spec.md) |
| Test plan, traceability and evidence | [UAT plan and traceability](05-uat-plan-and-rtm.md) |
| Real defects and how they were fixed | [Defect log](06-defect-log.md) |

## What was built

| Area | Status |
|---|---|
| Daily import, duplicate control, backup file load | Built and tested |
| Matching recalls to the product catalog | Built and tested on controlled data |
| Task creation for each location, with recovery | Built |
| Location-only access | Built; automated tests pass |
| Closure block and overdue alert | Built |
| Retry of a recall that fails to save | Built; never triggered on the project instance |
| Coordinator review of an uncertain match | Designed; not yet run end to end |
| Automatic task from a found-item report | In release 1 design; not on the instance at last check |
| New-task and ready-to-close emails | In release 1 design; not on the instance at last check |
| Failure emails to administrators | Moved to the next release |
| Requests for more time | Moved to the next release |

## Results from the project instance

- 18 import runs: 16 succeeded, 1 failed and 1 stopped. The run after the failure re-read the same dates and succeeded.
- The first import read 95 recalls in seven date windows.
- Loading the backup file after an API run created no duplicates.
- The automated access tests found two permission gaps. Both were fixed and the tests now pass.
