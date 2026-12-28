# UAT plan and test strategy

**Status: planned.** Automated tests pass in CI. The 8 cycle 1 scenarios worked in development checks and demos. The [scripts](05-uat-scripts-and-logs.md) have not been run step by step with testers, so no UAT results are recorded.

## Who checks what

| Level | Tool | Question it answers | Run by |
|---|---|---|---|
| Rules | Unit tests | Is each slot calculated correctly? | Every change |
| Database | pgTAP | Can anyone see or book what they should not? | Every change |
| Browser flows | Playwright | Can a user finish each task? | Every change |
| UAT | People with scripts | Does it fit a real working day? | Owners and staff |

Automation proves the product does what was written. UAT shows whether what was written is right. A passing automated test never counts as a UAT pass.

## Coverage

All 40 stories have [Given/When/Then criteria](04-requirements-and-user-stories.md) and at least one scenario.

| ID | Scenario | Actor | Stories | Risk | Cycle |
|---|---|---|---|---|---|
| APP-UAT-01 | Sign up, onboard, see the dashboard | Owner | APP-FR-01, 02, 03, 04, 05, 06 | High | 1 |
| APP-UAT-02 | Invite a staff member who joins | Owner, staff | APP-FR-08, 09 | High | 2 |
| APP-UAT-03 | Staff cannot see another person's requests | Staff | APP-FR-19 | Critical | 1 |
| APP-UAT-04 | Book from the public page with an email code | Customer | APP-FR-13, 15, 17 | Critical | 2 |
| APP-UAT-05 | Slots respect hours, special days, time off and bookings | Customer | APP-FR-04, 10, 14 | High | 2 |
| APP-UAT-06 | Two customers request the same slot | Customers | APP-FR-16 | Critical | 2 |
| APP-UAT-07 | Staff accepts one request and declines another | Staff | APP-FR-19, 27 | Critical | 1 |
| APP-UAT-08 | Owner decides instead of the staff member | Owner | APP-FR-20 | High | 1 |
| APP-UAT-09 | Unanswered request alerts, then expires | System | APP-FR-21, 22, 27 | Critical | 1 |
| APP-UAT-10 | Two no-shows produce a red badge here only | Staff, owner | APP-FR-24, 25 | High | 1 |
| APP-UAT-11 | Reminder opt-out; SMS for one business only | Customer, admin | APP-FR-27, 28, 29, 30 | High | 3 |
| APP-UAT-12 | Owner books a walk-in and checks every view | Owner | APP-FR-18, 31, 32, 33 | Medium | 1 |
| APP-UAT-13 | Staff changes hours and adds time off | Staff | APP-FR-10, 12, 34 | High | 1 |
| APP-UAT-14 | Trial ends, payment fails, then succeeds | Owner | APP-FR-35, 36, 37 | High | 3 |
| APP-UAT-15 | Export data; process a deletion request | Owner | APP-FR-38, 39 | High | 3 |
| APP-UAT-16 | Use the product in French and Arabic | Customer, owner | APP-FR-40 | Medium | 3 |
| APP-UAT-17 | Cancel inside the notice window *(proposed)* | Customer | APP-FR-07, 17 | Medium | 3 |
| APP-UAT-18 | Reschedule an accepted booking *(proposed)* | Owner, staff | APP-FR-23 | High | 3 |
| APP-UAT-19 | Correct an attendance answer *(proposed)* | Owner | APP-FR-26 | Medium | 3 |
| APP-UAT-20 | Deactivate staff, keep their history *(proposed)* | Owner | APP-FR-11 | Medium | 3 |
| APP-UAT-21 | Book through the widget; try an unapproved site *(proposed)* | Customer | APP-FR-41 | High | 3 |
| APP-UAT-22 | Read the schedule offline; try to accept *(proposed)* | Staff | APP-FR-42 | High | 3 |

### Cycles

The features are built, so cycles now follow risk and what each one still needs.

| Cycle | Scenarios | Starts when |
|---|---|---|
| 1. Owner and staff core | APP-UAT-01, 03, 07, 08, 09, 10, 12, 13 | Entry criteria pass |
| 2. Customer booking and invites | APP-UAT-02, 04, 05, 06 | Cycle 1 is signed off |
| 3. Launch readiness | APP-UAT-11, 14, 15, 16, and approved proposals | Test accounts are ready for Stripe and Twilio, the app runs on a phone, and native speakers have reviewed the languages |

## Automated evidence

I checked the code on `main` in December 2026. The repository is private, so test names are given for reference. **None of this counts as UAT.**

| Area | What runs in CI | Example tests |
|---|---|---|
| Input checks (Zod) | About 128 schemas in 9 files check every API request and response, and 34 web and mobile forms | `endpoints-drift.test.ts`, `with-api-limits.test.ts` |
| Data access (pgTAP) | 28 files, 388 checks, for owner, staff, public and cross-business access | `001-rls-coverage.test.sql`, `250-beta.test.sql`, `260-booking-cap.test.sql` |
| Browser flows (Playwright) | 28 files at desktop and 400 px width; 129 pass, 3 skipped | `phase2-booking-loop.spec.ts`, `phase3-journey.spec.ts` |
| Email (Resend) | Codes, requests, decisions, shop cancellations, reschedules, expiry, reminders and review requests; retries when the provider limits the rate | `email.test.ts`, `notifications.int.test.ts` |
| Billing (Stripe) | Checkout, billing page, webhooks, monthly seat counts, 14-day trial, read-only mode when unpaid | `billing.int.test.ts`, `billing.test.ts` |
| SMS (Twilio) | Sent only if the shop has SMS on, the customer consented and the number is valid | `notifications.int.test.ts`, `phase5-platform.spec.ts` |
| Languages | Nine languages; right to left for Arabic; the build fails on a missing text | `i18n-copy.test.ts`, `phase3-i18n.spec.ts` |
| Mobile | 129 unit tests in 7 files, for logic only | `query-client.test.ts` |
| Widget | Pop-up button and embed; can open booking pages only | `widget.test.ts`, `phase3-widget.spec.ts` |

**Not proven yet**

- Stripe, Twilio and Resend with live accounts.
- The mobile app and push alerts on a real phone. The Maestro scripts are written but have not been run.
- Text in the eight languages other than English, which needs native-speaker review.
- The 3 skipped browser tests. Record why each one is skipped before sign-off.

### Where the code and the stories differ

| Topic | The story says | The code does | Needed |
|---|---|---|---|
| Customer cancels (APP-FR-17) | Staff and owner are told when a customer cancels | Only staff are told | Product owner decides which is right |
| Push fails (APP-FR-28) | Staff are emailed if a push token no longer works | Staff get in-app and push alerts, not email | Accept the in-app alert, or add email |
| Widget sites (APP-FR-41, proposed) | Booking is refused on a site the owner has not approved | The widget is limited to booking pages. The check did not find a limit on which sites can use it | Confirm before approval |
| Review requests | No story | Customers are sent review requests | Write a story, including consent |
| Seat pricing (APP-D-08, open) | Seat pricing is not decided | Seats are already counted each month | Close the decision |

## Database access tests with pgTAP

These checks run against the [example policy](01-product-decisions-and-rules.md#keeping-businesses-apart). Business A has two staff members with one booking each. Business B has one booking.

```sql
begin;
select plan(5);

set local role authenticated;

set local request.jwt.claim.sub = '00000000-0000-0000-0000-0000000000a1';
select is((select count(*) from booking), 1::bigint, 'staff 1 sees only their own booking');
select is((select count(*) from booking where staff_id = '00000000-0000-0000-0000-0000000000b2'),
          0::bigint, 'staff 1 cannot read a colleague''s booking by ID');

set local request.jwt.claim.sub = '00000000-0000-0000-0000-0000000000a9';
select is((select count(*) from booking), 2::bigint, 'owner of A sees both bookings in A and none in B');

reset role;
select throws_ok(
  $$ insert into booking (tenant_id, staff_id, status, starts_at, ends_at)
     values ('00000000-0000-0000-0000-00000000000a', '00000000-0000-0000-0000-0000000000b1',
             'pending', '2027-01-11 10:15-05', '2027-01-11 11:00-05') $$,
  '23P01', null, 'an overlapping request is rejected as slot taken');
select lives_ok(
  $$ insert into booking (tenant_id, staff_id, status, starts_at, ends_at)
     values ('00000000-0000-0000-0000-00000000000a', '00000000-0000-0000-0000-0000000000b1',
             'pending', '2027-01-11 10:45-05', '2027-01-11 11:30-05') $$,
  'a booking may start exactly when another ends');

select * from finish();
rollback;
```

| Must be proven for every table | Traces to |
|---|---|
| Row-level security is on | APP-NFR-01 |
| Another business gets no rows | APP-NFR-01, APP-RULE-12 |
| Staff get only their own rows | APP-RULE-15 |
| Nobody can write a row into another business | APP-NFR-01 |
| A signed-out visitor gets nothing private | APP-NFR-03 |

The example covers reading and overlaps. Writing and signed-out access need their own tests.

## Browser flows with Playwright

| Flow | Key check | Stories |
|---|---|---|
| Owner sets up a shop | The shop appears on the dashboard with its booking link | APP-FR-01 to 06 |
| Customer books | The page says "waiting for approval", not "confirmed" | APP-FR-13 to 15 |
| Two customers, same slot | One succeeds, the other sees "slot taken" and fresh times | APP-FR-16 |
| Staff decides | A colleague's direct link is refused | APP-FR-19 |
| Owner books a walk-in | The booking matches in all four views | APP-FR-18, 31, 32, 33 |

Time-based rules, such as the 12-hour alert, need a clock that tests can move. Waiting in real time is not practical.

## Roles

| Role | Who | Responsibility |
|---|---|---|
| Test lead | Business systems analyst | Plan, scripts, briefing, triage, reporting |
| Testers | 1 acting owner and 1 to 2 acting staff who did not build the product | Run scripts, record what happened |
| Fixer | Engineering | Fix, and note the build number |
| Approver | Product owner | Accept, accept with conditions, or reject |

The launch pilot is larger: at least one owner and one staff member from each of the four business types.

## Sign-off gate

| Entry | Exit |
|---|---|
| Unit, pgTAP and Playwright tests pass, and the build number is recorded | Every scenario in the cycle passed, or the sponsor waived it in writing with a reason |
| Test data is loaded | No open severity 1 or 2 defect |
| APP-F-01 to 03 are decided, or testers know the current behaviour | Every fix was retested by the tester who found the defect |
| The clock can be moved for APP-UAT-09 | The product owner signed |

**Stop testing if** a severity 1 defect appears, the environment is down for half a day, or test data is corrupted.

**Launch also needs:** an approved privacy assessment, the email decision in APP-F-05, an accessibility check by a person, and a tested restore of the data.
