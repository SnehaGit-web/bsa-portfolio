# Discovery template

## Before the session

- [ ] One goal for the session, and the decision it should unlock
- [ ] The people who do the work are invited, not only their managers
- [ ] Existing forms, reports and rules read first
- [ ] Permission asked before recording or transcribing

## Questions that get real answers

| Instead of | Ask |
|---|---|
| "What do you need?" | "Show me the last time this went wrong." |
| "Is it fast enough?" | "How long did the last one take?" |
| "Who approves?" | "Who approves when that person is away?" |
| "Any exceptions?" | "Which cases do you handle outside the system?" |

## Notes

| Said by (role) | What they said | Type | Follow-up |
|---|---|---|---|
| | | Problem / Rule / Exception / Wish | |

Send a summary within one working day. **A decision counts only once it is confirmed in writing.**

## AI prompts

Clean the notes first. Then ask one thing at a time.

**1. Draft requirements**

```text
From the notes below, list each requirement as one testable sentence.
For each, quote the line it came from.
If the notes do not support it, list it under "Questions" instead.
Do not add requirements of your own.

[cleaned notes]
```

**2. Find conflicts**

```text
Compare these two documents. List every place where both cannot be true.
Quote both lines and say what a tester would be unable to check.
Do not suggest which one is right.

[document A]
[document B]
```

**3. Find gaps in a rule**

```text
For the rule below, answer: what if it is late, happens twice, fails,
or is corrected afterwards? Give one concrete example with times for
each gap. Say "covered" if the rule already handles it.

[rule]
```

**Example.** Given the rules "alert the owner after 12 hours" and "expire at 24 hours or the start time", prompt 3 should find this: a request made at 09:00 for 15:00 expires with no alert. This is a real gap from the [booking case study](../../02-appointment-booking-saas/02-requirements-rules-and-compliance.md).

## Decision log

| ID | Question | Options | Decision and reason | Owner | Date | Affects |
|---|---|---|---|---|---|---|
| D-01 | | | | | | |

Write the reason on the day. It is the part nobody can reconstruct later.
