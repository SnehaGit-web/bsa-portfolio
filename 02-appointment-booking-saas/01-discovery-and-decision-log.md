# Discovery and decision log

## 1. Objectives and scope

| ID | Objective | Measure |
|---|---|---|
| BO-01 | Remove double-booking | Zero overlapping bookings for one staff member |
| BO-02 | Shorten time to decision | Every request decided, escalated or expired within 24 hours, or by its start time |
| BO-03 | Reduce lost revenue from no-shows | Attendance recorded for every past booking; repeat no-shows flagged |
| BO-04 | Let a business go live without help | Sign-up, hours, services and first staff invite in one session |
| BO-05 | Run as a viable subscription | Billing status controls access automatically |
| BO-06 | Meet Canadian privacy obligations | Controls in place before launch |

**Not in release 1:** customer deposits, a cross-business marketplace, customer accounts, point of sale or payroll links, and external calendar sync.

No targets were set for conversion, activation time or no-show reduction. The sponsor sets them once there is a baseline.

## 2. Stakeholders

| Stakeholder | Main interest | Influence | How they were or will be engaged |
|---|---|---|---|
| Product sponsor | Return, launch date | High | Steering and stage-gate approval |
| Product owner | Value, scope trade-offs | High | Owns priorities; accepts each module |
| Engineering lead | Feasibility | High | Refinement and design review |
| QA lead | Testability | Medium | Refinement and UAT planning |
| Privacy and compliance lead | Lawful data use | High (veto) | Privacy impact assessment |
| Client business owners | Full calendar, fewer no-shows | High | Calls, demos, UAT |
| Staff members | Control over their own requests | Medium | Calls, demos, UAT |
| End customers | Fast, trustworthy booking | Medium | Usability tests on the booking page |

## 3. How requirements were gathered

| Technique | With whom | What it produced |
|---|---|---|
| Discovery calls | Owners and staff | Current process, pain points, must-haves |
| Email threads | Clients, product owner, privacy lead | Written confirmation of each decision |
| Product demos | Client businesses, product owner | Validated flows and change requests |
| Document analysis | Privacy guidance, provider terms | Compliance and integration requirements |

A decision made on a call or in a demo counted only once it was confirmed by email and logged.

### From problem to requirement

| What was going wrong | Requirement |
|---|---|
| Requests reached the wrong person or nobody | BR-06: one named decision owner per request |
| Two customers got the same slot | BR-05: two bookings can never hold the same time |
| Unanswered requests were forgotten | BR-07: escalate, then expire |
| Repeat no-shows went unnoticed | BR-08: record attendance, show reliability |
| No single view of the day | BR-10: dashboard, calendar and client list |

## 4. Process before and after

### Before

```mermaid
flowchart TD
    A[Customer calls, texts or messages] --> B{Who picks it up?}
    B -->|Right person| C[Check paper or shared calendar]
    B -->|Wrong person| D[Passed on by hand]
    B -->|Nobody| E[Request forgotten]
    D --> C
    C --> F{Two people booking at once?}
    F -->|Yes| G[Same slot given twice]
    F -->|No| H[Confirmed by manual text]
    H --> I[No-show not recorded]
```

### After: booking request lifecycle

```mermaid
stateDiagram-v2
    [*] --> Pending: customer requests a free slot
    Pending --> Accepted: staff or owner accepts
    Pending --> Declined: staff or owner declines
    Pending --> Pending: 12 h, owner alerted
    Pending --> Expired: 24 h or start time
    Pending --> Cancelled: any party cancels
    Accepted --> Cancelled: any party cancels
    Accepted --> Completed: showed up
    Accepted --> NoShow: did not show up
    Declined --> [*]
    Expired --> [*]
    Cancelled --> [*]
    Completed --> [*]
    NoShow --> [*]
```

Pending, Accepted and Completed block the staff member's time. Every other status releases it. Escalation is an alert and a flag, not a separate status.

## 5. Decision log

| ID | Question | Outcome | Owner | Status | Affects |
|---|---|---|---|---|---|
| D-01 | How do customers verify themselves? | One-time code by email, not SMS, because it costs less | Product owner | Decided | BR-03, RULE-18 |
| D-02 | How long may a request hold time? | Alert at 12 h; expire at the earlier of 24 h or start | Product owner | Decided | BR-07, RULE-05, RULE-06 |
| D-03 | Does a pending request block the slot? | Yes, first come, first served | Product owner | Decided | BR-05, RULE-01 |
| D-04 | Pricing model | Monthly CAD subscription, 14-day trial | Sponsor | Decided | BR-12 |
| D-05 | Where is data stored? | Canadian regions | Privacy lead | Decided | BR-13, NFR-PRV-01 |
| D-06 | How do owners and staff sign in? | Email link or code, no passwords | Engineering lead | Decided | NFR-SEC-05 |
| D-07 | Customer deposits | None, fixed amount, or percentage | Sponsor | **Open** | RULE-16 |
| D-08 | Seat pricing | Flat, tiered, or per seat | Sponsor | **Open** | BR-12 |
| D-09 | Do staff see only their own bookings? | Default applied: own only; confirm with pilot owners | Product owner | **Open** | RULE-15 |
| D-10 | Owner copies and reminder lead time | To be set | Product owner | **Open** | BR-09 |
| D-11 | Buffer between bookings | None, per service, or per staff member | Product owner | **Open** | BR-04 |
| D-12 | SMS add-on pricing | Bundle, or cost plus margin | Sponsor | **Open** | RULE-18 |
| D-13 | Legal entity, terms and privacy policy | Legal review before public beta | Sponsor | **Open** | BR-13 |
| D-14 | How does the booking page resist abuse? | Email code, CAPTCHA and rate limits | Engineering lead | Decided | NFR-SEC-03 |

A story that depends on an open decision stays out of the sprint until the decision closes.

## 6. Decision in detail: from SMS to an email code (D-01)

This change arrived mid-project. **The reason was cost:** SMS is charged per message, and an email code is a low-cost way to do the same check. The fuller comparison below was written for this case study.

| Factor | SMS code | Email code (chosen) | Customer account |
|---|---|---|---|
| Cost | Charged per message | No per-message SMS charge | No per-message SMS charge |
| Fits "book without an account" (BR-03) | Yes | Yes | No |
| Contact data collected | Phone number | Email, already needed for confirmations | Email and password |
| Main risk | Cost grows with abuse of a public form | Codes land in spam (R-02); customer does not check email (A-02) | Customers abandon booking |

**What changed as a result**

| Area | Change |
|---|---|
| Stories | FR-BK-03 now sends the code by email |
| Rules | RULE-18: SMS only when enabled for the business and the recipient has consented |
| Scope | SMS became an opt-in paid add-on (FR-NT-03) |
| Risk | R-02 added: authenticated sending domain and deliverability monitoring |
| Assumption | A-02 added: customers have and check an email address. To be tested |
