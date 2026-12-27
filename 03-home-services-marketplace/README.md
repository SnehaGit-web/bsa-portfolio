# Home-services marketplace: business analysis case study

A local website where homeowners find, compare and request quotes from trade businesses, and businesses claim and manage their own listing. Product, client and people's names are removed. It is built for one Ontario region.

## The problem

Homeowners had no single, trustworthy place to find local trades. Businesses could not control what directories said about them and had no easy way to receive quote requests or collect reviews.

## My role

Business systems analyst for this case study. The project team gathered the original requirements through calls, email and demos; I did not lead that work. I organized the project's documents into one set, added the missing stories and tests, completed the traceability, and reviewed the documents for conflicts.

## Where to look

| If you want to see | Open |
|---|---|
| Scope, requirements, stories, rules and findings | [BRD and stories](01-brd-and-stories.md) |
| Data, services and what happens when they fail | [Integration spec](02-integration-spec.md) |
| Test plan, cases and traceability | [UAT and traceability](03-uat-and-rtm.md) |

## Size and status

| Item | Position |
|---|---|
| Imported listings | 894 businesses in 37 trades |
| Languages | 12 |
| Requirements | 12 business, 14 functional |
| User stories | 16, each with Given/When/Then criteria |
| Automated checks on every change | 159 unit tests and 13 browser tests |
| Accessibility | 30 pages pass an automated WCAG 2.1 AA scan. A manual keyboard and screen-reader test is still to do |
| Release status | Built and demoed. **Not live**: hosting, domain and legal review are open |
| Formal UAT | Planned. Features were approved after demos; no scripted results are on file |

## What to read first

The quote request has the one decision that changes who does the work. If a business has claimed its listing, it gets the request directly. If not, the operations team passes it on by phone. [Finding F-01](01-brd-and-stories.md#7-review-findings) shows where that manual step can still lose a customer.
