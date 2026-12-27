# Business case and positioning

## Problem

| What people see | Cause |
|---|---|
| Spreadsheets, emails and scattered documents | No single record of AI systems and their compliance |
| Slow response when a rule changes | Rules are prose, not versioned checks that software can use |
| Nobody can say which systems a change affects | No link from rule to check to system |
| Weak audit trail | Evidence and decisions are not captured when they happen |
| Tools do not share data | Closed products and custom integrations |

**Cost of doing nothing:** systems drift out of compliance unnoticed, and a biased or unexplained decision could affect someone's benefits or services.

## Objectives

| ID | Objective | Measure | Baseline |
|---|---|---|---|
| GOV-BO-01 | Know quickly what a rule change affects | Time from new policy text to an approved impact report | To be measured in a pilot |
| GOV-BO-02 | Make every compliance decision explainable | Share of closed findings with a clause, evidence, a named reviewer and a reason | To be measured in a pilot |
| GOV-BO-03 | Keep government data under Canadian control | No policy text, evidence or finding sent to an outside AI service by default | Design rule |
| GOV-BO-04 | Fit the tools departments already use | Departments set up through configuration, with no code change | To be measured in a pilot |

The project has no dollar savings estimate, because current effort has not been measured. A pilot should time a manual reassessment first.

## Options

| Option | For | Against | View |
|---|---|---|---|
| 1. Keep the manual process | No new system | Every cause above remains | Rejected |
| 2. Write Canadian controls in a governance product already owned | Familiar platform; vendor support | The department writes and maintains the rules in both languages; hosting and data format follow the product | Fair choice where the product is already in use |
| 3. Build a hub that works beside ServiceNow | Canadian rules, both languages, open data, runs anywhere | A new product to run, secure and support; AI accuracy must be proven | **Proposed** |

**What would change the choice:** a vendor publishing a maintained Canadian pack in both languages, or accuracy results too weak to save reviewer time.

## Security and hosting

The design targets Protected B and is mapped to ITSG-33. **It has not been assessed or authorized.**

| Topic | Design |
|---|---|
| Hosting | One Kubernetes build, compatible with OpenShift, for government servers, private cloud or a Canadian-region cloud |
| Air-gapped sites | No outbound calls are needed. New policy versions and models arrive by controlled import |
| AI model | Self-hosted open-weight model by default. Only a government administrator can turn on a Canadian-region cloud model |
| Data control | Government administrators set residency, retention and deletion. Vendor support access is off unless granted |

| ITSG-33 family | Design measure | Requirement |
|---|---|---|
| Access control (AC) | Roles, department isolation, vendor access off | GOV-FR-22, GOV-FR-23, GOV-FR-26 |
| Identification and authentication (IA) | OIDC sign-in, signed tokens | GOV-FR-22 |
| Audit and accountability (AU) | Access logs, hash-chained decisions | GOV-FR-20, GOV-NFR-05 |
| System and communications protection (SC) | Encryption, customer-managed keys, no outbound calls | GOV-NFR-01, GOV-NFR-02 |
| Risk assessment (RA) | Measured model limits; expert review | GOV-NFR-08 |

This is an analyst's starting map. The security assessor confirms the controls and the current Cyber Centre profile. For cloud, that is now the [CCCS Medium profile](https://www.canada.ca/en/government/system/digital-government/modern-emerging-technologies/cloud-computing/government-canada-security-control-profile-cloud-based-it-services.html). Protected B data is [kept in Canada by default](https://www.canada.ca/en/government/system/digital-government/digital-government-innovations/cloud-services/direction-electronic-data-residency.html).

## Phase 1 plan

The riskiest work comes first.

```mermaid
flowchart LR
    W1[1 Golden set] --> W2[2 Core services] --> W3[3 Connectors] --> W4[4 Accuracy harness] --> W5[5 Demo environment]
    W1 -.->|test data| W4
```

| ID | Workstream | Done when |
|---|---|---|
| GOV-WS-01 | Golden set: map the five frameworks to checks by hand | Clause numbers match the published texts; experts agree the wording |
| GOV-WS-02 | Core services: rulebook, assessment, review desk, control centre | One rule change runs from start to a recorded decision |
| GOV-WS-03 | Connectors: ServiceNow, MLflow, open API | Records sync twice with no duplicate; writes are read back |
| GOV-WS-04 | Accuracy harness in English and French | Results published for each measure and model size |
| GOV-WS-05 | Demo environment with a deliberately messy inventory | A user follows a policy change to the impact report, tasks and hours forecast |

**Position now:** software was demoed at each of 13 milestones. GOV-WS-01 still needs annotators and a translator, so GOV-WS-04 has no published accuracy results.

## Risks

| Risk | Response | Owner |
|---|---|---|
| The AI misreads a rule or sounds too sure | Golden set, plain code for facts, low confidence becomes "unable to determine", people decide | Governance officer |
| French is weaker than English | Separate French scores; qualified translator | Translator |
| Inventories are incomplete or customized | Mapping by configuration; a gap creates a task and does not block | System owner |
| No GPU, or a slow security review | Test several model sizes and publish hardware needs; design to controls early | Security assessor |
| Reviewers are overloaded by a large change | Forecast hours and stage the rollout | Governance lead |
