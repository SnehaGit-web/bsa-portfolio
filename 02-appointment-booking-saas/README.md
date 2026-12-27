# Appointment-booking SaaS: business analysis case study

A multi-tenant booking product for small Canadian service businesses such as barbers, salons, vet clinics and workshops. Product, client and vendor names are removed. All test data is invented.

## The problem

Bookings arrived by phone, text and social messages. Requests reached the wrong person, two customers got the same slot, unanswered requests were forgotten, and repeat no-shows went unnoticed.

## My role

Business systems analyst. I gathered requirements through calls, email and product demos with client businesses, then wrote the requirements, business rules, traceability matrix, decision log and UAT plan.

## The core rule set

A request holds its slot and goes to one named staff member. The owner is alerted after 12 hours without a decision. The request expires at 24 hours or at the appointment start, whichever comes first.

## Where to look

| If you want to see | Open |
|---|---|
| Elicitation, scope and trade-offs | [Discovery and decision log](01-discovery-and-decision-log.md) |
| Requirements, rules, privacy law and traceability | [Requirements, rules and compliance](02-requirements-rules-and-compliance.md) |
| Test planning and ready-to-run scripts | [UAT strategy](03-uat-strategy.md) |
| Defect triage and approval | [Defect triage and sign-off](04-defect-triage-and-signoff.md) |

## Size and status

| Item | Count |
|---|---|
| Business requirements | 14 |
| User stories | 40, with Given/When/Then criteria for key stories |
| Business rules | 18 |
| Non-functional requirements | 19 |
| UAT scenarios | 16 |

- **Built:** data model and access control, availability engine, booking and decision API, scheduled jobs, email notifications, owner web app, staff portal.
- **In progress:** public booking page, staff invite page.
- **Planned:** mobile app, billing, nine languages.
- **Testing:** the 8 scenarios whose modules are built worked in development checks and demos.
- **UAT:** the formal scripts have not been run with testers. Those 8 scenarios are the first cycle.
