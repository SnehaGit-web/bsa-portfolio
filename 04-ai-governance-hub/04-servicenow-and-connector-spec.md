# ServiceNow and connector specification

**Verified:** task creation was run on a live ServiceNow developer instance. In December 2026 I also read the code on `main` against this page; the [evidence](#code-check) names each test. No department's production instance has been connected.

## Integrations

| ID | Integration | Direction | Carries | Function |
|---|---|---|---|---|
| GOV-INT-01 | ServiceNow CMDB | In | AI-system inventory | GOV-FR-10 |
| GOV-INT-02 | ServiceNow `u_govhub_task` | Out, then read back | Reassessment and remediation tasks | GOV-FR-11 |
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

Tasks are written to the hub's own table, `u_govhub_task`.

| Hub data | Task field | Rule |
|---|---|---|
| Impact task key: `IMP-<first 8 characters of report ID>-<system ID>` | `correlation_id` | Checked before a task is created |
| Data-gap task key: `GAP-<system ID>` | `correlation_id` | Checked before a task is created |
| Source name: `GovHub` | `correlation_display` | Shows which system made the task |
| Title in English and French | `short_description` | Both languages |
| Evidence needed, clause, link to the finding | `description` | Both languages; no evidence content |
| Owning group | `assignment_group` | From the inventory; a gap creates a data-gap task |
| Priority | `priority` | From the impact level |
| Due date | `due_date` | From the confirmed plan |
| Decision-log checkpoint | `work_notes` | Lets an auditor check the log from outside the hub |

**Why a task and not an incident:** a fix is planned work, not an outage. Incidents would distort service-desk reporting and response targets.

**Why read back:** ServiceNow can accept a request but ignore a field that the account cannot write or that does not exist. A success code alone does not prove the data was saved.

### Setup on the instance

- The task table, its fields and access rules ship as an **update set** (XML). The department previews it in a non-production instance before committing it.
- The hub uses its own service account with only the access it needs: read on the inventory tables, and create, read and update on tasks.
- A setup check writes one test task, reads each field back, and reports any that did not save.
- No AI governance add-on is needed. The department still confirms that its ServiceNow agreement covers integration use and one custom table.

### Failure handling

| Failure | Behaviour |
|---|---|
| ServiceNow is down or times out | Each call waits up to 30 seconds. After 3 retries with growing waits, the connector fails loudly with `502` or `503`. It is safe to rerun, because `correlation_id` prevents duplicates |
| Sign-in or access is refused (`401` or `403`) | The connector stops at once without retrying. It returns `502` with a plain-English hint on how to fix it |
| A field is dropped | Fail the run and name the field (GOV-RULE-12) |
| Someone closes the task in ServiceNow | The finding stays open (GOV-RULE-01). For later changes made in ServiceNow, the hub reads only the work notes, never the task state. **No automated test covers this yet** |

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

| Check on every request | If it fails |
|---|---|
| Algorithm is ES256, checked before and during decoding. Others, such as HS256, are refused | 401 |
| Signature matches a key in the local trust file, and the key ID belongs to that issuer | 401 |
| Issuer is trusted and the audience is this service | 401 |
| `exp`, `iat` and `nbf` are present and valid, with 30 seconds allowed for clock differences | 401 |
| Token life is 5 minutes at most | 401 |
| Role allows the action | 403 |
| Department matches the record | 404, so the caller cannot tell that the record exists. The database enforces it too (GOV-NFR-03) |

A refusal returns a short code, such as `algorithm`, and never repeats the token. **A token with no `exp` is refused by design, but no automated test covers that case yet.**

## Code check

I compared this page with the code on `main` in December 2026. The repository is private, so the test names are given for reference.

| Behaviour | Result | Test evidence |
|---|---|---|
| ES256 only; known roles only | Matches | `shared/tests/test_auth_tokens.py`: `test_only_es256_and_known_roles` |
| Audience, issuer and key ID | Matches | Same file: `test_wrong_audience_is_refused`, `test_issuer_kinds`, `test_a_key_id_cannot_be_borrowed_by_another_issuer` |
| Expiry and clock difference | Matches | Same file: `test_expiry_with_clock_skew` |
| 401 and 403 answers | Matches | Same file: `test_request_check` |
| Department isolation | Matches | `services/review-desk/tests/test_tenant_isolation.py`; `test_tenant_data.py` in the rulebook, assessment engine and control centre |
| Repeat sync creates no duplicate | Matches | `test_task_sync.py::test_sync_creates_then_is_idempotent` |
| Outage: retry, then fail | Page corrected | `test_servicenow.py::test_retries_then_succeeds_and_gives_up`, `::test_unknown_table_and_hibernation` |
| Sign-in refused: stop at once | Page corrected | `test_servicenow.py::test_authentication_and_acls`, `test_servicenow_check.py` |
| Token with no `exp` | In the code | **No dedicated test yet** |
| Task closed in ServiceNow | In the code notes | **No dedicated test yet** |

**Not part of this check:** updating a changed task, the write read-back, the MLflow connector and webhooks. Those sections come from the project documents.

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
| How are signing keys rotated? | Technical lead |
| Do remediation tasks have their own key, like impact and data-gap tasks? | Technical lead |
| How does a webhook receiver confirm that a message came from the hub? | Technical lead |
| How often does the inventory sync, and who is told when it fails? | Governance lead |
| Is `correlation_id` free, or already used by another integration? | ServiceNow administrator |
