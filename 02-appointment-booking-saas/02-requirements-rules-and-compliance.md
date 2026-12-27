# Requirements, rules and compliance

ID chain: **BO** objective → **BR** business requirement → **FR** story, **RULE** and **NFR** → **UAT** scenario.

## 1. Business requirements and traceability

| BR | Requirement | Stories | Rules | Quality requirements | UAT | Build status |
|---|---|---|---|---|---|---|
| BR-01 | A business can set itself up without help | FR-ON-01 to 07 | RULE-07, 08, 10, 16 | NFR-USE-01, I18N-01, SEC-05 | UAT-01 | Built |
| BR-02 | Owner invites and manages staff | FR-ST-01 to 05 | RULE-14, 15 | NFR-SEC-01, SEC-05 | UAT-02, 03 | Invite page in progress |
| BR-03 | Customers book without an account | FR-BK-01, 03, 05 | RULE-03 | NFR-SEC-03, PER-01 | UAT-04 | In progress |
| BR-04 | Only free slots are offered | FR-BK-02 | RULE-01, 07, 09 | NFR-PER-02 | UAT-05 | Engine built; public page in progress |
| BR-05 | No double-booking | FR-BK-04 | RULE-02 | NFR-INT-01 | UAT-06 | Built at database level |
| BR-06 | One decision owner per request | FR-DC-01, 02, 05 | RULE-03, 04, 15 | NFR-SEC-01 | UAT-07, 08 | Built |
| BR-07 | Requests escalate, then expire | FR-DC-03, 04 | RULE-05, 06 | NFR-AVL-01, OBS-01 | UAT-09 | Built |
| BR-08 | Attendance and reliability recorded | FR-SU-01 to 03 | RULE-11, 12, 13 | NFR-SEC-01 | UAT-10 | Built |
| BR-09 | Everyone is told of each change | FR-NT-01 to 04 | RULE-18 | NFR-PRV-02 | UAT-11 | Email built; push and SMS planned |
| BR-10 | Owner sees the whole business | FR-BK-06, FR-OV-01 to 03 | RULE-15 | NFR-PER-01, ACC-01 | UAT-12 | Built |
| BR-11 | Staff manage their own work | FR-ST-05, FR-SP-01 | RULE-15 | NFR-USE-01 | UAT-13 | Web built; mobile planned |
| BR-12 | Subscription controls access | FR-BL-01 to 03 | RULE-17 | NFR-INT-02 | UAT-14 | Planned |
| BR-13 | Personal data handled lawfully | FR-NT-04, FR-PR-01, 02 | RULE-12, 18 | NFR-PRV-01 to 04, SEC-02, SEC-04, AVL-02 | UAT-15 | Status to confirm |
| BR-14 | Nine languages | FR-LC-01 | None | NFR-I18N-01, ACC-01 | UAT-16 | Planned |

## 2. Business rules

| ID | Rule | Enforced by |
|---|---|---|
| RULE-01 | Pending, accepted and completed bookings block the staff member's time | Availability engine, database |
| RULE-02 | No two blocking bookings overlap for one staff member; the second gets "slot taken" | Database constraint |
| RULE-03 | A pending request is addressed to exactly one staff member | Booking creation |
| RULE-04 | The owner may decide any pending request | Role check |
| RULE-05 | A pending request alerts the owner after 12 hours | Scheduled job |
| RULE-06 | A pending request expires at 24 hours or its start time, whichever is first | Scheduled job |
| RULE-07 | A special day overrides weekly hours for that date | Availability engine |
| RULE-08 | Slot length is 15, 30, 45 or 60 minutes | Input validation |
| RULE-09 | The whole service must fit inside business hours and staff hours, outside time off | Availability engine |
| RULE-10 | Times are calculated in the business's timezone and stored in UTC | Shared convention |
| RULE-11 | The attendance prompt goes to the assigned staff member 5 minutes after start | Scheduled job |
| RULE-12 | Reliability is counted per business; other businesses never see it | Data model, access policy |
| RULE-13 | Two or more no-shows at a business show a red badge | Display rule |
| RULE-14 | Customers, staff and services are identified by ID, never by name | Data model |
| RULE-15 | Staff see only their own requests and bookings; owners see all | Access policy |
| RULE-16 | A cancellation inside the notice window is marked late; the fee is shown, not charged | Policy settings |
| RULE-17 | A business without an active subscription cannot take new bookings; its data stays readable | Subscription state |
| RULE-18 | SMS is sent only if enabled for the business and the recipient consented | Notification service |

### How the slot rules combine (RULE-01, 08, 09)

Hours 09:00 to 17:00, a 45-minute service, a 15-minute grid, one accepted booking 10:00 to 10:45.

| Start time | Offered? | Why |
|---|---|---|
| 09:15 | Yes | Ends at 10:00, exactly when the booking starts |
| 09:30 to 10:30 | No | Would overlap the booking |
| 10:45 | Yes | Starts when the booking ends |
| 16:15 | Yes | Ends at closing time |
| 16:30 | No | Would end after closing |

### Acceptance criteria for the core rules

**FR-BK-04, slot taken**
- Given two customers submit the same staff member and time, when the second request reaches the server, then it is rejected as "slot taken" and fresh slots are shown.

**FR-DC-01, accept or decline**
- Given a pending request addressed to me, when I accept, then it becomes accepted and the customer is emailed.
- Given a pending request addressed to me, when I decline, then the time is released and the customer is emailed.
- Given a request addressed to someone else, then I cannot see it or act on it.

**FR-DC-03 and FR-DC-04, escalate and expire**
- Given a request pending for 12 hours, then the owner is notified once and the request is flagged.
- Given a request still pending at 24 hours, or at its start time if earlier, then it expires, the time is released and the customer is emailed.

**FR-SU-02, reliability**
- Given a customer with 2 no-shows at this business, then a red badge shows here and no other business sees it.

## 3. Tenant isolation

The business is the tenant. Every operational record belongs to one business, and isolation is enforced in the database, not only in application code (NFR-SEC-01).

| Data | Owner | Staff member | Another business |
|---|---|---|---|
| Requests and bookings | All in own business | Own only | None |
| Client list, history and reliability | All in own business | Badge on own bookings | None |
| Staff hours and time off | All in own business | Own only | None |
| Billing | Yes | No | None |

## 4. Integrations

All calls are made from the server.

| ID | Service | Purpose | If it fails | Traces to |
|---|---|---|---|---|
| INT-01 | Payment provider | Subscription, trial, tax, invoices | Webhooks retried; repeats ignored; daily reconciliation | BR-12, NFR-INT-02 |
| INT-02 | Email provider | Codes, booking updates, invites | Retry with backoff; failure logged on the booking | BR-03, BR-09 |
| INT-03 | Push service | Alerts to owner and staff phones | Invalid tokens removed; email is the fallback | BR-09 |
| INT-04 | SMS provider | Optional reminders | Falls back to email; cost tracked per business | BR-09, RULE-18 |
| INT-05 | CAPTCHA provider | Bot protection | Booking blocked; rate limits still apply | NFR-SEC-03 |
| INT-06 | Error tracking and analytics | Monitoring | Never blocks a booking; analytics only with consent | NFR-OBS-01 |

## 5. Compliance matrix

This is analyst input to the privacy impact assessment, not legal advice. The privacy lead approves it. "Gap" means the baseline has no requirement for the obligation.

| ID | Obligation | Law | How the product responds | Traces to | Position |
|---|---|---|---|---|---|
| CMP-01 | Consent, sender identity and a working unsubscribe for commercial messages [1] | CASL | Consent record per channel and purpose; unsubscribe in every message | NFR-PRV-02, FR-NT-04, RULE-18 | Covered |
| CMP-02 | Messages that only complete or confirm an agreed transaction do not need consent, but identity and unsubscribe rules still apply [1] | CASL | Keep promotional content out of booking emails so they stay in this category | FR-NT-01 | **Clarify** in message templates |
| CMP-03 | Act on an unsubscribe without delay, at most 10 business days [2] | CASL | Opt-out exists; no time limit is specified | FR-NT-04 | **Gap** (F-07) |
| CMP-04 | The sender must be able to prove consent [3] | CASL | Consent date, purpose and withdrawal date stored | Consent record | Covered, but see F-09 |
| CMP-05 | Answer access requests in writing within 30 days [4][5] | PIPEDA, Law 25 | Export and deletion stories; "within the legal deadline" | FR-PR-01, 02, NFR-PRV-03 | **Clarify**: state 30 days |
| CMP-06 | The business stays accountable for data sent to a processor [6] | PIPEDA | Contract review of each provider | DEP-03 | Open |
| CMP-07 | Privacy assessment before personal information leaves Quebec, including to another province or a cloud provider [7] | Law 25 | Assessment planned; Canadian hosting alone does not satisfy this | NFR-PRV-01, BR-13 | Open (F-05) |
| CMP-08 | Tell people when technology is used to identify, locate or profile them [8] | Law 25 | The reliability badge evaluates behaviour and may count as profiling | RULE-13 | **Gap** (F-06) |
| CMP-09 | Report breaches with a real risk of significant harm; keep a record of every breach for 24 months [9][10] | PIPEDA | No requirement | None | **Gap** (F-07) |
| CMP-10 | Keep a register of all confidentiality incidents for 5 years [11] | Law 25 | No requirement | None | **Gap** (F-07) |

### Proposed retention

| Data | Period | Reason |
|---|---|---|
| Bookings and customers | Life of the account plus 2 years, then deleted or anonymised | Business records, disputes |
| Notification logs | 12 months | Troubleshooting, consent evidence |
| Consent records | While consent applies plus 3 years | Proof of consent |
| Closed business | Purged within 30 days | Erasure |

These are proposals for the privacy lead to approve, not legal minimums.

## 6. Baseline review findings

A consistency review of the requirements baseline found nine issues. Each needs a decision before the affected story is tested.

| ID | Finding | Example | Recommendation | Owner |
|---|---|---|---|---|
| F-01 | Short-notice requests can expire with no alert. RULE-05 waits 12 hours, but RULE-06 expires at the start time | Requested at 09:00 for 15:00 the same day. It expires at 15:00 and the owner never hears. Confirmed in a check of the built product: no alert was sent | Alert the owner at 12 hours or halfway to the start time, whichever is first | Product owner |
| F-02 | "Owners can override any staff decision" conflicts with RULE-04, which covers pending requests only | Staff declines a regular client; the owner cannot reverse it | Let the owner reopen a declined request if the slot is still free | Product owner |
| F-03 | Correcting a no-show can create an overlap. A no-show releases time, and FR-SU-03 lets the owner change it back | Marked no-show at 10:05, slot rebooked at 10:15, then corrected to "showed up" | Allow the attendance correction without re-blocking time | Engineering lead |
| F-04 | Past-due access is described two ways: blocked at once, or only after the grace period | Card fails on day 1 of a grace period | Accept bookings until the grace period ends, and restate RULE-17 | Sponsor |
| F-05 | "Personal data stays in Canada" may not hold for payment, email, push and SMS providers | An email provider processes customer addresses elsewhere | Reword to "primary storage in Canada; provider processing assessed" | Privacy lead |
| F-06 | Customers are not told that a reliability record is kept | Red badge after two no-shows | Add a notice at booking and a way to dispute the record; confirm with counsel | Privacy lead |
| F-07 | No requirement for unsubscribe timing, breach records or the incident register | See CMP-03, 09 and 10 | Add three NFRs | Privacy lead |
| F-08 | Four behaviours have no UAT scenario | Late cancellation, rescheduling, attendance correction, staff deactivation | Add UAT-17 to UAT-20 | QA lead |
| F-09 | Purging a closed business in 30 days would also delete consent evidence that should last 3 years | Complaint arrives 6 months after closure | Keep a minimal consent record outside the purge | Privacy lead |

## Sources

1. [CASL, section 6](https://laws-lois.justice.gc.ca/eng/acts/E-1.6/section-6.html) and [CRTC FAQ](https://crtc.gc.ca/eng/com500/faq500.htm)
2. [CASL, section 11](https://laws-lois.justice.gc.ca/eng/acts/e-1.6/page-2.html)
3. [CRTC guidance on implied consent](https://crtc.gc.ca/eng/com500/guide.htm)
4. [Privacy Commissioner: access to personal information](https://www.priv.gc.ca/en/privacy-topics/privacy-laws-in-canada/the-personal-information-protection-and-electronic-documents-act-pipeda/pipeda-compliance-help/pipeda-interpretation-bulletins/interpretations_05_access/)
5. [McCarthy Tétrault: Quebec's portability regime](https://www.mccarthy.ca/en/insights/blogs/techlex/quebecs-portability-regime)
6. [Privacy Commissioner: PIPEDA self-assessment tool](https://www.priv.gc.ca/en/privacy-topics/privacy-laws-in-canada/the-personal-information-protection-and-electronic-documents-act-pipeda/pipeda-compliance-help/pipeda-compliance-and-training-tools/pipeda_sa_tool_200807/)
7. [BLG: transfers of personal information outside Quebec](https://www.blg.com/insights/2022/12/cross-border-transfers-of-personal-information-outside-quebec) and [McCarthy Tétrault: Quebec privacy reform](https://mccarthy.ca/en/insights/blogs/techlex/sweeping-privacy-reform-comes-force-quebec)
8. [IAB Canada: Quebec profiling transparency guidance](https://iabcanada.com/wp-content/uploads/2022/06/IAB-Canada_BPG-Que-Profiling-Transparency-Guidance_June-2022.pdf)
9. [Privacy Commissioner: mandatory breach reporting](https://www.priv.gc.ca/en/privacy-topics/privacy-for-businesses/privacy-breaches-at-your-business/gd_pb_201810/)
10. [Breach of Security Safeguards Regulations, section 6](https://laws-lois.justice.gc.ca/eng/regulations/SOR-2018-64/section-6.html)
11. [BLG: Quebec confidentiality incidents and record-keeping](https://www.blg.com/en/insights/2022/07/update-on-new-quebec-confidentiality-incidents-and-record-keeping-requirements)
