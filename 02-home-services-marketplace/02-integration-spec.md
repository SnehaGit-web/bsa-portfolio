# Integration spec

Services are named by role. Where the project documents do not state a rule, this spec marks it **proposed**.

## 1. Overview

| ID | Service | Used for | If it fails | Traces to |
|---|---|---|---|---|
| INT-01 | Directory import | Loading the first 894 listings | Reject the row with a reason (proposed) | FR-03 |
| INT-02 | Address lookup | Suggestions and postal code checks | Time out and let the customer type the address | FR-01, 03, 06 |
| INT-03 | Email | Confirmations, claims, quotes, reviews, alerts | Review request shows "Not sent" and can be retried. Quote email: see gap below | FR-04 to FR-08 |
| INT-04 | AI service | Help assistant | Keyword search takes over within a second | FR-12 |
| INT-05 | Ad network | Script-based ads | The page works without the ad (proposed) | FR-11 |

**Gap:** no rule covers a quote email that fails to reach a claimed business. Proposed: retry, then move the request to the operations queue. The request itself is safe, because it is saved before any email is sent.

## 2. Quote request data

| Field | Required | Check | Seen by |
|---|---|---|---|
| Name | Yes | Not empty | Business or operations |
| Phone | Yes | Valid phone format | Business or operations |
| Email | No | Valid email format if given | Business or operations |
| Address | Yes | Postal code must resolve | Business or operations |
| Job description | Yes | Not empty; length limit (proposed) | Business or operations |
| Preferred contact times | Yes (proposed) | At least one | Business or operations |
| Agreement to share | Yes | Must be ticked; store the time and wording (proposed) | Operations |
| Business | Set by the page | Must exist and be visible | System |
| Route | Set by the system | Business if claimed, otherwise operations | System |
| Status | Set by the system | New, Contacted or Closed | Business and operations |

### Order of processing

```mermaid
sequenceDiagram
    participant C as Customer
    participant P as Platform
    participant E as Email service
    participant B as Business
    participant O as Operations
    C->>P: Submit quote request
    P->>P: Check fields, postal code and request limit
    alt Not valid
        P-->>C: Show what to correct
    else Valid
        P->>P: Save the request
        P-->>C: Show it was received
        P->>E: Confirmation, if an email was given
        alt Listing is claimed
            P->>E: Notify the business
            E->>B: New quote request
        else Listing is unclaimed
            P->>E: Notify operations
            E->>O: Quote request to forward
            O->>B: Phone call
        end
    end
```

## 3. Directory import (INT-01)

The source had duplicates, missing details and wrong categories. These rules are proposed for repeat imports.

| Field | Rule | If it fails |
|---|---|---|
| Business name | Required | Reject the row |
| Phone | Required; standard format | Import, but flag: claims cannot be verified without it (RULE-04) |
| Postal code | Must resolve to the launch region | Reject the row |
| Trade | Must map to one of the 37 categories | Hold for review |
| Name, phone and postal code together | Must be unique | Hold as a possible duplicate |
| Claimed by an owner | Never overwritten by an import | Skip, and report the difference |

**After each import, check:** rows read = created + updated + skipped + held + rejected.

## 4. Help assistant (INT-04)

| Control | Requirement |
|---|---|
| Real listings only | Every recommendation must match an existing, visible listing before it is shown |
| Unclear request | Ask one follow-up question |
| Service unavailable | Keyword search answers |
| Privacy (proposed) | Tell visitors not to enter personal details; do not send contact details to the AI service |

## 5. Error alerts

- Each distinct error is emailed at most once an hour, with a cap of 30 emails an hour.
- Alerts leave out request bodies, search terms, cookies, IP addresses and user IDs.
- Email addresses, phone numbers and tokens in messages are masked.
- **Before launch:** set the alert address to an inbox somebody monitors.
