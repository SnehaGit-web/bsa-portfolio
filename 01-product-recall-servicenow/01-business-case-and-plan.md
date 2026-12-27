# Business case and plan

## Problem

Stores, warehouses, returns centers and the online shop each get recall instructions separately, by email and spreadsheet. Nobody can prove that every channel removed the product, so recalled items can stay on sale.

## Why it matters

| Case | What happened |
|---|---|
| TJX, 2022 | Agreed to a US$13 million civil penalty. At least 1,205 units of 21 recalled products were sold or offered after recall [1][2] |
| Best Buy, 2016 | Agreed to a US$3.8 million civil penalty. CPSC staff charged that it lacked adequate procedures to identify, quarantine and stop sales of recalled products across its channels [3] |

Both cases concern the control this project provides: knowing that every channel acted.

## Objectives

| ID | Objective | Measure |
|---|---|---|
| BO-01 | Capture every published recall once | No missed dates; zero duplicate cases |
| BO-02 | Give every affected location an owner and a deadline | Tasks created equal tasks expected, for every matched product |
| BO-03 | Prove completion before closure | Zero recalls closed with open tasks |
| BO-04 | Show who has not acted | Share of tasks closed by their deadline |

No savings figure is claimed. A real retailer would first measure coordinator hours per recall and time to remove stock.

## Options

This comparison was written for the case study.

| Option | Strengths | Weaknesses | Verdict |
|---|---|---|---|
| Keep email and spreadsheets | No build cost | No proof of completion; depends on one person | Rejected |
| Buy a recall product | Fast start, vendor support | Licence cost; must still connect to inventory and staff groups | Compare before any real rollout |
| Build a separate application | Full control | New sign-in, access model and audit trail to build and run | Rejected |
| **Build on ServiceNow** | Tasks, access control, audit history and email already exist | Needs platform skills and licences | **Chosen** |

This assumes the retailer already runs ServiceNow. If it does not, buying becomes the stronger option.

## Scope

| In release 1 | Next release | Not planned |
|---|---|---|
| Daily CPSC import and backup file | Failure emails to administrators | Customer refunds |
| Matching and coordinator review | Requests for more time | Contacting customers directly |
| Tasks, deadlines and overdue alert | Test for a recall republished with a new model | Changing stock in the inventory system |
| Found-item form, and a task created from it (task not built) | Closure check for unlinked found-item reports | |
| New-task and ready-to-close emails (not built) | Row-by-row checks on catalog import | |
| Dashboard, weekly report, access control | Smartphone layout, brand check in matching | |

The team cut scope to fit a 15-minute final presentation. The core process of import, match, assign, act and close did not change. Every cut went to a named next-release list, with its tests.

## Milestones

| Milestone | When | Done means |
|---|---|---|
| Analysis and design | Before November 2026 | Process, data model and acceptance tests written |
| Trial on a separate instance | Early November 2026 | 30 platform checks passed; live pull of 61 recalls matched the CPSC count |
| Build and test on the project instance | To mid-November 2026 | Import, tasks, access and closure working; evidence recorded |
| Rehearsal | November 18, 2026 | Critical path shown end to end |
| Next release | Not scheduled | Items above built and UAT signed off |

## Risks

| ID | Risk | Response |
|---|---|---|
| R-01 | The recall feed is unavailable | Keep the last good date, resume from it, load the backup file if urgent |
| R-02 | A wrong match pulls good stock, or a missed match leaves recalled stock on sale | Only an exact match of every code is automatic; everything else goes to a person |
| R-03 | Uncertain matches pile up in review | Set a review deadline (finding F-01) |
| R-04 | A failed import goes unnoticed | Failure email is a condition of go-live (finding F-02) |

## Using this in Canada

The project uses the U.S. feed. A Canadian retailer would need three changes:

1. **Add the Canadian feed.** The Government of Canada publishes recalls and safety alerts as open data in CSV and JSON [4].
2. **Change the unique key.** Recall number alone could clash between two countries. Use source plus recall number.
3. **Add a reporting step.** Health Canada treats a recall in another country for health or safety reasons as a reportable incident [5]. Its guidance gives two days from becoming aware to report to Health Canada and to the supplier [6]. A match to a U.S. recall could start that clock, so counsel should confirm the trigger.

## Sources

1. [CPSC: TJX agrees to pay $13 million civil penalty](https://www.cpsc.gov/Newsroom/News-Releases/2022/TJX-Agrees-to-Pay-13-Million-Civil-Penalty-for-Selling-Offering-for-Sale-and-Distributing-Recalled-Products)
2. [Federal Register notice, August 5, 2022](https://www.govinfo.gov/content/pkg/FR-2022-08-05/pdf/2022-16816.pdf)
3. [CPSC: Best Buy agrees to pay $3.8 million civil penalty](https://www.cpsc.gov/Best-Buy-Agrees-to-Pay-38-million-civil-penalty)
4. [Open Government: Recalls and Safety Alerts](https://open.canada.ca/data/en/dataset/d38de914-c94c-429b-8ab1-8776c31643e3)
5. [Health Canada: guide to mandatory reporting, section 14](https://www.canada.ca/en/health-canada/services/consumer-product-safety/legislation-guidelines/acts-regulations/canada-consumer-product-safety-act/industry/guide-mandatory-reporting-section-14.html)
6. [Health Canada: mandatory reporting video](https://www.canada.ca/en/health-canada/services/video/mandatory-reporting.html)
