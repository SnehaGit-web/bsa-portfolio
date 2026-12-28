# Canadian privacy and compliance

This is analyst input to the privacy impact assessment, not legal advice. The privacy lead approves it.

## Who is responsible

The shop decides why it collects its customers' data, so it is accountable to them. Appointly handles that data for the shop. This affects every message and privacy request: a customer asks the shop, and Appointly gives the shop the tools to answer.

| Role | Duty | Position |
|---|---|---|
| Shop owner | Accountable for the shop's customer data. By default, the person with the highest authority is also its privacy officer under Law 25 | Tell owners during onboarding |
| Appointly privacy officer | Accountable for Appointly's own data and its providers. Title and contact details must be published [12] | **Open:** name the person and publish the details |
| Privacy lead | Approves the assessment and retention periods | Has a veto on data use |

## Where data goes

"Hosted in Canada" is true for the database and the app, **not** for every provider.

| ID | Service | Personal data | Location | Position |
|---|---|---|---|---|
| — | Supabase (database, files) | All booking and customer data | [Canada Central is available](https://supabase.com/docs/guides/platform/regions) | Confirm the project uses it |
| — | Vercel (web and server code) | Data in use | [Montréal region is available](https://vercel.com/changelog/introducing-the-montreal-canada-vercel-region-yul1) | Must be set; it is not the default |
| APP-INT-01 | Stripe (subscriptions) | Owner's billing details | Not checked | Assess |
| APP-INT-02 | Resend (email) | Customer name, email, booking details | [Account data, including email records, is stored in the United States](https://resend.com/docs/dashboard/domains/regions) | **Assess before launch** (APP-F-05) |
| APP-INT-03 | Expo Push | Device token, alert text | Not checked | Assess; keep names out of alerts |
| APP-INT-04 | Twilio (SMS, off by default) | Phone number, message | [No Canadian region is listed](https://www.twilio.com/docs/global-infrastructure/understanding-twilio-regions) | Assess before turning it on |
| APP-INT-05 | CAPTCHA provider | IP address, browser signals | Not checked | Assess |
| APP-INT-06 | Error tracking and analytics | Technical data | Not checked | Remove personal details; analytics only with consent |

**What this means:** every booking confirmation sends personal data to the United States. The law may allow this, but the public promise must say so, and a Quebec shop needs an assessment first (APP-CMP-07).

**Options for email:** keep Resend with an assessment and a clear notice, or move to a provider that stores data in Canada. This is a decision for the privacy lead and product owner.

## Compliance matrix

"Gap" means the project has no requirement for the obligation.

| ID | Obligation | Law | How the product responds | Traces to | Position |
|---|---|---|---|---|---|
| APP-CMP-01 | Consent, sender identity and a working unsubscribe for commercial messages [1] | CASL | Consent record per channel and purpose; unsubscribe in each message | APP-NFR-07, APP-FR-30, APP-RULE-18 | Covered |
| APP-CMP-02 | Messages that only complete or confirm an agreed transaction do not need consent, but identity and unsubscribe rules still apply [1] | CASL | Keep promotions out of booking emails | APP-FR-27 | **Clarify** in templates |
| APP-CMP-03 | Act on an unsubscribe without delay, at most 10 business days [2] | CASL | Opt-out exists; no time limit is stated | APP-FR-30 | **Gap** (APP-F-07) |
| APP-CMP-04 | The sender must be able to prove consent [3] | CASL | Consent date, purpose and withdrawal date are stored | APP-NFR-07 | Covered, but see APP-F-09 |
| APP-CMP-05 | Answer access requests in writing within 30 days [4][5] | PIPEDA, Law 25 | Export and deletion tools | APP-FR-38, APP-FR-39, APP-NFR-08 | Covered; planned build |
| APP-CMP-06 | The business stays accountable for data sent to a provider [6] | PIPEDA | Contract review of each provider | APP-INT-01 to 06 | Open |
| APP-CMP-07 | Privacy assessment before personal information leaves Quebec, including to another province or a cloud provider [7] | Law 25 | Assessment planned. Canadian hosting alone does not satisfy this | APP-NFR-06 | Open (APP-F-05) |
| APP-CMP-08 | Tell people when technology is used to identify, locate or profile them [8] | Law 25 | The reliability badge may count as profiling | APP-RULE-13 | **Gap** (APP-F-06) |
| APP-CMP-09 | Report breaches with a real risk of significant harm; keep a record of every breach for 24 months [9][10] | PIPEDA | None | None | **Gap** (APP-F-07) |
| APP-CMP-10 | Keep a register of all confidentiality incidents for 5 years [11] | Law 25 | None | None | **Gap** (APP-F-07) |
| APP-CMP-11 | Name a privacy officer and publish the title and contact details [12] | Law 25 | None | APP-D-13 | **Gap** |
| APP-CMP-12 | Consent is clear, free, informed and given for specific purposes [12] | Law 25 | Separate choices for each purpose, proposed below | APP-NFR-07 | **Proposed** |
| APP-CMP-13 | Give people their computerized data in a structured, commonly used format, in force since September 22, 2024 [5] | Law 25 | Export in a common format | APP-FR-38, APP-FR-39 | Covered; planned build |

## Consent by purpose

This is a proposed design. One tick box for everything is not enough. Every optional choice starts switched off.

| Purpose | Needed to book? | How it is asked | How it stops |
|---|---|---|---|
| Booking messages: received, accepted, changed | Yes | Explained on the booking page | Ends with the booking |
| Email reminders | No | Its own choice | Link in each reminder |
| SMS reminders, only if the shop has SMS on | No | Its own choice, next to the phone number | Reply STOP, or the link |
| Marketing | No | Its own choice, naming the shop | Unsubscribe link |
| Analytics | No | Cookie notice | Cookie settings |

**Acceptance criteria**
- Given a customer agrees only to email reminders, when the shop turns on SMS, then that customer gets no text.
- Given a customer stops reminders, when their booking changes, then they still get the change message.

## Export and deletion

```mermaid
flowchart TD
    A[Customer asks the shop] --> B[Shop records the request; 30 days start]
    B --> C{Is it really this person? Email code}
    C -->|No| D[Refuse and record why]
    C -->|Yes| E{What is asked?}
    E -->|Copy| F[Export this shop's data only, in a common format]
    E -->|Delete| G{Must anything be kept by law?}
    G -->|Yes| H[Delete the rest; tell the person what stays and why]
    G -->|No| I[Delete or make anonymous]
    F --> J[Reply in writing and log the action]
    H --> J
    I --> J
    D --> J
```

- **Same person, two shops:** each shop answers only for its own data.
- **Copies at providers:** a deletion must also cover the email and SMS providers. Record how long each keeps its logs.
- **Reminder:** alert the shop at day 20, so that no request passes 30 days. This is a proposed rule.

## Retention

| Data | Proposed period | Reason |
|---|---|---|
| Bookings and customers | Life of the account plus 2 years, then deleted or made anonymous | Business records, disputes |
| Notification logs | 12 months | Troubleshooting, consent evidence |
| Consent records | While consent applies plus 3 years | Proof of consent |
| Closed business | Purged within 30 days, except consent records (APP-F-09) | Erasure |

These are proposals for the privacy lead, not legal minimums.

## Languages

The product has nine languages: English, French, Spanish, Portuguese, Polish, Arabic, Hindi, Tamil and Chinese (APP-FR-40, APP-NFR-18). **The other eight are machine-drafted and need native review before launch**, consent and privacy text first.

| Item | Requirement |
|---|---|
| All text | Comes from translation files, including errors, emails and SMS |
| Consent and privacy text | Reviewed by a qualified translator, because a wrong word can make consent invalid |
| Missing translation | The build check fails instead of showing English silently |
| Arabic | The whole layout runs right to left. Times, phone numbers and emails still read left to right |
| Dates and money | Shown in the user's format; prices stay in Canadian dollars |
| Quebec launch | Counsel confirms the French-language duties for shops and their customers |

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
12. [Quebec private-sector privacy act, P-39.1](https://www.legisquebec.gouv.qc.ca/en/document/cs/p-39.1)
