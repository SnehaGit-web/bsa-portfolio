# Requirements and user stories

Each story traces up to a business requirement and across to its rules and UAT scenario. The project baseline had Given/When/Then criteria for 8 key stories. **The other 32 were written for this case study** and need the product owner's approval. They cover the key cases only. Each story still needs its missing edge and failure cases before it passes the [ready check](../05-bsa-practice-playbook/templates/02-user-story.md#ready-check).

## Business requirements

| ID | Requirement | Objective | Priority |
|---|---|---|---|
| APP-BR-01 | A business can set itself up without help | APP-BO-04 | Must |
| APP-BR-02 | The owner invites and manages staff | APP-BO-04 | Must |
| APP-BR-03 | Customers book without an account | APP-BO-01, APP-BO-02 | Must |
| APP-BR-04 | Only free slots are offered | APP-BO-01 | Must |
| APP-BR-05 | Two bookings never hold the same staff member's time | APP-BO-01 | Must |
| APP-BR-06 | One staff member decides each request; the owner can step in | APP-BO-02 | Must |
| APP-BR-07 | Requests escalate, then expire, so time is never held forever | APP-BO-02 | Must |
| APP-BR-08 | Attendance and reliability are recorded | APP-BO-03 | Must |
| APP-BR-09 | Everyone is told of each booking change | APP-BO-02, APP-BO-03 | Must |
| APP-BR-10 | The owner sees the whole business in one place | APP-BO-02 | Must |
| APP-BR-11 | Staff manage their own work | APP-BO-02 | Must |
| APP-BR-12 | A subscription controls access | APP-BO-05 | Must |
| APP-BR-13 | Personal data is handled lawfully | APP-BO-06 | Must |
| APP-BR-14 | The product works in nine languages | APP-BO-04 | Should |

## User stories

### Set up the business

**APP-FR-01 Sign up** · Must · APP-BR-01, APP-UAT-01

As an owner, I sign up with my email and confirm it, so my account is mine.

- Given a new email, when I open the confirmation link, then onboarding starts.
- Given an expired or used link, when I open it, then I am refused and can ask for a new one.

**APP-FR-02 Business profile** · Must · APP-BR-01, APP-RULE-10, APP-UAT-01

As an owner, I enter my business name, category, address, timezone and booking link name.

- Given a link name that is already taken, when I save, then I am told and nothing else I typed is lost.
- Given a Vancouver timezone, when a customer in Toronto books 10:00, then the booking is for 10:00 Vancouver time.

**APP-FR-03 Weekly hours** · Must · APP-BR-01, APP-UAT-01

As an owner, I set opening hours for each weekday.

- Given Monday is 09:00 to 17:00, when I save, then Monday offers no start before 09:00 and none that ends after 17:00.
- Given a closing time before the opening time, when I save, then it is refused.

**APP-FR-04 Special days** · Must · APP-BR-01, APP-RULE-07, APP-UAT-01, APP-UAT-05

As an owner, I add special days that override weekly hours.

- Given a Monday marked closed, when a customer opens that date, then no slots appear and the page says the business is closed.
- Given a Monday set to 12:00 to 16:00 for one date, when a customer opens that date, then only starts that fit 12:00 to 16:00 are shown.

**APP-FR-05 Services** · Must · APP-BR-01, APP-RULE-14, APP-UAT-01

As an owner, I create services with a duration, a price and the staff who perform them.

- Given a service that only Staff 1 performs, when a customer picks it, then only Staff 1 is offered.

**APP-FR-06 Slot length** · Must · APP-BR-01, APP-RULE-08, APP-UAT-01

As an owner, I choose a slot length of 15, 30, 45 or 60 minutes.

- Given 30 minutes is chosen, when slots are shown from 09:00, then starts are 09:00, 09:30, 10:00 and so on.
- Given any other length, when it is submitted, then it is refused.

**APP-FR-07 Cancellation policy** · Should · APP-BR-01, APP-RULE-16, APP-UAT-17

As an owner, I set a notice window and a fee that customers can see.

- Given a 24-hour window, when a customer cancels 3 hours before, then it is marked late and the fee is shown but not charged.


### Staff

**APP-FR-08 Invite staff** · Must · APP-BR-02, APP-UAT-02

As an owner, I create a staff member and send a personal invite link.

- Given a staff email, when I send the invite, then one personal link is emailed to that address.

**APP-FR-09 Join by invite** · Must · APP-BR-02, APP-UAT-02

As an invited staff member, I open my link, sign in by email and join.

- Given a valid link, when I sign in, then I join only that business, as staff.
- Given a link that was already used, when someone opens it, then it is refused.
- Given an expired link, when someone opens it, then it is refused and the owner can send a new one.

**APP-FR-10 Staff settings** · Must · APP-BR-02, APP-RULE-09, APP-UAT-05, APP-UAT-13

As an owner, I set each staff member's hours, time off, services and photo.

- Given time off from 13:00 to 15:00, when slots are shown, then none overlaps that time.

**APP-FR-11 Deactivate staff** · Must · APP-BR-02, APP-UAT-20

As an owner, I deactivate a staff member without losing their history.

- Given a deactivated staff member, when a customer books, then that person is not offered.
- Given their past bookings, when I open the client record, then the history is unchanged.

**APP-FR-12 Preview the staff view** · Should · APP-BR-11, APP-RULE-15, APP-UAT-13

As an owner, I preview exactly what a staff member sees.

- Given a preview of Staff 1, when it opens, then it shows Staff 1's items only and nothing can be changed.


### Book

**APP-FR-13 Open the booking page** · Must · APP-BR-03, APP-UAT-04

As a customer, I open a booking page and pick a service.

- Given a live business, when I open its link, then I see its services, durations and prices without signing in.
- Given a link name that does not exist, when I open it, then I see a clear not-found page.

**APP-FR-14 See only free slots** · Must · APP-BR-04, APP-RULE-01, APP-RULE-07, APP-RULE-09, APP-UAT-05

As a customer, I choose a staff member or "anyone" and see only free slots.

- Given a 45-minute service and 15-minute slots, when I pick a day, then only starts where the full 45 minutes fits are shown.
- Given a pending, accepted or completed booking from 10:00 to 10:45, when I view that staff member, then no overlapping slot is shown.

**APP-FR-15 Confirm by email code** · Must · APP-BR-03, APP-UAT-04

As a customer, I confirm with my name, my email and a one-time code.

- Given the right code, when I submit, then the request is created and I am told it is waiting for approval, not confirmed.
- Given a wrong or expired code, when I submit, then no request is created and no time is held.

**APP-FR-16 Slot taken** · Must · APP-BR-05, APP-RULE-02, APP-UAT-06

As a customer, I am told at once if my slot was taken.

- Given two customers submit the same staff member and time, when the second request arrives, then it is rejected as "slot taken" and fresh slots are shown.

**APP-FR-17 View or cancel** · Must · APP-BR-03, APP-RULE-16, APP-UAT-04, APP-UAT-17

As a customer, I view or cancel my booking from my email link.

- Given an accepted booking, when I cancel, then the time is released and staff and owner are told.
- Given a changed or guessed link, when it is opened, then no booking details are shown.

**APP-FR-18 Book a walk-in** · Must · APP-BR-10, APP-RULE-01, APP-UAT-12

As an owner, I create a booking for a walk-in or phone customer.

- Given a free slot, when I save the booking, then it appears in the dashboard, calendar, appointments and client record.


### Decide

**APP-FR-19 Accept or decline** · Must · APP-BR-06, APP-RULE-03, APP-RULE-15, APP-UAT-03, APP-UAT-07

As a staff member, I see requests addressed to me and accept or decline each one.

- Given a request for me, when I accept, then it becomes accepted and the customer is emailed.
- Given a request for me, when I decline, then the time is released and the customer is emailed.
- Given a request for someone else, when I open its link, then I am refused.

**APP-FR-20 Owner decides** · Must · APP-BR-06, APP-RULE-04, APP-UAT-08

As an owner, I choose "Decide myself" on any pending request.

- Given a pending request for Staff 2, when I accept it, then the record shows that the owner decided and Staff 2 cannot decide it again.

**APP-FR-21 Owner alert** · Must · APP-BR-07, APP-RULE-05, APP-UAT-09

As an owner, I am alerted when a request has waited 12 hours.

- Given a request pending for 12 hours, when the job runs, then I am alerted once and the request is flagged.
- Given the job runs again, when nothing has changed, then I get no second alert.

**APP-FR-22 Expiry** · Must · APP-BR-07, APP-RULE-06, APP-UAT-09

As a customer, I am told when my request expires.

- Given a request still pending at 24 hours, or at its start time if earlier, when the job runs, then it expires, the time is released and I am emailed.

**APP-FR-23 Cancel or reschedule** · Must · APP-BR-06, APP-RULE-02, APP-UAT-18

As an owner or staff member, I cancel or reschedule an accepted booking with a reason.

- Given a new time that is free, when I reschedule, then the old time is released and the customer is emailed the change.
- Given a new time that is taken, when I reschedule, then it is refused and the original booking stays.


### Attendance

**APP-FR-24 Attendance prompt** · Must · APP-BR-08, APP-RULE-11, APP-UAT-10

As a staff member, I am asked 5 minutes after the start whether the customer came.

- Given an accepted booking that started 5 minutes ago, when the job runs, then the assigned staff member is asked.

**APP-FR-25 Reliability badge** · Must · APP-BR-08, APP-RULE-12, APP-RULE-13, APP-UAT-10

As an owner, I see a red badge on customers with 2 or more no-shows.

- Given 2 no-shows here, when I open the client, then a red badge shows.
- Given the same person at another business, when that owner looks, then no badge and no history show.

**APP-FR-26 Correct an answer** · Should · APP-BR-08, APP-RULE-13, APP-UAT-19

As an owner, I correct an attendance answer recorded in error.

- Given a no-show recorded by mistake, when I change it to "showed up", then the no-show count falls by one.


### Notify

**APP-FR-27 Customer emails** · Must · APP-BR-09, APP-UAT-07, APP-UAT-09, APP-UAT-11

As a customer, I am emailed at request, acceptance, decline, expiry, cancellation and reminder.

- Given any of these events, when it happens, then I get one email with the business name, service, date and time.
- Given the email provider is down, when a booking changes, then the change is saved and the email is retried.

**APP-FR-28 Staff push alerts** · Must · APP-BR-09, APP-RULE-11, APP-UAT-11

As a staff member, I get a push alert for each new request and attendance prompt.

- Given my device token is no longer valid, when an alert is sent, then the token is removed and I am emailed instead.

**APP-FR-29 Turn on SMS** · Could · APP-BR-09, APP-RULE-18, APP-UAT-11

As a platform admin, I turn on SMS for a business that bought the add-on.

- Given SMS is on for Business A only, when both businesses send reminders, then only A's consenting customers get a text.

**APP-FR-30 Stop reminders** · Must · APP-BR-13, APP-RULE-18, APP-UAT-11

As a customer, I opt out of reminder messages.

- Given I opt out, when my next appointment comes, then I get no reminder but still get messages about changes to my booking.


### See the business

**APP-FR-31 Dashboard** · Must · APP-BR-10, APP-RULE-15, APP-UAT-12

As an owner, I see today's bookings, pending requests and alerts.

- Given one flagged request, when I open the dashboard, then I can see it and act on it there.

**APP-FR-32 Calendar** · Must · APP-BR-10, APP-RULE-15, APP-UAT-12

As an owner, I browse a day and week calendar by staff member.

- Given bookings for three staff, when I open the day view, then each person's bookings are in their own column.

**APP-FR-33 Clients** · Must · APP-BR-10, APP-RULE-12, APP-RULE-14, APP-UAT-12

As an owner, I search clients and see their history and reliability.

- Given two clients with the same name, when I search, then both appear with their own separate history.

**APP-FR-34 Staff portal** · Must · APP-BR-11, APP-RULE-15, APP-UAT-13

As a staff member, I use a portal on web and mobile for my requests, appointments, hours and profile.

- Given I am signed in as Staff 1, when I open any page, then I see only my own items.


### Pay

**APP-FR-35 Free trial** · Must · APP-BR-12, APP-RULE-17, APP-UAT-14

As an owner, I start a 14-day trial without a card.

- Given a new business, when onboarding ends, then the trial starts and the end date is shown.
- Given the trial has ended with no subscription, when a customer opens the page, then new requests are blocked and the owner can still read existing data.

**APP-FR-36 Subscribe** · Must · APP-BR-12, APP-UAT-14

As an owner, I subscribe, update my card and see invoices on a hosted page.

- Given I pay on the hosted page, when the provider confirms, then my plan is active and no card number is stored in the product.

**APP-FR-37 Failed payment** · Must · APP-BR-12, APP-RULE-17, APP-UAT-14

As an owner whose payment fails, I keep read access but cannot take new bookings until I pay.

- Given the grace period has ended, when a customer opens my page, then new requests are blocked and I see a payment banner.
- Given I then pay, when the provider confirms, then booking reopens with no manual step.


### Privacy and language

**APP-FR-38 Export or delete a business** · Must · APP-BR-13, APP-UAT-15

As an owner, I export or delete my business's data.

- Given I ask for an export, when it is ready, then it holds my own business's data only, in a common format.
- Given I confirm deletion, when the closure period ends, then my business's data is purged, except the minimal consent record in APP-F-09.

**APP-FR-39 Customer privacy request** · Must · APP-BR-13, APP-UAT-15

As a customer, I ask a business to give me or delete my personal data.

- Given a verified request, when the business approves deletion, then my details are removed or made anonymous and the action is logged.
- Given a verified request for a copy, when the business approves it, then I get only the data that business holds about me, within 30 days.

**APP-FR-40 My language** · Should · APP-BR-14, APP-UAT-16

As any user, I use the product in my language, including right to left on the web.

- Given Arabic is chosen, when a page opens, then all text is Arabic and the layout runs right to left.
- Given French is chosen, when an email is sent, then it is in French.

### Proposed

The platform includes an embeddable widget and offline mobile caching, but the baseline had no story for either (APP-F-10). These drafts need the product owner's approval.

**APP-FR-41 Booking widget** · Proposed · APP-BR-03, APP-RULE-01, APP-UAT-21

As an owner, I add my booking page to my own website.

- Given the widget is on an approved site, when a customer books, then the same slots, code check and rules apply as on the booking page.
- Given a site I have not approved, when it loads the widget, then booking is refused.

**APP-FR-42 Offline schedule** · Proposed · APP-BR-11, APP-RULE-15, APP-UAT-22

As a staff member, I see my schedule when my phone has no signal.

- Given I opened today's schedule earlier, when I lose signal, then I can still read it and see when it was last updated.
- Given I am offline, when I try to accept a request, then I am told to reconnect and nothing is shown as accepted.
- Given I sign out, when someone opens the app, then no saved customer data remains.

## Quality requirements

The numbers are proposed values for the engineering lead and sponsor to confirm.

| ID | Type | Requirement | Measure |
|---|---|---|---|
| APP-NFR-01 | Security | Each business's data is isolated in the database | Row-level security on every table; tests per role and across businesses |
| APP-NFR-02 | Security | Secret keys never reach a browser or phone | Build scan |
| APP-NFR-03 | Security | The public page resists bots | CAPTCHA, email code, rate limits |
| APP-NFR-04 | Security | Data is encrypted in transit and at rest | TLS 1.2 or later |
| APP-NFR-05 | Security | Sign-in uses email links or codes | No passwords stored |
| APP-NFR-06 | Privacy | Personal data is hosted in Canada | Database, storage and compute in Canadian regions |
| APP-NFR-07 | Privacy | Consent is recorded for marketing and reminders | Consent record; unsubscribe in each message |
| APP-NFR-08 | Privacy | Access and deletion requests are completed on time | Within 30 days |
| APP-NFR-09 | Privacy | Retention periods are enforced | Automatic purge |
| APP-NFR-10 | Integrity | Double-booking is impossible, even at the same moment | Database constraint; concurrency test |
| APP-NFR-11 | Integrity | Billing status matches the payment provider | Repeat messages ignored; daily check |
| APP-NFR-12 | Speed | The booking page loads fast on mobile | Main content under 2.5 s for 75% of visits |
| APP-NFR-13 | Speed | Slot lookup is fast | Under 500 ms for 95% of lookups |
| APP-NFR-14 | Availability | Booking and portal stay available | 99.9% a month |
| APP-NFR-15 | Recovery | Data can be restored | Restore tested each quarter |
| APP-NFR-16 | Accessibility | Usable with assistive technology | WCAG 2.2 AA |
| APP-NFR-17 | Usability | Works on small screens, light and dark | Usable at 400 px wide |
| APP-NFR-18 | Language | Nine languages, with right to left on the web | All text from translation files |
| APP-NFR-19 | Monitoring | Errors and key events are captured | Error tracking; analytics only with consent |
