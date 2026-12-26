# User story template

```text
ID and title:
Requirement:      BR-__ / FR-__
Rules:            RULE-__

As a [role], I want [action], so that [result].

Normal case
  Given [starting point], when [action], then [result someone can see].

Limit or edge case
  Given [boundary], when [action], then [result].

Failure or refusal
  Given [bad input, no access, or service down], when [action],
  then [what the user sees] and [what does not change].

Data:             fields, checks, who can see them
Tests:            UAT-__
Open decisions:   none, or D-__
```

## Weak and strong criteria

| Weak | Strong |
|---|---|
| The owner is notified quickly | Given a request pending for 12 hours, then the owner is alerted once |
| Staff cannot see other data | Given a task at Store 12, when a Store 31 manager opens its link, then access is denied and no data is shown |
| The import handles errors | Given the service returns an error, when the import runs, then the run is marked failed and the last completed date does not move |

## Ready check

- [ ] One role, one action, one result
- [ ] At least one normal, one edge and one failure case
- [ ] Every number is stated: hours, limits, attempts, retention
- [ ] No open decision
- [ ] A tester could run it without asking a question

## Done check

- [ ] Every criterion passes
- [ ] The traceability matrix is updated
- [ ] The product owner accepted it

## Traceability row

| BR | Function | Story | Rule | Integration | UAT | Status |
|---|---|---|---|---|---|---|
| BR-__ | FR-__ | US-__ | RULE-__ | INT-__ | UAT-__ | Specified / Built / Tested |

A blank cell needs a reason.
