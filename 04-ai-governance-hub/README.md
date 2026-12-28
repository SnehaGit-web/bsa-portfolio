# Canadian AI Governance Hub

A prototype and proposal for a Shared Services Canada (SSC) challenge. When a federal AI rule changes, the hub finds every AI system it affects, sends tasks to the owners, re-checks the evidence, and records each human decision in a log that shows any later edit.

**My role:** business analyst and developer. I gathered the requirements from the challenge notice and policy documents, and through email, calls and demos. I worked with an AI coding assistant, and every change was reviewed and tested before it was merged.

**Status:** proposal dated November 25, 2026, submitted. The outcome is pending. The prototype has run only on invented data and test accounts.

## At a glance

| Item | Detail |
|---|---|
| Problem | Compliance is tracked by hand. Each policy change means re-reading the rule, finding the systems and redoing assessments |
| Users | Governance officer, governance lead, reviewer, auditor, system owner |
| Stack | Python, FastAPI, PostgreSQL, OSCAL 1.1.3, ServiceNow, Kubernetes |
| Rules covered | Five Canadian frameworks, in English and French |
| Scope | 22 challenge outcomes: 18 mandatory, 4 additional |
| Evidence | 75 testable claims: 50 proven by automated tests, 23 waiting for real data or outside review, 2 cut |

## Five services

```mermaid
flowchart LR
    SN[ServiceNow] <--> CH
    ML[MLflow] --> CH
    API[Open API and webhooks] <--> CH
    CH[1 Connector Hub] --> AE[3 Assessment Engine]
    LR[2 Living Rulebook] --> AE
    AE --> RD[4 Review Desk and Evidence Vault]
    RD -->|tasks| CH
    CC[5 Control Centre: sign-in, roles, departments, dashboard] -.-> CH
    CC -.-> LR
    CC -.-> RD
```

| Service | Job |
|---|---|
| Connector Hub | Turns outside records into one standard AI-system record; sends tasks back |
| Living Rulebook | Holds each policy as versioned OSCAL checks, with its source clause |
| Assessment Engine | Uses plain code for facts and an AI model for judgment; drafts one of five verdicts |
| Review Desk and Evidence Vault | People decide; evidence, decisions and fixes are linked |
| Control Centre | Sign-in, roles, department separation, retention settings, bilingual dashboard |

**Changed since the proposal:** separate S3 evidence storage and a message queue were in the November 25 design. Both were cut on December 1, 2026, and the reason was logged.

## Position against ServiceNow AI Control Tower

The hub complements ServiceNow. It reads the inventory from standard CMDB tables and writes tasks to one custom table, `u_govhub_task`. **The hub itself needs no AI governance add-on.** A department should still confirm that its agreement covers the custom table.

| Need | AI Control Tower, from public material | This hub |
|---|---|---|
| Canadian federal rules | [June 2026 packs](https://www.servicenow.com/community/si-control-tower-articles/ai-control-tower-what-s-new-in-the-june-2026-release/ta-p/3561445) cover California, Colorado and the EU. I found no Canadian federal pack | Five Canadian frameworks as OSCAL catalogs |
| French and English rule content | No Canadian content found in either language | Both languages; French accuracy to be measured separately |
| A directive changes | Content follows the vendor's releases | Drafts the changed checks from the new text; an officer approves |
| AI built outside ServiceNow | [Connects to outside platforms](https://www.servicenow.com/docs/r/intelligent-experiences/aict-landing.html). Licence terms need confirming, see below | MLflow connector and open API |
| Data format | ServiceNow records | OSCAL, which other tools can read |
| Where it runs | ServiceNow's hosted platform | Government servers, private cloud or Canadian cloud |

> **Licensing must be re-checked before anyone relies on it.** The proposal says that governing outside AI needs a separate Enterprise AI licence. ServiceNow changed its packaging in 2026, and [a 2026 community guide](https://www.servicenow.com/community/upgrades-and-patching-forum/servicenow-ai-native-licensing-in-2026-a-practical-guide-to/m-p/3565858) describes Control Tower as bundled. Ask the ServiceNow account team for written terms. The hub's stronger advantages are Canadian content, French, and open data. See [GOV-F-05](03-requirements-and-oscal-spec.md#review-findings).

## Documents

| File | Contents |
|---|---|
| [01 Business case](01-business-case-and-positioning.md) | Problem, options, security and hosting, delivery plan |
| [02 Workflows](02-governance-workflows-and-hitl.md) | Rule-change loop, reviewer capacity, human decision points |
| [03 Requirements and OSCAL](03-requirements-and-oscal-spec.md) | Requirements, rules, data formats, traceability, findings |
| [04 ServiceNow and connectors](04-servicenow-and-connector-spec.md) | Field mapping, tasks, MLflow, API, sign-in |
| [05 Accuracy and verification](05-ai-accuracy-and-verification-plan.md) | Seven measures, release gate, tests, UAT |

## ID guide

`GOV-BO` objective → `GOV-BR` business requirement → `GOV-FR` function → `GOV-RULE` / `GOV-NFR` / `GOV-INT` → `GOV-MET` accuracy measure or `GOV-UAT` test. `GOV-WS` is a workstream and `GOV-F` is a review finding.

These IDs were assigned for this case study. The project's own claims register uses different ones.
