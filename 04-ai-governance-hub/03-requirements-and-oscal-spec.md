# Requirements and OSCAL specification

## Business requirements

One requirement per challenge outcome, in my words. GOV-BR-19 to 22 were "additional" in the challenge.

| ID | The hub shall let departments… | Objective |
|---|---|---|
| GOV-BR-01 | Keep AI systems aligned with Canadian rules and see which ones a change affects | GOV-BO-01 |
| GOV-BR-02 | Connect enterprise and AI platforms with little customization | GOV-BO-04 |
| GOV-BR-03 | Exchange governance data through standard APIs | GOV-BO-04 |
| GOV-BR-04 | Collect and maintain AI-system information from several sources | GOV-BO-01 |
| GOV-BR-05 | Use open standards and documented interfaces | GOV-BO-04 |
| GOV-BR-06 | Restrict and monitor administrator, support and data access | GOV-BO-03 |
| GOV-BR-07 | Manage residency, retention and deletion without the vendor | GOV-BO-03 |
| GOV-BR-08 | Assess and reassess systems, and find where they do not conform | GOV-BO-02 |
| GOV-BR-09 | Add, change, version, retire and assign rules | GOV-BO-01 |
| GOV-BR-10 | Use the five named Canadian frameworks | GOV-BO-01 |
| GOV-BR-11 | Add other frameworks, such as NIST, ISO and the EU AI Act | GOV-BO-01 |
| GOV-BR-12 | See the requirement, evidence, result and confidence for each finding | GOV-BO-02 |
| GOV-BR-13 | Keep evidence, and know who supplied it | GOV-BO-02 |
| GOV-BR-14 | Use five clear verdicts | GOV-BO-02 |
| GOV-BR-15 | Have people accept, reject or change findings, with a history | GOV-BO-02 |
| GOV-BR-16 | Include data, model and output risks in assessments | GOV-BO-02 |
| GOV-BR-17 | Set baselines and thresholds for data quality | GOV-BO-02 |
| GOV-BR-18 | Monitor outputs for accuracy, fairness, consistency and safety | GOV-BO-02 |
| GOV-BR-19 | Run it on government servers, private cloud or Canadian cloud | GOV-BO-03 |
| GOV-BR-20 | Work fully in English and French | GOV-BO-02 |
| GOV-BR-21 | Govern several departments independently | GOV-BO-03 |
| GOV-BR-22 | Get reports, alerts and tickets in existing tools | GOV-BO-04 |

## Functions and traceability

Every business requirement has a function, and every function has a check. "Auto" means automated tests only. The status of each claim is kept in the project's register, not here.

| ID | The hub shall… | From | Rules and integrations | Checked by |
|---|---|---|---|---|
| GOV-FR-01 | Compare two policy versions and mark each clause unchanged, renumbered, typography only, split or changed | GOV-BR-01 | GOV-RULE-05 | GOV-UAT-01 |
| GOV-FR-02 | Flag changes in obligation words using plain code | GOV-BR-01 | GOV-RULE-04 | GOV-UAT-01, GOV-MET-03 |
| GOV-FR-03 | List affected systems, ranked by impact level, in a repeatable report | GOV-BR-01 | GOV-RULE-06, GOV-NFR-07 | GOV-UAT-02, GOV-MET-04 |
| GOV-FR-04 | Forecast reviewer hours and propose rollout waves | GOV-BR-01 | GOV-RULE-14 | GOV-UAT-14 |
| GOV-FR-05 | Draft checks from policy text for an officer to approve | GOV-BR-09 | GOV-RULE-02, GOV-RULE-04 | GOV-UAT-09, GOV-MET-01, GOV-MET-02 |
| GOV-FR-06 | Version, replace and retire checks, and assign them by profile | GOV-BR-09 | GOV-RULE-07, GOV-RULE-18 | Auto |
| GOV-FR-07 | Supply the five Canadian frameworks as catalogs in both languages | GOV-BR-10, GOV-BR-20 | GOV-RULE-17 | GOV-MET-01, expert review |
| GOV-FR-08 | Load other catalogs and link related checks | GOV-BR-11 | GOV-RULE-07 | Auto |
| GOV-FR-09 | Keep one standard record per AI system | GOV-BR-04 | GOV-RULE-11 | GOV-UAT-02 |
| GOV-FR-10 | Read the ServiceNow inventory through configured field mapping | GOV-BR-02, GOV-BR-04 | GOV-INT-01, GOV-RULE-11 | GOV-UAT-02 |
| GOV-FR-11 | Create one bilingual ServiceNow task per affected system | GOV-BR-02, GOV-BR-22 | GOV-INT-02, GOV-RULE-12, GOV-RULE-13, GOV-RULE-15 | GOV-UAT-03 |
| GOV-FR-12 | Read model versions, metrics and output samples from MLflow | GOV-BR-02, GOV-BR-16, GOV-BR-18 | GOV-INT-03 | Auto |
| GOV-FR-13 | Offer a documented API, webhooks, and OSCAL import and export | GOV-BR-03, GOV-BR-05 | GOV-INT-04, GOV-INT-05 | Auto |
| GOV-FR-14 | Assess a system against its checks, using AI only for judgment | GOV-BR-08 | GOV-RULE-08, GOV-RULE-09 | GOV-MET-05 |
| GOV-FR-15 | Show the clause, evidence, verdict and confidence in plain language | GOV-BR-12 | GOV-RULE-08 | GOV-UAT-05, GOV-MET-06 |
| GOV-FR-16 | Record one of five verdicts and map it to OSCAL | GOV-BR-14 | GOV-RULE-08 | Auto |
| GOV-FR-17 | Compare data, model and output measures with team thresholds | GOV-BR-16, GOV-BR-17, GOV-BR-18 | GOV-INT-03 | Auto |
| GOV-FR-18 | Store evidence with who supplied it and whether they were authorized | GOV-BR-13 | GOV-RULE-03 | GOV-UAT-06 |
| GOV-FR-19 | Let a reviewer accept, accept with remediation, reject, ask for evidence or change the verdict, with a reason | GOV-BR-15 | GOV-RULE-01, GOV-RULE-03, GOV-RULE-10, GOV-RULE-16 | GOV-UAT-04, GOV-UAT-05, GOV-UAT-06 |
| GOV-FR-20 | Seal each decision in a hash-chained log that an auditor can verify | GOV-BR-15 | GOV-RULE-01 | GOV-UAT-07, GOV-UAT-08 |
| GOV-FR-21 | Create a POA&M item for each accepted remediation | GOV-BR-15, GOV-BR-05 | GOV-RULE-01, GOV-RULE-10 | GOV-UAT-05, GOV-UAT-15 |
| GOV-FR-22 | Sign users in through OIDC and enforce their role | GOV-BR-06 | GOV-INT-06, GOV-NFR-05 | GOV-UAT-13 |
| GOV-FR-23 | Let government administrators control retention, deletion, residency and vendor access | GOV-BR-06, GOV-BR-07 | GOV-NFR-05 | Auto |
| GOV-FR-24 | Run the same build in each hosting option | GOV-BR-19 | GOV-NFR-01, GOV-NFR-06 | Deployment test |
| GOV-FR-25 | Provide screens, reports and tasks in both languages | GOV-BR-20 | GOV-RULE-17, GOV-NFR-04 | GOV-UAT-10, GOV-UAT-11, GOV-UAT-12 |
| GOV-FR-26 | Keep each department's data, queue and profile separate | GOV-BR-21 | GOV-RULE-18, GOV-NFR-03 | Auto: `test_tenant_isolation.py` |
| GOV-FR-27 | Notify owners by email when a department has no ServiceNow | GOV-BR-22 | GOV-RULE-11 | Auto |

## Business rules

| ID | Rule |
|---|---|
| GOV-RULE-01 | No finding or fix closes without a person's decision |
| GOV-RULE-02 | The person who last edited a draft check cannot approve it |
| GOV-RULE-03 | A reviewer cannot decide on evidence they supplied |
| GOV-RULE-04 | Plain code, not AI, reads obligation words. A draft that differs from its source is flagged |
| GOV-RULE-05 | A renumbered or typography-only clause does not trigger re-review |
| GOV-RULE-06 | A system with no impact level ranks first. A retired system is excluded |
| GOV-RULE-07 | Check IDs are neutral and never change after publishing, even when clauses are renumbered |
| GOV-RULE-08 | Low confidence becomes "unable to determine", with a named owner and a due date |
| GOV-RULE-09 | "Met" is refused while any evidence in use contains text that looks like instructions to the AI |
| GOV-RULE-10 | "Accept with remediation" needs a description and a due date |
| GOV-RULE-11 | A missing inventory field never blocks an assessment. It creates a data-gap task |
| GOV-RULE-12 | Every ServiceNow write is read back. A dropped field fails the run and is named |
| GOV-RULE-13 | Repeating a sync with no change creates no new task |
| GOV-RULE-14 | If forecast hours exceed capacity, the rollout is staged and the delay is logged. Overdue findings go to the governance lead |
| GOV-RULE-15 | A fix is a task, never an incident, because it is planned work |
| GOV-RULE-16 | Batch approval covers only high-confidence, low-impact "met" findings, with one log record each |
| GOV-RULE-17 | English and French versions of a check share one ID. French accuracy is reported separately |
| GOV-RULE-18 | A department tailors rules in its own profile and never edits the master |

## Quality requirements

| ID | Requirement |
|---|---|
| GOV-NFR-01 | By default, all AI processing stays inside the deployment |
| GOV-NFR-02 | Data is encrypted in transit and at rest, with customer-managed keys |
| GOV-NFR-03 | PostgreSQL row-level security isolates each department |
| GOV-NFR-04 | Screens meet WCAG 2.1 AA |
| GOV-NFR-05 | Access to data and administrator actions is logged |
| GOV-NFR-06 | The hub works with no internet connection |
| GOV-NFR-07 | The same inputs always give the same impact report and content-hash ID |
| GOV-NFR-08 | Speed and hardware use are published for each model size (GOV-MET-07) |

**Department isolation, illustrative policy**

```sql
ALTER TABLE finding ENABLE ROW LEVEL SECURITY;
ALTER TABLE finding FORCE ROW LEVEL SECURITY;

CREATE POLICY department_isolation ON finding
  USING      (tenant_id = nullif(current_setting('app.tenant_id', true), '')::uuid)
  WITH CHECK (tenant_id = nullif(current_setting('app.tenant_id', true), '')::uuid);
```

`USING` limits what a department reads. `WITH CHECK` limits what it writes. If no department is set, the query returns no rows.

The product behaves the same way. Row-level security is on for every tenant table, services connect with a role that cannot bypass it, and a request for another department's record returns 404. The [code check](04-servicenow-and-connector-spec.md#code-check) lists the tests.

## The five frameworks

| Framework | How the hub uses it | Type |
|---|---|---|
| Directive on Automated Decision-Making | Main source of checks for automated decisions | Mandatory where it applies |
| Algorithmic Impact Assessment | Sets the impact level, I to IV, which drives ranking and which checks apply | Required by the Directive |
| Policy on Service and Digital | Wider duties for service, data and technology | Mandatory where it applies |
| AI Strategy for the Federal Public Service 2025–2027 | Direction and commitments | Strategy |
| Guiding principles for the use of AI in government | Good practice | Principles |

The last two are not written as directives. The documents I reviewed do not say whether a "not met" against them should count the same as one against the Directive. See GOV-F-09.

**Bilingual rules**

- Each framework has an English and a French catalog. The same check has the same ID in both.
- French comes from the official French text, not from a translation of the English check.
- A French finding below the confidence threshold goes to a person.
- French wording stays marked as draft until a qualified translator approves it.

## OSCAL 1.1.3 formats

The fragments use invented data, and I checked them against NIST's published 1.1.3 JSON schemas. Custom properties use a placeholder namespace, `https://example.org/ns/oscal`.

### Verdict mapping

OSCAL allows only "satisfied" or "not satisfied", so the exact verdict is kept in a custom property.

| Verdict | `status.state` | `reason` | `implementation-status` | `verdict` property |
|---|---|---|---|---|
| Met | satisfied | pass | implemented | `met` |
| Partially met | not-satisfied | fail | partial | `partially-met` |
| Not met | not-satisfied | fail | planned, or left out | `not-met` |
| Not applicable | satisfied | other | not-applicable | `not-applicable` |
| Unable to determine | not-satisfied | other | left out | `unable-to-determine` |

This mapping is a project convention that government assessors still need to confirm. A tool that reads only `state` will count "not applicable" as satisfied. See GOV-F-03.

### Catalog control: `CAD-ADM-TRANS-01`

```json
{
  "id": "CAD-ADM-TRANS-01",
  "class": "requirement",
  "title": "Provide notice of automated decision-making",
  "params": [
    { "id": "CAD-ADM-TRANS-01_prm_1", "label": "Service delivery channels in use" }
  ],
  "props": [
    { "name": "label", "value": "6.2.1" },
    { "name": "clause-verified", "ns": "https://example.org/ns/oscal", "value": "false" }
  ],
  "parts": [
    {
      "id": "CAD-ADM-TRANS-01_smt",
      "name": "statement",
      "prose": "Provide notice through all service delivery channels in use ({{ insert: param, CAD-ADM-TRANS-01_prm_1 }}) that the decision will be made or assisted by an automated decision system."
    }
  ]
}
```

The wording is illustrative. `clause-verified` stays `false` until someone checks the number against the [current Directive](https://www.tbs-sct.canada.ca/pol/doc-eng.aspx?id=32592). The clause number is only a label, so renumbering never changes the ID.

### `assessment-results`

```json
{
  "assessment-results": {
    "uuid": "8f1c2e3a-0000-4000-8000-000000000020",
    "metadata": {
      "title": "Benefits Triage Assistant: reassessment after a Directive update",
      "last-modified": "2026-11-22T14:35:00Z",
      "version": "1.0",
      "oscal-version": "1.1.3"
    },
    "import-ap": { "href": "assessment-plan-benefits-triage.json" },
    "results": [
      {
        "uuid": "8f1c2e3a-0000-4000-8000-000000000021",
        "title": "Reassessment, rulebook version 3.1",
        "description": "Started by a change to the notice requirement.",
        "start": "2026-11-20T09:00:00Z",
        "reviewed-controls": {
          "control-selections": [
            { "include-controls": [ { "control-id": "CAD-ADM-TRANS-01" } ] }
          ]
        },
        "observations": [
          {
            "uuid": "8f1c2e3a-0000-4000-8000-000000000022",
            "description": "Notice templates exist for the online portal. None found for telephone or in person.",
            "methods": ["EXAMINE"],
            "collected": "2026-11-22T14:30:00Z",
            "relevant-evidence": [
              { "href": "evidence/notice-templates-online-v2.pdf", "description": "Online notice templates, version 2" }
            ]
          }
        ],
        "findings": [
          {
            "uuid": "8f1c2e3a-0000-4000-8000-000000000023",
            "title": "Notice of automated decision-making",
            "description": "Notice is given on one of the channels in use.",
            "props": [
              { "name": "verdict", "ns": "https://example.org/ns/oscal", "value": "partially-met" },
              { "name": "confidence", "ns": "https://example.org/ns/oscal", "value": "0.72" }
            ],
            "target": {
              "type": "statement-id",
              "target-id": "CAD-ADM-TRANS-01_smt",
              "status": { "state": "not-satisfied", "reason": "fail" },
              "implementation-status": { "state": "partial" }
            },
            "related-observations": [
              { "observation-uuid": "8f1c2e3a-0000-4000-8000-000000000022" }
            ]
          }
        ]
      }
    ]
  }
}
```

### `decision-record`

OSCAL has no object for a human review decision, so this format is the hub's own. Each record holds the hash of the one before it.

```json
{
  "decision-record": {
    "uuid": "8f1c2e3a-0000-4000-8000-000000000030",
    "finding-uuid": "8f1c2e3a-0000-4000-8000-000000000023",
    "control-id": "CAD-ADM-TRANS-01",
    "system-id": "benefits-triage-assistant",
    "tenant": "dept-example",
    "action": "accept-with-remediation",
    "verdict-before": "partially-met",
    "verdict-after": "partially-met",
    "confidence-at-review": 0.72,
    "reviewer": { "id": "governance-officer-01", "role": "Governance Officer", "authorized": true },
    "timestamp": "2026-11-25T16:42:00Z",
    "annotation": "Agree. Owner to deliver telephone and in-person notice scripts.",
    "remediation": { "servicenow-task": "TASK0012345", "due": "2026-12-25" },
    "previous-record-hash": "sha256:<hash of the previous record>",
    "record-hash": "sha256:<hash of this record>"
  }
}
```

A chain alone cannot show that someone rebuilt the whole log. The hub therefore keeps checkpoints outside the database, including in ServiceNow work notes, and compares them when an auditor selects Verify.

### `plan-of-action-and-milestones`

```json
{
  "plan-of-action-and-milestones": {
    "uuid": "8f1c2e3a-0000-4000-8000-000000000040",
    "metadata": {
      "title": "POA&M: Benefits Triage Assistant",
      "last-modified": "2026-11-25T16:45:00Z",
      "version": "1.0",
      "oscal-version": "1.1.3"
    },
    "system-id": { "id": "benefits-triage-assistant" },
    "poam-items": [
      {
        "uuid": "8f1c2e3a-0000-4000-8000-000000000041",
        "title": "Missing telephone and in-person notices",
        "description": "Notice is not given on every service channel.",
        "props": [
          { "name": "control-id", "ns": "https://example.org/ns/oscal", "value": "CAD-ADM-TRANS-01" },
          { "name": "servicenow-task", "ns": "https://example.org/ns/oscal", "value": "TASK0012345" }
        ],
        "related-findings": [
          { "finding-uuid": "8f1c2e3a-0000-4000-8000-000000000023" }
        ]
      }
    ]
  }
}
```

### How one check travels

```mermaid
flowchart LR
    A[Catalog control CAD-ADM-TRANS-01] --> B[Profile: Level II and above] --> C[assessment-results finding] --> D[decision-record] --> E[POA&M item] --> F[ServiceNow task]
```

## Review findings

Gaps found by comparing the proposal, the BA documents and public sources.

| ID | Finding | Recommendation |
|---|---|---|
| GOV-F-01 | The proposal lets a fix close automatically after a passed re-check. GOV-RULE-01 says a person must decide | The re-check recommends closure and a reviewer confirms. Add GOV-UAT-15 |
| GOV-F-02 | The proposal shows S3 storage and a message queue, but both were later cut | Tell evaluators before a demo, with the logged reason |
| GOV-F-03 | "Not applicable" exports as "satisfied", so another tool may overstate compliance | Report "not applicable" separately, and tell receivers to read the `verdict` property |
| GOV-F-04 | The release gate compares only with the current release, so the first one has no minimum to pass | Agree a minimum for each measure and language before the pilot |
| GOV-F-05 | The licensing claim about the competing product may be out of date | Get written terms, and lead with Canadian content, French and open data |
| GOV-F-06 | The French UAT case repeats only 7 of the other 9 cases | Add GOV-UAT-11 and GOV-UAT-12 |
| GOV-F-07 | Sign-in by role is in UAT scope, but no case tests it | Add GOV-UAT-13 |
| GOV-F-08 | No rule covers English and French texts that carry different obligation words | Send both to an officer and block publishing until resolved |
| GOV-F-09 | Findings against a strategy or principles may look the same as findings against a directive | Label each check mandatory or advisory, and report them separately |
