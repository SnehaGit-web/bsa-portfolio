# BSA operating playbook

A short way of working for business systems analysts, from first call to sign-off. It comes from reviewing four of my own projects. It has **not yet been used with a live delivery team**.

| File | Use it to |
|---|---|
| [01 Discovery to UAT workflow](01-discovery-to-uat-workflow.md) | Take a problem from raw notes to sign-off, with a worked example |
| [02 AI guardrails and templates](02-ai-assisted-bsa-governance-and-templates.md) | Use AI safely; copy the business case, integration and sign-off templates |
| [03 Pilot log](03-pilot-log.md) | See what these checks found, and what changed as a result |

**Working templates**

| Template | Use it to |
|---|---|
| [Discovery](templates/01-discovery.md) | Run a session and log decisions |
| [User story](templates/02-user-story.md) | Write criteria that a tester can run |
| [UAT checklist](templates/03-uat-checklist.md) | Plan, run and close a test cycle |

## Five questions for every rule

These come from the most common gaps in the pilot.

1. **What if it is late?** Who is told, and when does it stop waiting?
2. **What if it happens twice?** Or two people do it at once?
3. **What if it fails?** Who finds out without having to look?
4. **What if it is corrected afterwards?** What did the first answer already trigger?
5. **Does another document say something different?**

## Is it working?

Record a baseline on the first project, then compare.

| Measure | Shows |
|---|---|
| Requirement defects found in UAT | What analysis missed |
| Requirements with no test when UAT starts | Whether tracing is real |
| Stories returned to the analyst during a sprint | Whether the ready check works |
| Age of the oldest open decision | Where work is stuck |
