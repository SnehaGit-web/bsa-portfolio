# AI guardrails and templates

## What AI may do

| AI may | AI may not |
|---|---|
| Turn cleaned notes into draft requirements | Decide scope, priority or severity |
| Compare documents and list conflicts | Be quoted as a source |
| Suggest missing edge cases and tests | Report a test as passed |
| Rewrite for plain language | Receive personal, client or protected data without approval |

```mermaid
flowchart LR
    A[Remove names and client details] --> B[AI drafts]
    B --> C{Does each line point to a source?}
    C -->|No| D[Move it to the question list]
    C -->|Yes| E{Does a person accept it?}
    E -->|No| B
    E -->|Yes| F[Give it an ID and freeze it]
```

## Guardrail 1: no invented requirements

- Every drafted line quotes the note or document it came from. **No source means it is a question, not a requirement.**
- Mark what the analyst added. In [Appointly](../03-appointly/04-requirements-and-user-stories.md), 8 stories had criteria from the project and 32 were added later. The page says so.
- Check facts that can change, such as prices, licences and hosting, against a current source, and date them.
- Numbers need an origin. If there is none, write "to be measured".
- Record who accepted the draft. Legal points go to the privacy or legal lead.

## Guardrail 2: IDs are frozen

| Rule | Why |
|---|---|
| An ID never changes and is never reused | Tests, defects and emails keep pointing at the right thing |
| A removed requirement is marked "Withdrawn", with the reason | Its history stays readable |
| IDs carry no meaning that can change, such as a clause number | A renumbered policy does not break them |
| Each project has its own prefix, such as `APP` or `GOV` | IDs do not clash across projects |
| AI never renumbers | A tidy list is not worth broken links |

The third rule comes from the [AI governance hub](../04-ai-governance-hub/03-requirements-and-oscal-spec.md#business-rules). Clause-number IDs were rejected there because they break when a policy is renumbered.

**Check it by script, not by eye.** Before each review, list every ID that is used but not defined, defined twice, or has no test.

## Guardrail 3: automated checks are not UAT

| | Automated | Human UAT |
|---|---|---|
| Question | Does it do what was written? | Does it work for the job? |
| Finds | Broken rules, access leaks, missing labels | Confusing steps, wrong rules, missing cases |
| Accessibility | axe-core finds faults a tool can detect | A person uses a keyboard and screen reader |
| Exploring | No | Yes: 30 minutes with a goal and no script |
| Recorded as | Test run and build number | Named tester, date and actual result |

- Report the two separately. Never add them into one pass rate.
- "It worked in the demo" is recorded as a demo, not a UAT pass.

## Template: business case

```text
Problem:            who has it, how often, what it costs (with source)
Cost of doing nothing:
Objectives:         ID | objective | measure | baseline or "to be measured"
Options:            do nothing | use what we own | buy | build
                    for each: benefit, cost, risk, what must be true
Recommendation:     and what would change it
Scope:              in | out | later
Risks:              risk | response | owner
Privacy, language, accessibility, security:  needed? who confirms?
Plan:               milestone | done when
Decision:           approver, date, conditions
```

## Template: integration mapping

```text
ID and purpose:     INT-__            Traces to: FR-__
Systems:            source -> target      Owner of each side:
Trigger:            event or schedule     Volume:
Sign-in:            method, account, least access needed (never the secret itself)
Data location:      country and region of each side
```

| Source field | Type | Target field | Type | Change made | If missing | If invalid | Personal data? |
|---|---|---|---|---|---|---|---|
| | | | | | | | |

| Failure | What the system does | Who is told | How it recovers |
|---|---|---|---|
| Timeout or service down | | | |
| Sign-in refused | | | |
| Same record sent twice | | | |
| Write accepted but a field dropped | | | |

Real examples: [recall feed](../01-product-recall-servicenow/04-integration-spec.md) and [ServiceNow tasks](../04-ai-governance-hub/04-servicenow-and-connector-spec.md).

## Template: UAT sign-off

```text
Release and build:
Cycle and scope:
Tested by (role, date):
Scenarios:          planned __  run __  passed __  waived __
Open defects:       severity 1 __  2 __  3 __  4 __
Automated results:  reported separately, with link
Not tested:         and why
Conditions:         condition | owner | date

Decision:           [ ] Go   [ ] Go with conditions   [ ] No-go
Approver:           name, role, date
```

If "Not tested" is empty, ask again.
