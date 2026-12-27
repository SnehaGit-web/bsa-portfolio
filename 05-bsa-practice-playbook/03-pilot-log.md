# Pilot log

I applied the playbook's checks to the documents from my own four projects. It has **not yet been used with a live delivery team**.

**Method:** an AI assistant compared the documents and drafted the findings, following the controls in the playbook. Each finding cites a rule or document, so a reader can check it.

## What the traceability check found

| Project | Before | Change made |
|---|---|---|
| Appointly | 6 rules or quality requirements were not traced; 4 behaviours had no UAT scenario | Traced; 4 scenarios proposed |
| Home-services marketplace | 4 of 14 functions had no story; 3 had no test | 4 stories and 7 tests added |
| Product recall | 4 functions or behaviours had no test | 4 scenarios added |

In Appointly, only 8 of 40 stories had Given/When/Then criteria. The other 32 were added, and the story template now requires three cases.

## What the review found

| Type of finding | Appointly | Recall | Marketplace | AI governance | Total |
|---|---|---|---|---|---|
| Two statements that cannot both be true | 3 | 2 | 2 | 3 | **10** |
| Rule too loose, or a missed edge case | 2 | 3 | 0 | 3 | **8** |
| Privacy, legal or consumer gap | 3 | 0 | 4 | 0 | **7** |
| No deadline, limit or alert | 1 | 2 | 2 | 1 | **6** |
| Missing requirement or test | 2 | 0 | 0 | 2 | **4** |
| **Total** | **11** | **7** | **8** | **9** | **35** |

I sorted the findings by main cause. Some fit more than one.

## What changed in the playbook

| Lesson | Example | Change |
|---|---|---|
| Documents written at different times disagree | The marketplace had two rules for proof of ownership | Question 5, and the conflict prompt |
| Waiting has no owner | A recall in review has no deadline | Question 1 |
| Silent failure | A failed recall import alerts nobody | Question 3, and a go or no-go check |
| Jobs can run twice | The recall import ran twice in one day | Question 2 |
| Provider locations are missed | Appointly promised Canadian data, but its email provider stores records in the United States | A provider check at step 4 |
| IDs clash or change | Early packs reused plain IDs such as BR-01 in every project | Guardrail 2: a prefix per project |
| Reasons fade | The Appointly log recorded the move from SMS to email without its reason, which was cost. It had to be added afterwards | "Write the reason on the day" |

## Next pilot

| Item | Plan |
|---|---|
| Where | One small change with a real team |
| Measure | Requirement defects found in UAT; stories returned during the sprint |
| Keep it if | The team wants to use it again, and at least one measure improves |
