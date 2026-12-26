# UAT checklist

## 1. Before

- [ ] Automated tests pass; the build number is recorded
- [ ] Only finished features are in the cycle
- [ ] Every Must requirement has a scenario
- [ ] Testers do the real job and did not build the product
- [ ] Test data is invented and loaded, with one user per role
- [ ] Time-based rules can be tested, by moving the clock or using short limits
- [ ] The team agreed severity using examples
- [ ] The approver is named and available

## 2. Script

| Step | Action | Expected | Actual | Pass or fail |
|---|---|---|---|---|
| 1 | | | | |

Cover these for each critical flow:

- [ ] Normal path
- [ ] Refused access, including a pasted direct link
- [ ] The same action twice
- [ ] The limit itself: just before, and just after
- [ ] Another service being down
- [ ] Phone, keyboard only, and French where they apply

## 3. During

- [ ] Testers write what they saw, not what they think is wrong
- [ ] 15-minute triage each day: new, disputed, ready to retest, deferred
- [ ] The tester who found a defect retests it
- [ ] Unclear requirements go to the decision log, not the defect log

| Severity | Meaning | Action |
|---|---|---|
| 1 | Data loss, security breach or core flow blocked | Stop; triage the same day |
| 2 | Core flow wrong, no workaround | Fix before sign-off |
| 3 | Wrong, with a workaround | Fix, or defer with an owner and date |
| 4 | Cosmetic | Backlog |

## 4. Go or no-go

- [ ] Every Must scenario passed, or was waived in writing with a reason
- [ ] No open severity 1 or 2 defect
- [ ] Deferred defects have an owner and a date
- [ ] Someone is alerted when a scheduled job or integration fails
- [ ] Support knows what to check on day one
- [ ] The approver signed, with any conditions written down

**Decision:** ☐ Go  ☐ Go with conditions  ☐ No-go

## 5. After

- [ ] Each requirement defect is traced to the question that would have caught it
- [ ] One change is made to the playbook
