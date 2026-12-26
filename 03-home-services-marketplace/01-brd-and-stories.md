# BRD and stories

## 1. Scope

| In release 1 | Done by hand in release 1 | Open before launch |
|---|---|---|
| Search, business pages, claims, quote requests, reviews, business dashboard, operations console, advertising, help assistant, 12 languages | Passing quotes to unclaimed businesses by phone; checking claim documents | Hosting, domain, legal review, copyright agent registration |

**Constraint:** requirements kept arriving during the build, including a privacy and security checklist mid-project. Each round became a short list agreed before building.

## 2. Stakeholders

| Stakeholder | Needs | Involvement |
|---|---|---|
| Platform owner | A credible, compliant product ready to launch | Sets priorities; the only approver of scope |
| Homeowners | Find, compare and contact trades | End users |
| Trade businesses | Control their listing, receive quotes, collect reviews | End users |
| Operations team | Clear queues and decisions | Approves, verifies, forwards, moderates |
| Advertisers | Honest view and click counts | Buy banner space |
| Compliance and legal | Privacy, copyright and consumer rules met | Checklist reviewed; final review open |

## 3. Business requirements

| ID | Requirement |
|---|---|
| BR-01 | Homeowners can search, compare and open a page for each business |
| BR-02 | A local directory exists at launch, and new businesses can register |
| BR-03 | Owners can claim their listing after staff verify them |
| BR-04 | A structured quote request reaches the business |
| BR-05 | Businesses can invite reviews, and reviews are moderated |
| BR-06 | Businesses can manage their profile, quotes and review requests |
| BR-07 | The operator can approve, verify, moderate and monitor |
| BR-08 | The operator can earn advertising revenue |
| BR-09 | Visitors can describe a need in plain words and get real listings |
| BR-10 | The brand is consistent and easy to find and share |
| BR-11 | Security, privacy and consumer-protection duties are met |
| BR-12 | The product works in 12 languages |

## 4. The main process: a quote request

```mermaid
flowchart TD
    A[Customer submits the quote form] --> B[Check form and postal code]
    B --> C[Save request; email confirmation if an address was given]
    C --> D{Has the business claimed its listing?}
    D -->|Yes| E[Business is emailed and sees it on its dashboard]
    E --> F[Business contacts the customer]
    D -->|No| G[Operations is emailed and sees it in the console]
    G --> H[Operations calls the listed number]
    H --> I{Reached?}
    I -->|Yes| J[Mark contacted; invite the business to claim]
    J --> F
    I -->|No| K[Note it and try again]
    K --> H
    F --> L[Mark closed]
```

The retry loop has no limit today. See finding F-01.

## 5. Stories and acceptance criteria

US-13 to US-16 were added for this case study, because their requirements had no story.

| ID | Requirement | Story | Acceptance criteria |
|---|---|---|---|
| US-01 | FR-01 Search and sort | As a homeowner, I search by trade, city or postal code | Given a trade and postal code, when I search, then businesses matching both are listed. Given no match, then I see a clear message |
| US-02 | FR-01, FR-02 Business page | As a homeowner, I compare businesses | Given results, when I pick one of 8 sort options, then the list reorders. Given a result, when I open it, then I see hours, rates, services and reviews |
| US-03 | FR-04 Claim a listing | As an owner, I claim my listing | Given I create an account, then my age is checked first. Given I upload proof, when I submit, then the claim is pending and operations is emailed |
| US-04 | FR-05 Decide a claim | As operations, I verify claims | Given a pending claim, when I approve it, then the owner controls the listing. When I reject it, then the owner is emailed the reason. Either way, the documents are deleted |
| US-05 | FR-06 Request a quote | As a homeowner, I send one structured request | Given a completed form, when I submit it, then it is saved, and a confirmation is sent if I gave an email |
| US-06 | FR-07 Route a quote | As operations, I pass on requests for unclaimed businesses | Given a claimed business, then it receives the request directly. Given an unclaimed one, then the request appears in my console |
| US-07 | FR-08 Collect a review | As a business, I invite a customer to review me | Given an approved business, when it sends an invitation, then the customer can rate 1 to 5 stars and comment. The link works once and expires after 14 days |
| US-08 | FR-08, FR-10 Moderate | As operations, I hold suspicious reviews | Given a review looks like spam, when it is submitted, then it is held and not published |
| US-09 | FR-11 Advertising | As the operator, I control ads | Given at least half of an ad is on screen, then one view is counted. Given the site switch is off, then no ad shows |
| US-10 | FR-12 Help assistant | As a homeowner, I describe my problem | Given an unclear need, then it asks a question. Given the AI is unavailable, then a keyword search answers. It recommends only real listings |
| US-11 | FR-10 Staff sign-in | As operations, I sign in securely | Given a correct password, then I cannot enter until the second step is done |
| US-12 | FR-10 Audit | As operations, I need a trusted record | Given a staff decision, when it completes, then it is logged with a name, and any later change can be detected |
| US-13 *(added)* | FR-03 Register | As a new business, I list myself | Given a valid postal code and accepted terms, when I register, then my profile is pending and not in search. When operations approves it, then it appears |
| US-14 *(added)* | FR-09 Dashboard | As a claimed business, I manage my profile | Given I change my hours, when I save, then my public page shows them. Given another business's profile, then I cannot open or change it |
| US-15 *(added)* | FR-13 Brand and sharing | As the operator, I want pages found and shared | Given a business page is shared, then a preview with its name and image appears. Given an approved business, then it is in the sitemap |
| US-16 *(added)* | FR-14 Languages | As a visitor, I use my language | Given I choose a language, when I move between pages, then it stays selected and no label is left untranslated |

## 6. Business rules

| ID | Rule |
|---|---|
| RULE-01 | A registered business is hidden from search until operations approves it |
| RULE-02 | A claim gives control only after staff verify it |
| RULE-03 | Claim documents are encrypted, every view is logged, and they are deleted at the decision |
| RULE-04 | When staff call to verify a claim, they use the number already on the listing, never the one on the claim |
| RULE-05 | A quote goes to the business if claimed, otherwise to operations |
| RULE-06 | A business cannot edit or delete a customer's review; only operations can remove one, with a reason |
| RULE-07 | A customer who unsubscribes from review requests is never emailed one again |
| RULE-08 | Only a super admin can change ads, after confirming their identity again |
| RULE-09 | Quote requests and claim records (without documents) are kept 24 months |
| RULE-10 | Script ads load only after the visitor accepts advertising cookies |

RULE-04 protects against someone claiming a listing with their own phone number.

## 7. Review findings

The project had a summary, a requirements document and operating procedures, written at different times. I compared them and found eight issues.

| ID | Finding | Why it matters | Recommendation | Owner |
|---|---|---|---|---|
| F-01 | A quote for an unclaimed business can be lost. The procedure says no request is lost, but the number of call attempts was never agreed and the customer is not told of failure | The customer waits for a call that never comes | Agree a limit, such as 3 attempts in 2 business days. Then tell the customer and suggest similar businesses | Platform owner |
| F-02 | A claimed business can ignore a request and nobody notices | Same harm, and no queue shows it | Flag requests not opened after an agreed time | Platform owner |
| F-03 | Proof for a claim is described two ways: a registration document **and** photo ID, or any one of three options | Staff could reject valid claims or accept weak ones | One rule: one document linking the person to the business. Ask for photo ID only when that is not enough | Operations |
| F-04 | The verification call is described as always required, and as required only "where in doubt" | A test cannot pass both | Always call before approving, because a wrong approval hands over a business's listing | Operations |
| F-05 | Uploading photo ID may collect more than needed. The Privacy Commissioner's retail guidance favours examining ID over recording it [1] | Copies of ID are the most sensitive data held | Confirm necessity in the privacy review; let owners cover ID numbers | Privacy lead |
| F-06 | The customer agrees to share details "with that business", but for unclaimed listings operations staff read them and pass them on | The notice does not describe what happens | Say so on the form when the listing is unclaimed | Privacy lead |
| F-07 | Copyright steps follow the U.S. notice-and-takedown process only. Canada's Copyright Act requires a notice to be forwarded and records kept for 6 months, or 1 year if a claim is filed [2] | A valid Canadian notice could be mishandled | Add a Canadian path; counsel to confirm which duties apply | Legal |
| F-08 | Businesses choose which customers to invite, so ratings may lean positive | Homeowners could read them as a full picture | Label them "Reviews from customers invited by the business" | Platform owner |

## Sources

1. [Privacy Commissioner: collection of driver's licence numbers](https://www.priv.gc.ca/en/privacy-topics/sins-and-drivers-licences/drivers-licences/guide_edl/) and [photo identification guidance](https://www.priv.gc.ca/en/privacy-topics/identities/identification-and-authentication/02_05_d_34_tips/)
2. [Copyright Act, section 41.26](https://laws-lois.justice.gc.ca/eng/acts/C-42/section-41.26.html)
