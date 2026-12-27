# ServiceNow and connector specification

**Verified:** task creation was run on a live ServiceNow developer instance. No department's production instance has been connected.

## Integrations

| ID | Integration | Direction | Carries | Function |
|---|---|---|---|---|
| GOV-INT-01 | ServiceNow CMDB | In | AI-system inventory | GOV-FR-10 |
| GOV-INT-02 | ServiceNow `task` | Out, then read back | Reassessment and remediation tasks | GOV-FR-11 |
| GOV-INT-03 | MLflow | In | Model versions, performance and fairness metrics, output samples | GOV-FR-12, GOV-FR-17 |
| GOV-INT-04 | Open API, documented in OpenAPI | Both | Systems, evidence, findings, OSCAL files | GOV-FR-13 |
| GOV-INT-05 | Webhooks | Out | Alerts | GOV-FR-13 |
| GOV-INT-06 | OIDC identity provider | In | Identity and role | GOV-FR-22 |

Jira, Teams and cloud machine-learning platforms are Phase 2.

## GOV-INT-01: reading the inventory

Departments customize ServiceNow, so mapping is configuration, not code.

**Illustrative mapping file.** The table and field names are examples that each department confirms.

```toml
[source]
table = "cmdb_ci_business_app"
unique_key = "sys_id"

[fields]
name = "name"
owner = "owned_by"
purpose = "short_description"
lifecycle = "install_status"
impact_level = "u_ai_impact_level"   # custom field; name differs by department

[impact_level.values]
"Level 1" = "I"
"Level 2" = "II"
"Level 3" = "III"
"Level 4" = "IV"

[missing]
impact_level = "rank_first_and_create_data_gap_task"
owner = "create_data_gap_task"
```

| Situation | What the hub does |
|---|---|
| Field is empty | Continues the assessment and creates a data-gap task (GOV-RULE-11) |
| Impact level is missing | Ranks the system first (GOV-RULE-06) |
| Value is not in the map | Treats it as missing and lists it for the administrator. It never guesses |
| System is retired | Leaves it out of the impact report |
| Lifecycle codes differ by table | Uses a separate code list for each inventory table |

The last row came from testing on a real developer instance, where business applications used their own lifecycle codes.

## GOV-INT-02: creating tasks

```mermaid
sequenceDiagram
    participant L as Governance lead
    participant H as Connector Hub
    participant S as ServiceNow
    L->>H: Confirm the rollout plan
    H->>S: Look for a task with this key
    alt No task exists
        H->>S: Create the task
    else Task exists and is unchanged
        H->>H: Do nothing
    else Task exists and content changed
        H->>S: Update the task
    end
    H->>S: Read the task back
    alt Every field matches
        H->>H: Record success
    else A field was dropped or changed
        H->>L: Fail the run and name the field
    end
```

| Hub data | `task` field | Rule |
|---|---|---|
| Hub ID for system and rule change, or for a remediation | `correlation_id` | One task per key; proposed field, confirm on the instance |
| Title in English and French | `short_description` | Both languages |
| Evidence needed, clause, link to the finding | `description` | Both languages; no evidence content |
| Owning group | `assignment_group` | From the inventory; a gap creates a data-gap task |
| Priority | `priority` | From the impact level |
| Due date | `due_date` | From the confirmed plan |
| Decision-log checkpoint | `work_notes` | Lets an auditor check the log from outside the hub |

**Why `task` and not `incident`:** a fix is planned work, not an outage. Incidents would distort service-desk reporting and response targets.

**Why read back:** ServiceNow can accept a request but ignore a field that the account cannot write or that does not exist. A success code alone does not prove the data was saved.

### Setup on the instance

- Custom fields and access rules ship as an **update set** (XML). The department previews it in a non-production instance before committing it.
- The hub uses its own service account with only the access it needs: read on the inventory tables, and create, read and update on tasks.
- A setup check writes one test task, reads each field back, and reports any that did not save.
- Standard tables need no AI governance add-on. The department still confirms that its agreement covers integration use and any custom fields.

### Failure handling

This is the specified behaviour. Only the read-back rule and duplicate control are recorded as built; the rest has not been compared with the code.

| Failure | Expected behaviour |
|---|---|
| ServiceNow is down | The run is marked failed. A rerun creates only what is missing |
| Sign-in is refused | Stop and alert the administrator. Do not retry in a loop |
| A field is dropped | Fail the run and name the field (GOV-RULE-12) |
| Someone closes the task in ServiceNow | The finding stays open until a reviewer decides (GOV-RULE-01) |

## GOV-INT-03: MLflow

| Data | Used for |
|---|---|
| Model name and version | Links a result to the exact model assessed |
| Performance metrics | Compared with thresholds the team sets |
| Fairness metrics | Compared with thresholds the team sets |
| Output samples | Quality, consistency and safety checks |

- A model with no matching AI-system record is reported, not dropped.
- A missing metric gives "unable to determine", never "met".
- Output samples may contain personal information. The department approves what is sent, and removes personal details first.

## GOV-INT-04 and 05: open API and webhooks

- The OpenAPI document is the contract. Any system can send a record or receive an alert without custom code.
- OSCAL files are checked against the 1.1.3 schema on import. An invalid file is refused with the reason.
- A webhook says that something changed and gives an ID. It carries no evidence. The receiver fetches details through the API, where access rules apply.

## GOV-INT-06: sign-in and tokens

Users sign in through the department's OIDC provider, such as Microsoft Entra ID. API tokens are JWTs signed with **ES256**, so services verify them with a public key and never hold the signing key.

These are the specified checks. They have not been compared with the code.

| Check on every request | If it fails |
|---|---|
| Algorithm is ES256; `none` and others are refused | 401 |
| Signature matches a trusted key | 401 |
| Issuer and audience are the expected ones | 401 |
| Token has not expired | 401 |
| Role allows the action | 403 |
| Department matches the record | No data returned, enforced again by the database (GOV-NFR-03) |

## Acceptance criteria

**Repeat sync (GOV-FR-11, GOV-UAT-03)**
- Given a confirmed plan for 5 systems, when tasks are synced twice, then ServiceNow holds 5 tasks, not 10.

**Dropped field (GOV-RULE-12)**
- Given the service account cannot write the due date, when a task is created, then the run fails and names the due date.

**Missing impact level (GOV-FR-10, GOV-UAT-02)**
- Given a system with no impact level, when the impact report opens, then that system is first.

**Wrong algorithm (GOV-FR-22)**
- Given a token signed with anything but ES256, when the API is called, then the answer is 401 and nothing is returned.

## To confirm

| Question | Who |
|---|---|
| How long are tokens valid, and how are signing keys rotated? | Technical lead |
| How does a webhook receiver confirm that a message came from the hub? | Technical lead |
| How often does the inventory sync, and who is told when it fails? | Governance lead |
| Is `correlation_id` free, or already used by another integration? | ServiceNow administrator |
