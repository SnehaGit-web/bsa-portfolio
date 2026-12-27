# UAT strategy

**Status: planned.** The 8 cycle 1 scenarios worked in development checks and demos. The scripts below have not been run step by step with testers, so no UAT results are recorded.

## 1. Purpose

Automated tests show the product does what was specified. UAT checks that a shop owner and staff can run a working day with it, and that the rules match how they work.

## 2. Test cycles

Testing follows what is built, so testers are never asked to test unfinished pages.

| Cycle | Scenarios | Starts when |
|---|---|---|
| 1. Owner and staff core | UAT-01, 03, 07, 08, 09, 10, 12, 13 | Modules are built: ready once entry criteria pass |
| 2. Customer booking and invites | UAT-02, 04, 05, 06 | Public booking and invite pages are finished |
| 3. Launch readiness | UAT-11, 14, 15, 16, and proposed 17 to 20 | SMS, billing, privacy tools and languages are finished |

## 3. Roles

| Role | Who | Responsibility |
|---|---|---|
| Test lead | Business systems analyst | Plan, scripts, briefing, triage, reporting |
| Testers | 1 acting owner and 1 to 2 acting staff who did not build the product | Run scripts, record actual results |
| Fixer | Engineering | Fix and note the build number |
| Approver | Product owner | Accept, accept with conditions, or reject |

Cycle 1 is a small internal cycle. The launch pilot is larger: at least one owner and one staff member from each of the four business types.

## 4. Entry and exit criteria

**Entry**
- Automated tests pass on the build under test, and the build number is recorded.
- Test data in section 6 is loaded.
- F-01 to F-03 are decided, or testers are told the current behaviour is known.
- There is a way to advance the clock for UAT-09.

**Exit**
- Every scenario in the cycle has passed, or the sponsor has waived it with a written reason.
- No open severity 1 or 2 defect.
- Every fix is retested by the tester who found the defect.
- The product owner has signed off.

**Suspend testing if** a severity 1 defect appears, the environment is down for half a day, or test data is corrupted.

## 5. Scenario list

| ID | Scenario | Actor | Traces to | Risk | Cycle |
|---|---|---|---|---|---|
| UAT-01 | Sign up, onboard, see the dashboard | Owner | BR-01 | High | 1 |
| UAT-02 | Invite a staff member who joins | Owner, staff | BR-02 | High | 2 |
| UAT-03 | Staff cannot see another person's requests | Staff | BR-02, RULE-15 | Critical | 1 |
| UAT-04 | Book from the public page with an email code | Customer | BR-03 | Critical | 2 |
| UAT-05 | Slots respect hours, special days, time off and bookings | Customer | BR-04 | High | 2 |
| UAT-06 | Two customers request the same slot | Customers | BR-05 | Critical | 2 |
| UAT-07 | Staff accepts one request and declines another | Staff | BR-06 | Critical | 1 |
| UAT-08 | Owner decides instead of the staff member | Owner | BR-06, RULE-04 | High | 1 |
| UAT-09 | Unanswered request alerts, then expires | System | BR-07 | Critical | 1 |
| UAT-10 | Two no-shows produce a red badge here only | Staff, owner | BR-08 | High | 1 |
| UAT-11 | Reminder opt-out; SMS for one business only | Customer, admin | BR-09 | High | 3 |
| UAT-12 | Owner books a walk-in and checks every view | Owner | BR-10 | Medium | 1 |
| UAT-13 | Staff changes hours and adds time off | Staff | BR-11 | High | 1 |
| UAT-14 | Trial ends, payment fails, then succeeds | Owner | BR-12 | High | 3 |
| UAT-15 | Export data; process a deletion request | Owner | BR-13 | High | 3 |
| UAT-16 | Use the product in French and Arabic | Customer, owner | BR-14 | Medium | 3 |
| UAT-17 *(proposed)* | Cancel inside the notice window | Customer | RULE-16 | Medium | 3 |
| UAT-18 *(proposed)* | Reschedule an accepted booking | Owner, staff | FR-DC-05 | High | 3 |
| UAT-19 *(proposed)* | Correct an attendance answer | Owner | FR-SU-03 | Medium | 3 |
| UAT-20 *(proposed)* | Deactivate staff, keep their history | Owner | FR-ST-04 | Medium | 3 |

### Automated or manual

| Checked by automation | Checked by people |
|---|---|
| Slot calculation, simultaneous requests, access policies, job timing | Whether the flow makes sense, wording is clear, and the rule fits the working day |

## 6. Test data

All invented.

| Item | Value |
|---|---|
| Business A | "Test Studio North", America/Toronto, open 09:00 to 17:00, 15-minute slots |
| Business B | "Test Studio South", used only to check isolation |
| Staff at A | Staff 1, Staff 2, Staff 3 |
| Service | "Standard service", 45 minutes, performed by all three |
| Customer 1 | Same test email at Business A and B, no history |
| Customer 2 | One earlier no-show at Business A |

## 7. Cycle 1 scripts

Test leads create pending requests through the API or test data, because the public page is not finished.

### UAT-01 Sign up and onboard

| Step | Action | Expected |
|---|---|---|
| 1 | Sign up with a new email and confirm it | Onboarding opens |
| 2 | Enter name, category, address, timezone and link name | Saved |
| 3 | Set Monday to Friday 09:00 to 17:00 and close one date | Both saved |
| 4 | Add a 45-minute service and choose 15-minute slots | Both saved |
| 5 | Finish | Dashboard shows the business with its hours, service and booking link |

Ask the tester: did you need help at any point? (BO-04)

### UAT-03 Staff cannot see others' requests

Setup: one pending request for Staff 1, one for Staff 2.

| Step | Action | Expected |
|---|---|---|
| 1 | Sign in as Staff 1 and open requests | Only Staff 1's request is listed |
| 2 | Open the calendar and appointments | Nothing for Staff 2 |
| 3 | Paste the direct link to Staff 2's request | Access refused, no details shown |

### UAT-07 Accept and decline

Setup: requests at 10:00 and 13:00 for Staff 1.

| Step | Action | Expected |
|---|---|---|
| 1 | Accept the 10:00 request | Status is accepted; customer receives a confirmation email |
| 2 | Decline the 13:00 request | Status is declined; customer receives a decline email |
| 3 | As owner, start a new booking for Staff 1 | 13:00 is offered; 10:00 is not |

### UAT-08 Owner decides instead

Setup: one pending request for Staff 2.

| Step | Action | Expected |
|---|---|---|
| 1 | As owner, open the request and choose "Decide myself" | Accept and decline are offered |
| 2 | Accept | Status is accepted, and the record shows the owner decided |
| 3 | Sign in as Staff 2 | The booking shows as accepted and cannot be decided again |

### UAT-09 Alert and expiry

| Step | Action | Expected |
|---|---|---|
| 1 | Create a request for 3 days ahead; advance to just before 12 hours | No alert |
| 2 | Advance past 12 hours | Owner alerted once; request flagged; status still pending |
| 3 | Advance past 24 hours | Status is expired; slot offered again; customer emailed |
| 4 | Create a request that starts in 6 hours; advance past its start | Expired at start time. **Record whether the owner was ever alerted (F-01)** |

### UAT-10 Reliability badge

Setup: Customer 2 has one no-show and an accepted booking at Business A that started 5 minutes ago.

| Step | Action | Expected |
|---|---|---|
| 1 | As the assigned staff member, open the attendance prompt and choose "No-show" | Status is no-show; count is 2 |
| 2 | As owner of A, open the client record | Red badge |
| 3 | As owner of B, add a customer with the same email | No badge and no history |

### UAT-12 Walk-in booking

Setup: Staff 1 has an accepted booking from 10:00 to 10:45.

| Step | Action | Expected |
|---|---|---|
| 1 | As owner, book Customer 1 with Staff 1 | 09:15 and 10:45 are offered; 09:30 to 10:30 are not |
| 2 | Choose 10:45 and save | Booking created |
| 3 | Check the dashboard, calendar, appointments and client record | The same time, service and staff member in all four |

### UAT-13 Hours and time off

Setup: Staff 3 has no bookings on the test date.

| Step | Action | Expected |
|---|---|---|
| 1 | As Staff 3, add time off from 13:00 to 15:00 | Saved |
| 2 | As owner, start a booking for Staff 3 that day | 12:15 and 15:00 are offered; nothing in between |
| 3 | As Staff 3, change the finish time to 16:00 | The last start offered is 15:15 |
