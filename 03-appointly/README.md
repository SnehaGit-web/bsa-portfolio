# Appointly: appointment booking for small Canadian businesses

A booking product for barbers, salons, vet clinics and workshops. Each business gets its own booking page, staff portal and private data. All test data here is invented.

**My role:** business systems analyst. I gathered requirements through calls, email and product demos with client businesses, then wrote the requirements, business rules, traceability, decision log and UAT plan.

**Status:** built and tested in CI, before launch. Stripe, Twilio and email have been tested with mocks or a local mailbox, not live accounts. There are no live customers, and **formal UAT has not been run.**

## The problem

Bookings arrived by phone, text and social messages. Requests reached the wrong person, two customers got the same slot, unanswered requests were forgotten, and repeat no-shows went unnoticed.

## The core rule set

A request holds its slot and goes to one named staff member. The owner is alerted after 12 hours. The request expires at 24 hours or at the appointment start, whichever comes first.

## Platform

```mermaid
flowchart LR
    C[Customer] --> W[Web: booking page and widget]
    O[Owner] --> W
    O --> M[Mobile app]
    S[Staff] --> M
    S --> W
    W --> E[Shared rules and availability engine]
    M --> E
    E --> D[(PostgreSQL: one private space per business)]
    D --> J[Scheduled jobs: alert, expire, attendance]
    J --> N[Email, push, optional SMS]
```

| Part | Technology | Status |
|---|---|---|
| Web: owner app, staff portal | Next.js 16, TypeScript 6, hosted on Vercel | Built |
| Web: public booking page | Next.js 16 | Built |
| Booking widget | Pop-up button or embed on the shop's own website | Built; story awaits approval (APP-F-10) |
| Mobile app | Expo SDK 58, 33 screens | Built; not yet run on a phone or TestFlight |
| Offline schedule | Saved on the phone for 24 hours, read only | Built; story awaits approval (APP-F-10) |
| Input checks | Zod 4: 9 schema files, about 128 schemas | In use on every API request and response |
| Data and access control | Supabase PostgreSQL with row-level security | Built |
| Email to customers | Resend | Built; tested with a mock and local mailbox |
| Alerts to staff and owners | In-app and Expo Push | Built; push not yet proven on a phone |
| SMS | Twilio, off unless a platform admin turns it on for the shop | Built; tested with a mock |
| Subscription billing | Stripe | Built; tested with a mock |
| Nine languages | English, French, Spanish, Portuguese, Polish, Arabic, Hindi, Tamil, Chinese | Built; machine-drafted, needs native review |
| Tests | pgTAP for the database, Playwright for browser flows | In use in CI |

I checked these labels against the code on `main` in December 2026. The [automated evidence](03-uat-plan-and-test-strategy.md#automated-evidence) names the tests.

## Documents

| File | Contents |
|---|---|
| [01 Product decisions and rules](01-product-decisions-and-rules.md) | Discovery, decision log, 18 rules, findings |
| [02 Privacy and compliance](02-canadian-privacy-and-compliance.md) | Where data goes, PIPEDA, CASL, Law 25, languages |
| [03 UAT plan and test strategy](03-uat-plan-and-test-strategy.md) | Cycles, scenarios, database and browser tests, sign-off gate |
| [04 Requirements and user stories](04-requirements-and-user-stories.md) | 14 requirements, 40 stories with Given/When/Then |
| [05 UAT scripts and logs](05-uat-scripts-and-logs.md) | Ready-to-run scripts, triage, logs, sign-off form |

## Traceability index

`APP-BO` objective → `APP-BR` requirement → `APP-FR` story → `APP-RULE` and `APP-NFR` → `APP-UAT` scenario. `APP-D` is a decision, `APP-CMP` an obligation, `APP-INT` an outside service and `APP-F` a finding.

| Requirement | Stories | Rules | Quality | UAT | Build |
|---|---|---|---|---|---|
| APP-BR-01 | APP-FR-01, 02, 03, 04, 05, 06, 07 | APP-RULE-07, 08, 10, 14, 16 | APP-NFR-05, 17 | APP-UAT-01, 05, 17 | Built |
| APP-BR-02 | APP-FR-08, 09, 10, 11 | APP-RULE-09 | APP-NFR-01, 05 | APP-UAT-02, 05, 13, 20 | Built |
| APP-BR-03 | APP-FR-13, 15, 17 | APP-RULE-16 | APP-NFR-03, 12 | APP-UAT-04, 17 | Built |
| APP-BR-04 | APP-FR-14 | APP-RULE-01, 07, 09 | APP-NFR-13 | APP-UAT-05 | Built |
| APP-BR-05 | APP-FR-16 | APP-RULE-02 | APP-NFR-10 | APP-UAT-06 | Built in the database |
| APP-BR-06 | APP-FR-19, 20, 23 | APP-RULE-02, 03, 04, 15 | APP-NFR-01 | APP-UAT-03, 07, 08, 18 | Built |
| APP-BR-07 | APP-FR-21, 22 | APP-RULE-05, 06 | APP-NFR-14, 19 | APP-UAT-09 | Built |
| APP-BR-08 | APP-FR-24, 25, 26 | APP-RULE-11, 12, 13 | APP-NFR-01 | APP-UAT-10, 19 | Built |
| APP-BR-09 | APP-FR-27, 28, 29 | APP-RULE-11, 18 | APP-NFR-07 | APP-UAT-07, 09, 11 | Built; two differences, [listed here](03-uat-plan-and-test-strategy.md#where-the-code-and-the-stories-differ) |
| APP-BR-10 | APP-FR-18, 31, 32, 33 | APP-RULE-01, 12, 14, 15 | APP-NFR-12, 16 | APP-UAT-12 | Built |
| APP-BR-11 | APP-FR-12, 34 | APP-RULE-15 | APP-NFR-17 | APP-UAT-13 | Built; phone run pending |
| APP-BR-12 | APP-FR-35, 36, 37 | APP-RULE-17 | APP-NFR-11 | APP-UAT-14 | Built; tested with a mock |
| APP-BR-13 | APP-FR-30, 38, 39 | APP-RULE-18 | APP-NFR-02, 04, 06, 07, 08, 09, 15 | APP-UAT-11, 15 | To confirm |
| APP-BR-14 | APP-FR-40 | None | APP-NFR-18, 16 | APP-UAT-16 | Built; native review pending |

"Built" means built and tested in CI. It does not mean accepted in UAT.

APP-UAT-17 to 22 are proposed and not yet approved. The proposed stories APP-FR-41 and 42 are not in this index.
