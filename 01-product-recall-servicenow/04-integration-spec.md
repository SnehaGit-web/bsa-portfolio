# Integration spec: CPSC recall feed

**INT-01** CPSC recall API → ServiceNow · **INT-02** backup file → ServiceNow

## 1. Summary

| Item | INT-01 |
|---|---|
| Direction | Inbound data, requested by ServiceNow |
| Endpoint | `GET https://www.saferproducts.gov/RestWebServices/Recall` |
| Sign-in | None; public data |
| Format | JSON list |
| Schedule | Daily, 06:00 America/New_York |
| Timeout | 60 seconds per request |
| Paging | None offered by the API, so requests are split by date |
| Personal data | None requested |

### Requests

| Purpose | Parameters |
|---|---|
| Recalls published in a date range | `format=json&LastPublishDateStart=2026-10-01&LastPublishDateEnd=2026-10-07` |
| One recall, for a retry | `format=json&RecallNumber=26740` |

## 2. Daily sequence

```mermaid
sequenceDiagram
    participant J as Scheduled job
    participant L as Import log
    participant C as CPSC API
    participant R as Recall case
    J->>L: Has a run started since 06:00?
    alt Yes
        J->>J: Skip and log it
    else No
        J->>L: Read last completed date, open a run
        loop Each 7-day window up to today
            J->>C: GET recalls for the window
            C-->>J: JSON list
            J->>J: Check status, format and record count
            J->>R: Skip, update or create each recall
            J->>L: Save the window's end date
        end
        J->>C: Retry recalls that failed earlier
        J->>L: Close the run with counts
    end
```

The completed date moves only after a whole window succeeds. The chain of windows in the log shows that no day was missed.

## 3. Example payload

Shortened, with invented values. I checked the field names against live CPSC responses on December 26, 2026. The real response has more fields, such as Injuries, Importers and ManufacturerCountries, which the import does not use.

```json
[
  {
    "RecallNumber": "DEMO-001",
    "RecallDate": "2026-10-01T00:00:00",
    "LastPublishDate": "2026-10-01T00:00:00",
    "Title": "Example Brand Recalls Power Banks Due to Fire Hazard",
    "Description": "This recall involves power banks with model number ABC-100.",
    "URL": "https://www.example.com/recalls/demo-001",
    "ConsumerContact": "Example Brand at 800-555-0100",
    "Products": [
      { "Name": "Power Banks", "Model": "", "Description": "", "Type": "", "NumberOfUnits": "About 5,000" }
    ],
    "Hazards": [{ "Name": "The battery can overheat, posing a fire hazard." }],
    "RemedyOptions": [{ "Option": "Refund" }],
    "Remedies": [{ "Name": "Stop using the product and contact the seller for a refund." }],
    "Retailers": [{ "Name": "Online from May 2026 through August 2026 for about $30." }],
    "Images": [{ "URL": "https://www.example.com/images/demo-001.jpg" }]
  }
]
```

**After the import**

| Field | Value |
|---|---|
| Recall number | DEMO-001 |
| Candidate models | ABC-100 |
| Match details | ABC-100: matched |
| Match status / State | Matched / Ready |
| Source | CPSC API |

## 4. Field mapping

| CPSC field | Recall case field | Type, length | Rule |
|---|---|---|---|
| RecallNumber | Recall number | Text, 40 | Required, unique |
| Title | Recall title | Text, 255 | Full title |
| Title | Short description | Text, 160 | First 160 characters |
| Description | Description | Text, 4,000 | Source of model codes |
| URL | CPSC URL | URL, 1,024 | |
| RecallDate | Recall date | Date | If unreadable, keep the stored date and log a warning |
| LastPublishDate | Last published | Date/time | If unreadable, the recall fails and is retried |
| LastPublishDate | Source last published | Text, 40 | Kept exactly as sent, for audit |
| Products[].Name | Product name | Text, 1,000 | Joined; each entry also gets its own record |
| Products[].NumberOfUnits | Units affected | Text, 255 | Free text |
| Hazards[].Name | Hazard | Text, 1,000 | Joined |
| RemedyOptions[].Option | Remedy | Text, 100 | Joined |
| Remedies[].Name | Remedy instructions | Text, 4,000 | |
| ConsumerContact | Consumer contact | Text, 1,000 | |
| Retailers[].Name | Sold at | Text, 1,000 | |
| Images[0–2].URL | Image URLs | Text, 4,000 | First three |
| Derived | Candidate models | Text, 1,000 | From the description |
| Derived | Content fingerprint | Text, 64 | SHA-256 of the stored content |

**What the data showed.** In a test pull of 77 recalls, the UPC, model and product description fields were always empty. Model codes had to come from the free-text description, and 43 of 77 descriptions contained one. That is why uncertain matches go to a person.

I repeated the check on December 26, 2026, on the 127 recalls published since October 1. The UPC, model and product description fields were still empty, and every publish time was midnight.

## 5. Running it twice is safe (idempotency)

| Layer | Protects against |
|---|---|
| Lookup by recall number before saving | A repeated import |
| Content fingerprint | A second edit on the same day. In the data checked, every publish time was midnight, so the timestamp alone misses it |
| Unique database index on recall number | Two runs creating the same case at once |
| Check of the import log before starting | A late job and a catch-up job both running |
| Rule against a second open task | Two runs creating the same task |

| Saved already? | Timestamp and fingerprint | Action |
|---|---|---|
| No | | Create |
| Yes | Both unchanged | Skip |
| Yes | Either changed | Update and match again |

## 6. Error handling

| Situation | Response | Run status | Last completed date |
|---|---|---|---|
| Timeout, HTTP error, invalid JSON or not a list | Stop at this window; the next run resumes here | Failed | Unchanged |
| Empty list with status 200 | Normal on a quiet day | Success | Moves |
| More than 200 recalls in a window | Halve the window and ask again | Continues | Moves after each part |
| More than 200 recalls in one day | Stop; the request is probably wrong | Stopped | Unchanged |
| One recall cannot be saved | Save the rest; add it to the retry list | Partial | Moves |
| A recall fails 3 times | Pass to a person | Partial | Moves |
| A record has no recall number | Skip it and log it | Continues | Moves |
| The recall lists several products | Keep every entry; send to review | Continues | Moves |

**Known gap:** administrators are not emailed when a run is Failed, Stopped or Partial. The email is planned for the next release (FR-17).

## 7. INT-02: backup file

- An Excel file with one row per recall and 17 columns, used when the API is down.
- Each row goes through the same save and match logic as the API.
- A backup row changes an API-created case only if its publish date is newer.
- It never moves the last completed date, so the API still covers every day.
- Rows with errors are marked with the reason. The other rows still load.

## 8. Support checks

| Check | How often | Act when |
|---|---|---|
| Latest run status in the import log | Daily until FR-17 is built | It is not Success |
| Last completed date | Daily | It is older than yesterday |
| Retry list marked for a person | Weekly | Any row exists |

Volume has not been load tested. A much larger catalog would need an index on model number.
