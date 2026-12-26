# BSA operating playbook

A short way of working for business systems analysts, from first call to sign-off. It comes from reviewing four projects. The [pilot log](pilot-log.md) shows what that review found.

| Template | Use it to |
|---|---|
| [Discovery](templates/01-discovery.md) | Run a session, use AI safely, log decisions |
| [User story](templates/02-user-story.md) | Write criteria that a tester can run |
| [UAT checklist](templates/03-uat-checklist.md) | Plan, run and close a test cycle |

## The flow

| Stage | Output | Move on when |
|---|---|---|
| 1. Discover | Problem, measure of success, stakeholders | The sponsor agrees the problem in writing |
| 2. Decide | Decision log | Nothing in the next sprint depends on an open decision |
| 3. Specify | Rules, stories, data and integration needs | Each story passes the ready check |
| 4. Trace | Matrix from requirement to test | No requirement lacks a story or a test |
| 5. Test | UAT results and defects | Exit criteria are met or waived in writing |
| 6. Learn | One change to this playbook | The change is logged |

Small change? Use stages 2, 3 and 5 only.

## Five questions for every rule

These come from the most common gaps in the pilot.

1. **What if it is late?** Who is told, and when does it stop waiting?
2. **What if it happens twice?** Or two people do it at once?
3. **What if it fails?** Who finds out without having to look?
4. **What if it is corrected afterwards?** What did the first answer already trigger?
5. **Does another document say something different?**

## Using AI

| AI may | AI may not |
|---|---|
| Turn cleaned notes into draft requirements | Decide scope, priority or severity |
| Compare documents and list conflicts | Be quoted as a source |
| Suggest missing edge cases and tests | Report a test as passed |
| Rewrite for plain language | Receive personal, client or protected data without approval |

**Three controls**

- **Clean first.** Remove names, contact details and client identifiers. Use only tools your organization has approved.
- **Check the source.** Every AI-drafted item points to a line in the notes or a document. No source means it is a question, not a requirement.
- **A person accepts it.** Record who. Legal points go to the privacy or legal lead.

## Extra checks for Canadian enterprise and public sector

| Check | Ask at stage |
|---|---|
| Does this collect, use or move personal information? Does it need a privacy impact assessment? | 1 |
| Must it work in English and French? Who approves the French? | 1 |
| Which accessibility standard applies, and who does the manual test? | 3 |
| Which approvals come before release, such as security or a change board? | 4 |
| How long are records and evidence kept? | 3 |

## Is it working?

Record a baseline on the first project, then compare.

| Measure | Shows |
|---|---|
| Requirement defects found in UAT | What analysis missed |
| Requirements with no test, when UAT starts | Whether tracing is real |
| Stories returned to the analyst during a sprint | Whether the ready check works |
| Age of the oldest open decision | Where work is stuck |
