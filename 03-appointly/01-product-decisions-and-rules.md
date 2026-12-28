# Product decisions and rules

## Objectives

| ID | Objective | Measure |
|---|---|---|
| APP-BO-01 | Remove double-booking | No overlapping bookings for one staff member |
| APP-BO-02 | Shorten time to decision | Every request decided, escalated or expired within 24 hours, or by its start time |
| APP-BO-03 | Reduce lost revenue from no-shows | Attendance recorded for every past booking |
| APP-BO-04 | Let a business go live without help | Sign-up, hours, services and first invite in one session |
| APP-BO-05 | Run as a viable subscription | Billing status controls access automatically |
| APP-BO-06 | Meet Canadian privacy obligations | Controls in place before launch |

**Not in release 1:** customer deposits, a cross-business marketplace, customer accounts, point of sale or payroll links, and external calendar sync.

The sponsor sets targets for conversion and no-show reduction once there is a baseline.

## From problem to requirement

| What owners described | Requirement |
|---|---|
| Requests reach the wrong person or nobody | APP-BR-06: one named decision owner |
| Two customers get the same slot | APP-BR-05: time can never be held twice |
| Unanswered requests are forgotten | APP-BR-07: escalate, then expire |
| Repeat no-shows go unnoticed | APP-BR-08: record attendance |
| No single view of the day | APP-BR-10: dashboard, calendar and clients |

| Technique | With whom | What it produced |
|---|---|---|
| Discovery calls | Owners and staff | Current process, problems, must-haves |
| Email | Clients, product owner, privacy lead | Written confirmation of each decision |
| Product demos | Client businesses, product owner | Validated flows and change requests |
| Document analysis | Privacy guidance, provider terms | Compliance and integration needs |

A decision made on a call or in a demo counted only once it was confirmed by email and logged.

## Booking request lifecycle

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

Pending, accepted and completed bookings block time. Every other status releases it.

## Decision log

| ID | Question | Outcome | Owner | Status | Affects |
|---|---|---|---|---|---|
| APP-D-01 | How do customers verify themselves? | One-time code by email, not SMS, because it costs less | Product owner | Decided | APP-FR-15, APP-RULE-18 |
| APP-D-02 | How long may a request hold time? | Alert at 12 h; expire at the earlier of 24 h or start | Product owner | Decided | APP-RULE-05, APP-RULE-06 |
| APP-D-03 | Does a pending request block the slot? | Yes, first come, first served | Product owner | Decided | APP-RULE-01 |
| APP-D-04 | Pricing model | Monthly CAD subscription, 14-day trial | Sponsor | Decided | APP-BR-12 |
| APP-D-05 | Where is data stored? | Canadian regions; see the limits in APP-F-05 | Privacy lead | Decided | APP-NFR-06 |
| APP-D-06 | How do owners and staff sign in? | Email link or code, no passwords | Engineering lead | Decided | APP-NFR-05 |
| APP-D-07 | Customer deposits | None, fixed amount, or percentage | Sponsor | **Open** | APP-RULE-16 |
| APP-D-08 | Seat pricing | Flat, tiered, or per seat | Sponsor | **Open** | APP-BR-12 |
| APP-D-09 | Do staff see only their own bookings? | Default: own only; confirm with pilot owners | Product owner | **Open** | APP-RULE-15 |
| APP-D-10 | Owner copies and reminder lead time | To be set | Product owner | **Open** | APP-BR-09 |
| APP-D-11 | Buffer between bookings | None, per service, or per staff member | Product owner | **Open** | APP-BR-04 |
| APP-D-12 | SMS add-on pricing | Bundle, or cost plus margin | Sponsor | **Open** | APP-RULE-18 |
| APP-D-13 | Legal entity, terms and privacy policy | Legal review before public beta | Sponsor | **Open** | APP-BR-13 |
| APP-D-14 | How does the booking page resist abuse? | Email code, CAPTCHA and rate limits | Engineering lead | Decided | APP-NFR-03 |
| APP-D-15 | Where are free slots calculated? | One shared engine for web, mobile and server | Engineering lead | Decided | APP-BR-04 |
| APP-D-16 | Is SMS on by default? | No. A platform admin turns it on per shop | Product owner | Decided | APP-FR-29, APP-RULE-18 |
| APP-D-17 | What can staff do offline? | Proposed: read the saved schedule only | Product owner | **Open** | APP-FR-42 |

APP-D-15 to 17 were written up for this case study. The first two record choices already made for the product. For APP-D-17, the code already works as proposed, but the product owner has not approved it.

A story that depends on an open decision stays out of the sprint until the decision closes.

### APP-D-01: from SMS to email codes

**Context:** the booking page is public, so anyone can ask for a code. SMS is charged per message.

**Decision:** send the code by email. Cost was the reason.

| Factor | SMS code | Email code (chosen) | Customer account |
|---|---|---|---|
| Cost | Charged per message | No per-message SMS charge | No per-message SMS charge |
| Book without an account | Yes | Yes | No |
| Data collected | Phone number | Email, already needed for confirmations | Email and password |
| Main risk | Abuse of a public form costs money | Code lands in spam; customer does not check email | Customers give up |

**Consequences:** SMS became an opt-in add-on (APP-D-16). Email delivery became critical, so the sending domain must be authenticated and monitored. The assumption that customers check email must be tested with real customers. Email also brought a data location question (APP-F-05).

### APP-D-15: one shared availability engine

**Context:** customers, owners and staff all need to see the same free slots, on web and mobile.

**Decision:** one pure function calculates slots. It takes hours, special days, time off, services and bookings, and returns start times. It reads no database and no clock, so the same input always gives the same answer.

**Consequences:** every screen agrees, and edge cases such as daylight saving are tested once. The engine cannot stop two people booking at the same moment, so the database must also refuse overlaps (APP-RULE-02).

### APP-D-17: offline mobile schedule

**Context:** staff may lose signal at work. A saved copy can be out of date.

**Proposal:** show the last saved schedule with its time, and refuse every change until the phone reconnects. The code keeps the copy for 24 hours. A queued "accept" could confirm a slot that has already expired. Saved customer data is removed at sign-out.

## Business rules

| ID | Rule | Enforced by |
|---|---|---|
| APP-RULE-01 | Pending, accepted and completed bookings block the staff member's time | Availability engine, database |
| APP-RULE-02 | No two blocking bookings overlap for one staff member; the second gets "slot taken" | Database constraint |
| APP-RULE-03 | A pending request is addressed to exactly one staff member | Booking creation |
| APP-RULE-04 | The owner may decide any pending request | Role check |
| APP-RULE-05 | A pending request alerts the owner after 12 hours | Scheduled job |
| APP-RULE-06 | A pending request expires at 24 hours or its start time, whichever is first | Scheduled job |
| APP-RULE-07 | A special day overrides weekly hours for that date | Availability engine |
| APP-RULE-08 | Slot length is 15, 30, 45 or 60 minutes | Input validation |
| APP-RULE-09 | The whole service must fit inside business hours and staff hours, outside time off | Availability engine |
| APP-RULE-10 | Times are calculated in the business's timezone and stored in UTC | Shared convention |
| APP-RULE-11 | The attendance prompt goes to the assigned staff member 5 minutes after start | Scheduled job |
| APP-RULE-12 | Reliability is counted per business; other businesses never see it | Data model, access policy |
| APP-RULE-13 | Two or more no-shows at a business show a red badge | Display rule |
| APP-RULE-14 | Customers, staff and services are identified by ID, never by name | Data model |
| APP-RULE-15 | Staff see only their own requests and bookings; owners see all | Access policy |
| APP-RULE-16 | A cancellation inside the notice window is marked late; the fee is shown, not charged | Policy settings |
| APP-RULE-17 | A business without an active subscription cannot take new bookings; its data stays readable | Subscription state |
| APP-RULE-18 | SMS is sent only if it is on for the business, the recipient consented and the number is valid | Notification service |

### How the slot rules combine

Hours 09:00 to 17:00, a 45-minute service, 15-minute slots, one accepted booking 10:00 to 10:45.

| Start time | Offered? | Why |
|---|---|---|
| 09:15 | Yes | Ends at 10:00, exactly when the booking starts |
| 09:30 to 10:30 | No | Would overlap the booking |
| 10:45 | Yes | Starts when the booking ends |
| 16:15 | Yes | Ends at closing time |
| 16:30 | No | Would end after closing |

## Keeping businesses apart

`tenant_id` marks which business owns each row. The database enforces access, so a mistake in a screen cannot expose another shop's data.

| Data | Owner | Staff member | Another business |
|---|---|---|---|
| Requests and bookings | All in own business | Own only | None |
| Clients, history and reliability | All in own business | Badge on own bookings | None |
| Staff hours and time off | All in own business | Own only | None |
| Billing | Yes | No | None |

This simplified example shows the pattern. It is not the product's code. I ran it on PostgreSQL 16 with the [pgTAP checks in the UAT plan](03-uat-plan-and-test-strategy.md#database-access-tests-with-pgtap), and all five pass.

```sql
create extension if not exists btree_gist;

alter table booking enable row level security;
alter table booking force row level security;

-- Owners read every booking in their business; staff read only their own.
create policy booking_read on booking for select using (
  exists (
    select 1 from membership m
    where m.tenant_id = booking.tenant_id
      and m.user_id   = auth.uid()
      and (m.role = 'owner' or m.staff_id = booking.staff_id)
  )
);

-- Two bookings that block time can never overlap for one staff member.
alter table booking add constraint booking_no_overlap
  exclude using gist (
    staff_id with =,
    tstzrange(starts_at, ends_at, '[)') with &&
  ) where (status in ('pending', 'accepted', 'completed'));
```

## Review findings

Each finding needs a decision before the affected story is tested.

| ID | Finding | Example | Recommendation | Owner |
|---|---|---|---|---|
| APP-F-01 | Short-notice requests can expire with no alert, because APP-RULE-05 waits 12 hours but APP-RULE-06 expires at the start time | Requested at 09:00 for 15:00 the same day. **Confirmed in a check of the built product: no alert was sent** | Alert at 12 hours or halfway to the start time, whichever is first | Product owner |
| APP-F-02 | "Owners can override any staff decision" conflicts with APP-RULE-04, which covers pending requests only | Staff declines a regular client; the owner cannot reverse it | Let the owner reopen a declined request if the slot is still free | Product owner |
| APP-F-03 | Correcting a no-show can create an overlap | Marked no-show at 10:05, slot rebooked at 10:15, then corrected to "showed up" | Correct the attendance without blocking the time again | Engineering lead |
| APP-F-04 | Past-due access is described two ways: blocked at once, or after the grace period | Card fails on day 1 of a grace period | Accept bookings until the grace period ends, and restate APP-RULE-17 | Sponsor |
| APP-F-05 | "Personal data stays in Canada" is not true for email or SMS | Resend stores account data and email records in the United States | Reword the promise, and assess each provider before launch. See [where data goes](02-canadian-privacy-and-compliance.md#where-data-goes) | Privacy lead |
| APP-F-06 | Customers are not told that a reliability record is kept | Red badge after two no-shows | Add a notice at booking and a way to dispute the record; confirm with counsel | Privacy lead |
| APP-F-07 | Nothing covers unsubscribe timing, breach records or the incident register | See APP-CMP-03, 09 and 10 | Add three quality requirements | Privacy lead |
| APP-F-08 | Four behaviours have no UAT scenario | Late cancellation, rescheduling, attendance correction, staff deactivation | Add APP-UAT-17 to 20 | QA lead |
| APP-F-09 | Purging a closed business in 30 days would also delete consent evidence that should last 3 years | Complaint arrives 6 months after closure | Keep a minimal consent record outside the purge | Privacy lead |
| APP-F-10 | The widget and offline schedule are built and have automated tests, but the baseline has no approved story or UAT scenario for them | The team cannot say what "accepted" means for either one | Approve APP-FR-41 and 42, and APP-UAT-21 and 22, or remove both from release 1 | Product owner |
| APP-F-11 | Nothing says what happens to future bookings when a staff member is deactivated | Staff 2 leaves with five bookings next week | Block deactivation until each future booking is moved or cancelled | Product owner |
