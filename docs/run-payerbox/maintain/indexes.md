---
description: The PostgreSQL indexes and the one Aidbox setting a Payerbox deployment needs once it holds production volumes, per API and app, with the SQL to create and check them.
---
# Database Indexes

Payerbox keeps every FHIR resource in Aidbox's PostgreSQL database, one table per resource type, with the resource in a `jsonb` column named `resource`. Aidbox creates a primary key and a `txid` index on each table and nothing else. Every search index is created by the operator.

A table without a matching index is read from start to end on every search. With a few thousand rows nobody notices. With production volumes it decides whether an API works at all. On one deployment with 96 million Procedures, 30 million Conditions and 14 million DiagnosticReports, every Patient Access search by patient ran past Aidbox's 60-second search timeout and was answered `500`. The member's app got an error instead of data. The indexes and the setting on this page fixed that.

This page lists what each part of Payerbox searches and the index that serves it. Section titles name the API or app, so you can skip what you do not run.

In short, for a deployment with large tables:

1. Set `BOX_FHIR_SEARCH_TOKEN_OPERATOR=#>>` ([the token operator setting](#before-the-indexes-the-token-operator-setting)).
2. Create the patient indexes of [Patient Access and Provider Access](#patient-access-and-provider-access) for every large table.
3. If the audit log is on, add the AuditEvent `Search` override and its index ([AuditEvent read by a member](#auditevent-read-by-a-member)).
4. Create the export indexes for the large tables ([Bulk export](#bulk-export)).
5. Index every compartment parameter, `_history` tables included, for the types whose history members read ([Type history read by a member](#type-history-read-by-a-member)).
6. Add the indexes of the other sections for the apps you run.
7. Run `ANALYZE` on each table, then check the plans with `_explain=plan,no-analyze` ([Creating the indexes](#creating-the-indexes)).

On the deployment above, these steps took a full run of the Payerbox conformance tests (333 requests, member exports included) from 2.5 hours with timeouts to 7 minutes with none.

## Before the indexes: the token operator setting

Set this on every Aidbox that serves the Payerbox APIs:

```yaml
BOX_FHIR_SEARCH_TOKEN_OPERATOR: "#>>"
```

Aidbox can compile a search on a reference or a token in two ways:

| Setting | Generated SQL for `Condition?patient=123` | Index that serves it |
|---|---|---|
| `@>` (Aidbox default) | `resource @> '{"subject":{"resourceType":"Patient","id":"123"}}'` | a GIN on the whole resource |
| `#>>` | `resource #>> '{subject,id}' = '123'` | a btree on `(resource #>> '{subject,id}')` |

Payerbox uses `#>>` for two reasons:

- **The planner can see a btree's numbers.** PostgreSQL keeps statistics for an expression index and estimates the rows for one patient correctly. It keeps no statistics for `@>`. For a one-key containment such as `{"patient":{"id":…}}` it guesses 1 % of the table. Aidbox always adds `LIMIT` to a search, so the planner concludes that a sequential scan will find enough rows early and skips the GIN. This was seen on a 29-million-row `explanationofbenefit` table that had two whole-resource GINs: the plan was a sequential scan.
- **The indexes are small.** A patient btree takes about 10 bytes per row (285 MB for 30 million Conditions). A whole-resource GIN takes 8–10 % of the table (6–7 GB for a 76 GB table).

`#>>` applies only to paths without arrays. A search on an array path keeps using `@>`, and Aidbox makes that choice by itself. The array paths are codes and categories (`CodeableConcept`), `identifier`, and lists of references such as `PractitionerRole.location`. Those searches need the whole-resource GIN, and that is why it appears for a few tables below.

The setting is read when Aidbox starts, so changing it restarts Aidbox. Check it on a running box:

```bash
curl -s -H "Authorization: Bearer $TOKEN" \
  "<base>/fhir/Condition?patient=123&_explain=plan,no-analyze"
```

`_explain=plan,no-analyze` returns the SQL and the plan without running the query. Expect `#>>` in `query` and `Index Scan using condition_pt_idx` in `plan`.

{% hint style="danger" %}
Do not use `_explain=analyze` on a large database. It runs the query, and a query without an index reads the whole table.
{% endhint %}

## When a table needs an index

Measured on production-scale data, without an index, by table size:

| Rows | Search by patient without an index |
|---|---|
| 190,000 (Immunization) | 3 s |
| 520,000 (MedicationRequest) | 5–7 s |
| 2.4 million (Goal, CarePlan) | 34–38 s |
| 14 million and more | over 60 s: the search is answered `500` |

Create the indexes of this page for every table that holds more than about 100,000 rows or will soon. Under that, an index costs writes and saves little.

## Patient Access and Provider Access

[Patient Access](../../interop-apis/patient-access.md) reads a member's records by patient. Every search carries `patient`, often with `category`, `code`, `status` or a date. One btree per resource type serves them all. It narrows the table to one member's rows, and Aidbox filters the rest of the conditions on those rows.

| Resource | Search parameter | Path | Index |
|---|---|---|---|
| AllergyIntolerance | `patient` | `patient` | `allergyintolerance_pt_idx` |
| CarePlan | `patient` | `subject` | `careplan_pt_idx` |
| CareTeam | `patient` | `subject` | `careteam_pt_idx` |
| Claim | `patient` | `patient` | `claim_pt_idx` |
| ClaimResponse | `patient` | `patient` | `claimresponse_pt_idx` |
| Condition | `patient` | `subject` | `condition_pt_idx` |
| Consent | `patient` | `patient` | `consent_pt_idx` |
| Coverage | `patient`, `beneficiary` | `beneficiary` | `coverage_pt_idx` |
| Device | `patient` | `patient` | `device_pt_idx` |
| DiagnosticReport | `patient` | `subject` | `diagnosticreport_pt_idx` |
| DocumentReference | `patient`, `subject` | `subject` | `documentreference_pt_idx` |
| Encounter | `patient` | `subject` | `encounter_pt_idx` |
| ExplanationOfBenefit | `patient` | `patient` | `explanationofbenefit_pt_idx` |
| Goal | `patient` | `subject` | `goal_pt_idx` |
| Immunization | `patient` | `patient` | `immunization_pt_idx` |
| MedicationDispense | `patient` | `subject` | `medicationdispense_pt_idx` |
| MedicationRequest | `patient` | `subject` | `medicationrequest_pt_idx` |
| Observation | `patient` | `subject` | `observation_pt_idx` |
| Procedure | `patient` | `subject` | `procedure_pt_idx` |
| QuestionnaireResponse | `subject` | `subject` | `questionnaireresponse_pt_idx` |
| RelatedPerson | `patient` | `patient` | `relatedperson_pt_idx` |
| ServiceRequest | `patient` | `subject` | `servicerequest_pt_idx` |
| Specimen | `patient` | `subject` | `specimen_pt_idx` |

```sql
CREATE INDEX CONCURRENTLY IF NOT EXISTS allergyintolerance_pt_idx    ON allergyintolerance    ((resource #>> '{patient,id}'));
CREATE INDEX CONCURRENTLY IF NOT EXISTS careplan_pt_idx              ON careplan              ((resource #>> '{subject,id}'));
CREATE INDEX CONCURRENTLY IF NOT EXISTS careteam_pt_idx              ON careteam              ((resource #>> '{subject,id}'));
CREATE INDEX CONCURRENTLY IF NOT EXISTS claim_pt_idx                 ON claim                 ((resource #>> '{patient,id}'));
CREATE INDEX CONCURRENTLY IF NOT EXISTS claimresponse_pt_idx         ON claimresponse         ((resource #>> '{patient,id}'));
CREATE INDEX CONCURRENTLY IF NOT EXISTS condition_pt_idx             ON condition             ((resource #>> '{subject,id}'));
CREATE INDEX CONCURRENTLY IF NOT EXISTS consent_pt_idx               ON consent               ((resource #>> '{patient,id}'));
CREATE INDEX CONCURRENTLY IF NOT EXISTS coverage_pt_idx              ON coverage              ((resource #>> '{beneficiary,id}'));
CREATE INDEX CONCURRENTLY IF NOT EXISTS device_pt_idx                ON device                ((resource #>> '{patient,id}'));
CREATE INDEX CONCURRENTLY IF NOT EXISTS diagnosticreport_pt_idx      ON diagnosticreport      ((resource #>> '{subject,id}'));
CREATE INDEX CONCURRENTLY IF NOT EXISTS documentreference_pt_idx     ON documentreference     ((resource #>> '{subject,id}'));
CREATE INDEX CONCURRENTLY IF NOT EXISTS encounter_pt_idx             ON encounter             ((resource #>> '{subject,id}'));
CREATE INDEX CONCURRENTLY IF NOT EXISTS explanationofbenefit_pt_idx  ON explanationofbenefit  ((resource #>> '{patient,id}'));
CREATE INDEX CONCURRENTLY IF NOT EXISTS goal_pt_idx                  ON goal                  ((resource #>> '{subject,id}'));
CREATE INDEX CONCURRENTLY IF NOT EXISTS immunization_pt_idx          ON immunization          ((resource #>> '{patient,id}'));
CREATE INDEX CONCURRENTLY IF NOT EXISTS medicationdispense_pt_idx    ON medicationdispense    ((resource #>> '{subject,id}'));
CREATE INDEX CONCURRENTLY IF NOT EXISTS medicationrequest_pt_idx     ON medicationrequest     ((resource #>> '{subject,id}'));
CREATE INDEX CONCURRENTLY IF NOT EXISTS observation_pt_idx           ON observation           ((resource #>> '{subject,id}'));
CREATE INDEX CONCURRENTLY IF NOT EXISTS procedure_pt_idx             ON procedure             ((resource #>> '{subject,id}'));
CREATE INDEX CONCURRENTLY IF NOT EXISTS questionnaireresponse_pt_idx ON questionnaireresponse ((resource #>> '{subject,id}'));
CREATE INDEX CONCURRENTLY IF NOT EXISTS relatedperson_pt_idx         ON relatedperson         ((resource #>> '{patient,id}'));
CREATE INDEX CONCURRENTLY IF NOT EXISTS servicerequest_pt_idx        ON servicerequest        ((resource #>> '{subject,id}'));
CREATE INDEX CONCURRENTLY IF NOT EXISTS specimen_pt_idx              ON specimen              ((resource #>> '{subject,id}'));
```

Searches that filter by date, code, category or status on top of `patient` need nothing more. The member's rows are few once the patient index has found them.

[Provider Access](../../interop-apis/provider-access.md) and [Payer-to-Payer](../../interop-apis/payer-to-payer.md) read the same records through bulk export, which needs indexes of its own: see [Bulk export](#bulk-export).

## Member match

`$member-match`, `$bulk-member-match` and `$provider-member-match` look for a Patient by family name, given name and birth date, with a `_has` condition on the member's Coverage. The Admin Portal's member enrollment does the same lookup in SQL. On a box with 108,000 Patients and 1.1 million Coverages, one match took about 3 seconds without indexes. A bulk match of many members multiplies that.

| Resource | Search parameter | Index |
|---|---|---|
| Patient | `birthdate` | `patient_birthdate_param_knife_date_min_low_tstz`, `patient_birthdate_param_knife_date_max_high_tstz` |
| Patient | `family:eq`, `given:eq` | `patient_family_param_knife_string_exact`, `patient_given_param_knife_string_exact` |
| Coverage | `_has:Coverage:beneficiary` | `coverage_pt_idx` (above) |
| Coverage | `subscriber-id` | `coverage_subscriber_id_idx` |
| Coverage | `identifier:of-type` | `coverage_resource_jsonb` |

```sql
CREATE INDEX CONCURRENTLY IF NOT EXISTS patient_birthdate_param_knife_date_min_low_tstz  ON patient  USING btree ((knife_extract_min_timestamptz(resource, '[["birthDate"]]')));
CREATE INDEX CONCURRENTLY IF NOT EXISTS patient_birthdate_param_knife_date_max_high_tstz ON patient  USING btree ((knife_extract_max_timestamptz(resource, '[["birthDate"]]')));
CREATE INDEX CONCURRENTLY IF NOT EXISTS patient_family_param_knife_string_exact          ON patient  USING gin ((knife_extract_text(resource, '[["name","family"]]')));
CREATE INDEX CONCURRENTLY IF NOT EXISTS patient_given_param_knife_string_exact           ON patient  USING gin ((knife_extract_text(resource, '[["name","given"]]')));
CREATE INDEX CONCURRENTLY IF NOT EXISTS coverage_subscriber_id_idx                       ON coverage ((resource #>> '{subscriberId}'));
CREATE INDEX CONCURRENTLY IF NOT EXISTS coverage_resource_jsonb                          ON coverage USING gin (resource);
```

The birth-date pair narrows a Patient table the most: a few Patients share one date of birth. Check the name indexes with `_explain=plan,no-analyze` on your box. Aidbox compares names with a case-insensitive collation, and whether the planner uses these GINs under it has not been verified.

## Provider Directory and MPF publishing

[Provider Directory](../../interop-apis/provider-directory.md) is public and is searched by name, specialty, location, network and organization. The [MPF pipeline](../provider-directory-pipeline.md) and the directory feed read the same tables by `active` and `_profile`. `active` needs no index: almost every row is active, so an index would not narrow the table.

| Resource | Search parameters | Index |
|---|---|---|
| PractitionerRole | `practitioner` | `prrpr_idx` (btree on `{practitioner,id}`) |
| PractitionerRole | `organization` | `prro_idx` (btree on `{organization,id}`) |
| PractitionerRole | `specialty`, `location`, `network`, `identifier` | `practitionerrole_resource_jsonb` |
| Practitioner | `name` | `practitioner_name_param_knife_string` |
| Practitioner | `identifier` (NPI) | `practitioner_resource_jsonb` |
| Organization | `name` | `organization_name_param_knife_string` |
| Organization | `address`, `address-city` | `organization_address_param_knife_string` |
| Organization | `identifier`, `type` | `organization_resource_jsonb` |
| OrganizationAffiliation | `participating-organization` | `organizationaffiliation_participating_idx` |
| OrganizationAffiliation | `network`, `location`, `specialty` | `organizationaffiliation_resource_jsonb` |
| Location | `address-city` | `location_address_city_param_knife_string` |
| Location | `organization` | `location_organization_idx` |
| Location | `type` | `location_resource_jsonb` |
| HealthcareService | `organization` | `healthcareservice_organization_idx` |
| HealthcareService | `specialty`, `location` | `healthcareservice_resource_jsonb` |
| Endpoint | `organization` | `endpoint_organization_idx` |
| any of these | `_profile` | `<table>_resource_profile` |

```sql
CREATE INDEX CONCURRENTLY IF NOT EXISTS prrpr_idx                                 ON practitionerrole        ((resource #>> '{practitioner,id}'));
CREATE INDEX CONCURRENTLY IF NOT EXISTS prro_idx                                  ON practitionerrole        ((resource #>> '{organization,id}'));
CREATE INDEX CONCURRENTLY IF NOT EXISTS organizationaffiliation_participating_idx ON organizationaffiliation ((resource #>> '{participatingOrganization,id}'));
CREATE INDEX CONCURRENTLY IF NOT EXISTS location_organization_idx                 ON location                ((resource #>> '{managingOrganization,id}'));
CREATE INDEX CONCURRENTLY IF NOT EXISTS healthcareservice_organization_idx        ON healthcareservice       ((resource #>> '{providedBy,id}'));
CREATE INDEX CONCURRENTLY IF NOT EXISTS endpoint_organization_idx                 ON endpoint                ((resource #>> '{managingOrganization,id}'));
CREATE INDEX CONCURRENTLY IF NOT EXISTS practitionerrole_resource_jsonb           ON practitionerrole        USING gin (resource);
CREATE INDEX CONCURRENTLY IF NOT EXISTS practitioner_resource_jsonb               ON practitioner            USING gin (resource);
CREATE INDEX CONCURRENTLY IF NOT EXISTS organization_resource_jsonb               ON organization            USING gin (resource);
CREATE INDEX CONCURRENTLY IF NOT EXISTS organizationaffiliation_resource_jsonb    ON organizationaffiliation USING gin (resource);
CREATE INDEX CONCURRENTLY IF NOT EXISTS location_resource_jsonb                   ON location                USING gin (resource);
CREATE INDEX CONCURRENTLY IF NOT EXISTS healthcareservice_resource_jsonb          ON healthcareservice       USING gin (resource);
CREATE INDEX CONCURRENTLY IF NOT EXISTS practitioner_name_param_knife_string      ON practitioner            USING gin ((aidbox_text_search(knife_extract_text(resource, '[["name","family"],["name","given"],["name","middle"],["name","text"],["name","prefix"],["name","suffix"]]'))) gin_trgm_ops);
CREATE INDEX CONCURRENTLY IF NOT EXISTS organization_name_param_knife_string      ON organization            USING gin ((aidbox_text_search(knife_extract_text(resource, '[["name"],["alias"]]'))) gin_trgm_ops);
CREATE INDEX CONCURRENTLY IF NOT EXISTS organization_address_param_knife_string   ON organization            USING gin ((aidbox_text_search(knife_extract_text(resource, '[["address","text"],["address","district"],["address","country"],["address","city"],["address","line"],["address","state"],["address","postalCode"]]'))) gin_trgm_ops);
CREATE INDEX CONCURRENTLY IF NOT EXISTS location_address_city_param_knife_string  ON location                USING gin ((aidbox_text_search(knife_extract_text(resource, '[["address","city"]]'))) gin_trgm_ops);
CREATE INDEX CONCURRENTLY IF NOT EXISTS practitionerrole_resource_profile         ON practitionerrole        USING gin ((resource #> '{meta,profile}'));
```

Create `<table>_resource_profile` the same way for the other directory tables that hold many rows.

The trigram indexes (`gin_trgm_ops`) need the `pg_trgm` extension: `CREATE EXTENSION IF NOT EXISTS pg_trgm;`.

Measured on a directory of 650,000 PractitionerRoles: the `practitioner`, `organization` and `specialty` searches use these indexes. The others follow from the searches the directory serves and Aidbox's index candidates.

## Prior authorization

[PAS](../../prior-auth/pas.md) looks up an earlier Claim by its identifier on `$submit`, `$inquire` and `$submit-attachment`, and the ClaimResponse by the Claim it answers. The UM worker polls its Tasks every minute.

| Resource | Search parameters | Index |
|---|---|---|
| Claim | `identifier`, `related` | `claim_resource_jsonb` |
| ClaimResponse | `request` | `claimresponse_request_idx` |
| Task | `code`, `status` | `task_resource_jsonb` |

```sql
CREATE INDEX CONCURRENTLY IF NOT EXISTS claim_resource_jsonb      ON claim         USING gin (resource);
CREATE INDEX CONCURRENTLY IF NOT EXISTS claimresponse_request_idx ON claimresponse ((resource #>> '{request,id}'));
CREATE INDEX CONCURRENTLY IF NOT EXISTS task_resource_jsonb       ON task          USING gin (resource);
```

These tables grow with prior-authorization traffic. Create the indexes once a table passes the size in [When a table needs an index](#when-a-table-needs-an-index). These indexes follow from the searches the prior-authorization service sends; they have not been measured on a large table yet.

## Interop housekeeping and data loads

- **Interop** runs an hourly cleanup of expired member-match Groups (`_profile`, `active`, `period-end`) and checks Consents by `patient` on every match and export. `consent_pt_idx` above covers Consent. The Group table stays small, because the cleanup clears expired Groups out every hour.
- **Data loads through Interbox** write by id and search before writing only where a feed has to find an existing record: Patient by `identifier` (member numbers), Organization by `identifier`, Claim by `identifier`. Patient and Organization are served by their whole-resource GINs:

```sql
CREATE INDEX CONCURRENTLY IF NOT EXISTS patient_resource_jsonb ON patient USING gin (resource);
```

## FHIR App Portal

The Admin Portal's audit log, member list and member details read AuditEvent and Patient with SQL of their own. The audit log reads AuditEvent through SQL that these indexes serve:

```sql
CREATE INDEX CONCURRENTLY IF NOT EXISTS auditevent_resource_agent_gin   ON auditevent USING gin ((resource -> 'agent') jsonb_path_ops);
CREATE INDEX CONCURRENTLY IF NOT EXISTS auditevent_resource_entity_gin  ON auditevent USING gin ((resource -> 'entity') jsonb_path_ops);
CREATE INDEX CONCURRENTLY IF NOT EXISTS auditevent_resource_subtype_gin ON auditevent USING gin ((resource -> 'subtype') jsonb_path_ops);
CREATE INDEX CONCURRENTLY IF NOT EXISTS auditevent_resource_recorded ON auditevent ((resource ->> 'recorded') DESC NULLS LAST, id DESC);
CREATE INDEX CONCURRENTLY IF NOT EXISTS auditevent_nonrest_recorded  ON auditevent ((resource ->> 'recorded') DESC NULLS LAST, id DESC)
  WHERE (resource -> 'type' ->> 'code') <> 'rest';
```

Create `auditevent_resource_recorded` on the Developer Portal's Aidbox too: the audit log reads both. Session, Grant, Client and User are Aidbox's own tables and stay small.

## AuditEvent read by a member

A member's SMART token reads AuditEvent through the patient compartment: `agent.who` or `entity.what` names the member. Both elements are arrays. So the search stays on `@>` under either token-operator setting, and no index on the table matches it. On a box with 20 million AuditEvents a member's `GET /fhir/AuditEvent` ran past the 60-second timeout.

The fix is an Aidbox `Search` resource that overrides `AuditEvent.patient` with an expression an index can serve. `Search` resources take precedence over SearchParameters, and the patient compartment filter of a SMART token goes through the override too.

```sql
CREATE INDEX CONCURRENTLY IF NOT EXISTS auditevent_patient_ids_gin ON auditevent USING gin
  ((knife_extract_text(resource, '[["agent","who",{"resourceType":"Patient"},"id"],["entity","what",{"resourceType":"Patient"},"id"]]')));
ANALYZE auditevent;
```

```json
{
  "resourceType": "Search",
  "id": "AuditEvent.patient",
  "name": "patient",
  "resource": {"resourceType": "Entity", "id": "AuditEvent"},
  "param-parser": "reference",
  "where": "knife_extract_text({{table}}.resource, '[[\"agent\",\"who\",{\"resourceType\":\"Patient\"},\"id\"],[\"entity\",\"what\",{\"resourceType\":\"Patient\"},\"id\"]]') && ARRAY[{{param.id}}::text]"
}
```

Put the `Search` resource into the Aidbox init bundle (`PUT Search/AuditEvent.patient`), so it survives a rebuild of the box. An init bundle is read when Aidbox starts.

Measured on Aidbox 2610.6, on 20.4 million AuditEvents (35 GB): the index is 63 MB, and a member's `GET /fhir/AuditEvent?_count=50` takes 149 ms instead of a 500 after 60 seconds. The override covers `patient` only; `agent=` and `entity=` keep the old SQL.

## Type history read by a member

A member's `GET /fhir/<Type>/_history` is filtered by the patient compartment, and the filter is an `OR` over every compartment parameter of the type: for Condition `subject` or `asserter`, for ExplanationOfBenefit `patient` or `payee`. It runs over the table **and** over `<type>_history`. Postgres uses indexes for an `OR` only when every branch has one, and the `_history` tables have none besides their primary key. Aidbox also counts the whole result before it returns a page, whatever `_total` says.

So, for each type whose history members read and whose tables are large, index every compartment parameter on both tables. The same filter, without the history table, applies when a member's token searches a type without a `patient` parameter (`GET /fhir/Condition?_count=50`). The two types below are the ones measured:

```sql
CREATE INDEX CONCURRENTLY IF NOT EXISTS condition_asserter_idx ON condition ((resource #>> '{asserter,id}'));
CREATE INDEX CONCURRENTLY IF NOT EXISTS condition_history_pt_idx ON condition_history ((resource #>> '{subject,id}'));
CREATE INDEX CONCURRENTLY IF NOT EXISTS condition_history_asserter_idx ON condition_history ((resource #>> '{asserter,id}'));
CREATE INDEX CONCURRENTLY IF NOT EXISTS explanationofbenefit_payee_idx ON explanationofbenefit ((resource #>> '{payee,party,id}'));
CREATE INDEX CONCURRENTLY IF NOT EXISTS explanationofbenefit_history_pt_idx ON explanationofbenefit_history ((resource #>> '{patient,id}'));
CREATE INDEX CONCURRENTLY IF NOT EXISTS explanationofbenefit_history_payee_idx ON explanationofbenefit_history ((resource #>> '{payee,party,id}'));
```

These are btrees for `BOX_FHIR_SEARCH_TOKEN_OPERATOR=#>>`; with `@>` the same filter needs a whole-resource GIN on both tables. A `_history` table that stays small (no updates of that type) needs nothing.

For another type whose members read its history and whose tables are large, index its other compartment parameters the same way, on both tables. The parameters of each type are the paths in the export indexes of [Bulk export](#bulk-export). A path that goes through an array (`Observation.performer`, `Procedure.performer.actor`, `CareTeam.participant.member`, `Coverage.payor`) stays on `@>` under either setting and would need a whole-resource GIN, which has not been measured.

Measured on Aidbox 2610.6, on 30 million Conditions and on 29 million ExplanationOfBenefits with 20 million history versions: a member's `GET /fhir/Condition/_history?_count=200` takes 257 ms with these indexes, instead of a 500 after 60 seconds. On the history table the filter becomes a BitmapOr over the two indexes.

## Bulk export

Provider Access and Payer-to-Payer export through Aidbox's `$export`. It selects a member's records with one condition per compartment path of the type:

```sql
jsonb_path_query_array(resource, '<path to the reference>?(@."resourceType" == "Patient")."id"') ?| ARRAY[<patient ids>]
```

None of the indexes above serve that expression. Without an index of its own, an export of a single member reads every table of its `_type` list from start to end: about 33 minutes on a box with 96 million Procedures, whether it exports one member or all of them.

The Aidbox team's recommendation is a GIN index on each such expression, one per table and compartment path. These are the expressions for the types a Payerbox deployment exports: the types of [Patient Access and Provider Access](#patient-access-and-provider-access), and AuditEvent, which an export without `_type` carries and which is often the largest table. Create them for the tables that are large on your deployment:

```sql
-- Tables of millions of rows on the deployment measured above
CREATE INDEX CONCURRENTLY IF NOT EXISTS procedure_export_subject ON "procedure" USING gin (jsonb_path_query_array(resource, '$."subject"?(@."resourceType" == "Patient")?(@."resourceType" == "Patient")."id"'::jsonpath));
CREATE INDEX CONCURRENTLY IF NOT EXISTS procedure_export_performer_actor ON "procedure" USING gin (jsonb_path_query_array(resource, '$."performer"."actor"?(@."resourceType" == "Patient")."id"'::jsonpath));
CREATE INDEX CONCURRENTLY IF NOT EXISTS explanationofbenefit_export_patient ON "explanationofbenefit" USING gin (jsonb_path_query_array(resource, '$."patient"?(@."resourceType" == "Patient")."id"'::jsonpath));
CREATE INDEX CONCURRENTLY IF NOT EXISTS explanationofbenefit_export_payee_party ON "explanationofbenefit" USING gin (jsonb_path_query_array(resource, '$."payee"."party"?(@."resourceType" == "Patient")."id"'::jsonpath));
CREATE INDEX CONCURRENTLY IF NOT EXISTS auditevent_export_agent_who ON "auditevent" USING gin (jsonb_path_query_array(resource, '$."agent"."who"?(@."resourceType" == "Patient")?(@."resourceType" == "Patient")."id"'::jsonpath));
CREATE INDEX CONCURRENTLY IF NOT EXISTS auditevent_export_entity_what ON "auditevent" USING gin (jsonb_path_query_array(resource, '$."entity"."what"?(@."resourceType" == "Patient")?(@."resourceType" == "Patient")."id"'::jsonpath));
CREATE INDEX CONCURRENTLY IF NOT EXISTS condition_export_asserter ON "condition" USING gin (jsonb_path_query_array(resource, '$."asserter"?(@."resourceType" == "Patient")."id"'::jsonpath));
CREATE INDEX CONCURRENTLY IF NOT EXISTS condition_export_subject ON "condition" USING gin (jsonb_path_query_array(resource, '$."subject"?(@."resourceType" == "Patient")?(@."resourceType" == "Patient")."id"'::jsonpath));
CREATE INDEX CONCURRENTLY IF NOT EXISTS diagnosticreport_export_subject ON "diagnosticreport" USING gin (jsonb_path_query_array(resource, '$."subject"?(@."resourceType" == "Patient")."id"'::jsonpath));
CREATE INDEX CONCURRENTLY IF NOT EXISTS encounter_export_subject ON "encounter" USING gin (jsonb_path_query_array(resource, '$."subject"?(@."resourceType" == "Patient")?(@."resourceType" == "Patient")."id"'::jsonpath));
CREATE INDEX CONCURRENTLY IF NOT EXISTS careplan_export_subject ON "careplan" USING gin (jsonb_path_query_array(resource, '$."subject"?(@."resourceType" == "Patient")?(@."resourceType" == "Patient")."id"'::jsonpath));
CREATE INDEX CONCURRENTLY IF NOT EXISTS careplan_export_activity_detail_performer ON "careplan" USING gin (jsonb_path_query_array(resource, '$."activity"."detail"."performer"?(@."resourceType" == "Patient")."id"'::jsonpath));
CREATE INDEX CONCURRENTLY IF NOT EXISTS goal_export_subject ON "goal" USING gin (jsonb_path_query_array(resource, '$."subject"?(@."resourceType" == "Patient")?(@."resourceType" == "Patient")."id"'::jsonpath));
CREATE INDEX CONCURRENTLY IF NOT EXISTS coverage_export_beneficiary ON "coverage" USING gin (jsonb_path_query_array(resource, '$."beneficiary"?(@."resourceType" == "Patient")."id"'::jsonpath));
CREATE INDEX CONCURRENTLY IF NOT EXISTS coverage_export_policyholder ON "coverage" USING gin (jsonb_path_query_array(resource, '$."policyHolder"?(@."resourceType" == "Patient")."id"'::jsonpath));
CREATE INDEX CONCURRENTLY IF NOT EXISTS coverage_export_subscriber ON "coverage" USING gin (jsonb_path_query_array(resource, '$."subscriber"?(@."resourceType" == "Patient")."id"'::jsonpath));
CREATE INDEX CONCURRENTLY IF NOT EXISTS coverage_export_payor ON "coverage" USING gin (jsonb_path_query_array(resource, '$."payor"?(@."resourceType" == "Patient")."id"'::jsonpath));
CREATE INDEX CONCURRENTLY IF NOT EXISTS observation_export_subject ON "observation" USING gin (jsonb_path_query_array(resource, '$."subject"?(@."resourceType" == "Patient")."id"'::jsonpath));
CREATE INDEX CONCURRENTLY IF NOT EXISTS observation_export_performer ON "observation" USING gin (jsonb_path_query_array(resource, '$."performer"?(@."resourceType" == "Patient")."id"'::jsonpath));
CREATE INDEX CONCURRENTLY IF NOT EXISTS medicationrequest_export_subject ON "medicationrequest" USING gin (jsonb_path_query_array(resource, '$."subject"?(@."resourceType" == "Patient")."id"'::jsonpath));
CREATE INDEX CONCURRENTLY IF NOT EXISTS careteam_export_subject ON "careteam" USING gin (jsonb_path_query_array(resource, '$."subject"?(@."resourceType" == "Patient")?(@."resourceType" == "Patient")."id"'::jsonpath));
CREATE INDEX CONCURRENTLY IF NOT EXISTS careteam_export_participant_member ON "careteam" USING gin (jsonb_path_query_array(resource, '$."participant"."member"?(@."resourceType" == "Patient")."id"'::jsonpath));
CREATE INDEX CONCURRENTLY IF NOT EXISTS immunization_export_patient ON "immunization" USING gin (jsonb_path_query_array(resource, '$."patient"?(@."resourceType" == "Patient")."id"'::jsonpath));
-- Small on that deployment
CREATE INDEX CONCURRENTLY IF NOT EXISTS allergyintolerance_export_asserter ON "allergyintolerance" USING gin (jsonb_path_query_array(resource, '$."asserter"?(@."resourceType" == "Patient")."id"'::jsonpath));
CREATE INDEX CONCURRENTLY IF NOT EXISTS allergyintolerance_export_patient ON "allergyintolerance" USING gin (jsonb_path_query_array(resource, '$."patient"?(@."resourceType" == "Patient")."id"'::jsonpath));
CREATE INDEX CONCURRENTLY IF NOT EXISTS allergyintolerance_export_recorder ON "allergyintolerance" USING gin (jsonb_path_query_array(resource, '$."recorder"?(@."resourceType" == "Patient")."id"'::jsonpath));
CREATE INDEX CONCURRENTLY IF NOT EXISTS claim_export_patient ON "claim" USING gin (jsonb_path_query_array(resource, '$."patient"?(@."resourceType" == "Patient")."id"'::jsonpath));
CREATE INDEX CONCURRENTLY IF NOT EXISTS claim_export_payee_party ON "claim" USING gin (jsonb_path_query_array(resource, '$."payee"."party"?(@."resourceType" == "Patient")."id"'::jsonpath));
CREATE INDEX CONCURRENTLY IF NOT EXISTS claimresponse_export_patient ON "claimresponse" USING gin (jsonb_path_query_array(resource, '$."patient"?(@."resourceType" == "Patient")."id"'::jsonpath));
CREATE INDEX CONCURRENTLY IF NOT EXISTS consent_export_patient ON "consent" USING gin (jsonb_path_query_array(resource, '$."patient"?(@."resourceType" == "Patient")."id"'::jsonpath));
CREATE INDEX CONCURRENTLY IF NOT EXISTS documentreference_export_subject ON "documentreference" USING gin (jsonb_path_query_array(resource, '$."subject"?(@."resourceType" == "Patient")."id"'::jsonpath));
CREATE INDEX CONCURRENTLY IF NOT EXISTS documentreference_export_author ON "documentreference" USING gin (jsonb_path_query_array(resource, '$."author"?(@."resourceType" == "Patient")."id"'::jsonpath));
CREATE INDEX CONCURRENTLY IF NOT EXISTS medicationdispense_export_subject ON "medicationdispense" USING gin (jsonb_path_query_array(resource, '$."subject"?(@."resourceType" == "Patient")."id"'::jsonpath));
CREATE INDEX CONCURRENTLY IF NOT EXISTS medicationdispense_export_subject ON "medicationdispense" USING gin (jsonb_path_query_array(resource, '$."subject"?(@."resourceType" == "Patient")?(@."resourceType" == "Patient")."id"'::jsonpath));
CREATE INDEX CONCURRENTLY IF NOT EXISTS medicationdispense_export_receiver ON "medicationdispense" USING gin (jsonb_path_query_array(resource, '$."receiver"?(@."resourceType" == "Patient")."id"'::jsonpath));
CREATE INDEX CONCURRENTLY IF NOT EXISTS questionnaireresponse_export_author ON "questionnaireresponse" USING gin (jsonb_path_query_array(resource, '$."author"?(@."resourceType" == "Patient")."id"'::jsonpath));
CREATE INDEX CONCURRENTLY IF NOT EXISTS questionnaireresponse_export_subject ON "questionnaireresponse" USING gin (jsonb_path_query_array(resource, '$."subject"?(@."resourceType" == "Patient")."id"'::jsonpath));
CREATE INDEX CONCURRENTLY IF NOT EXISTS relatedperson_export_patient ON "relatedperson" USING gin (jsonb_path_query_array(resource, '$."patient"?(@."resourceType" == "Patient")."id"'::jsonpath));
CREATE INDEX CONCURRENTLY IF NOT EXISTS servicerequest_export_subject ON "servicerequest" USING gin (jsonb_path_query_array(resource, '$."subject"?(@."resourceType" == "Patient")."id"'::jsonpath));
CREATE INDEX CONCURRENTLY IF NOT EXISTS servicerequest_export_performer ON "servicerequest" USING gin (jsonb_path_query_array(resource, '$."performer"?(@."resourceType" == "Patient")."id"'::jsonpath));
CREATE INDEX CONCURRENTLY IF NOT EXISTS specimen_export_subject ON "specimen" USING gin (jsonb_path_query_array(resource, '$."subject"?(@."resourceType" == "Patient")."id"'::jsonpath));
```

An index serves only its exact expression, and the expression depends on the deployment:

- Whether a path carries one `?(@."resourceType" == "Patient")` or two depends on the SearchParameter the box has for it. A US Core search parameter written as `subject.where(resolve() is Patient)` adds the second. The two examples above are what Aidbox 2610.6 generates with Payerbox's implementation guides.
- To take the expressions from your own box: on a copy of it, set `log_statement = all` in PostgreSQL, run one `Patient/$export` for a single patient, and read the `jsonb_path_query_array` paths from the log. They are bind parameters, so they are in the log's `DETAIL: Parameters:` lines.
- The path is a bind parameter in the export's query. PostgreSQL uses an expression index only when it plans the query with the value. An export opens its own connection and runs each type's query once, so it is planned with the value.

Each such index holds patient ids only and is small, but building it reads the whole table.

Measured on Aidbox 2610.6, on a box with 96 million Procedures, 29 million ExplanationOfBenefits and 30 million Conditions, with these indexes on the large tables:

| Export | Before | After |
|---|---|---|
| Provider Access, three types, one to seven members | about 17 minutes | 1 second |
| Provider Access or Payer-to-Payer, every type, two or three members | about 33 minutes | 13–15 seconds |

An export without `_type` includes AuditEvent, often the largest table: until AuditEvent had its two export indexes, the same exports took 3.5 minutes. Give every large table in your exports its indexes, AuditEvent included if your exports carry it.

## What indexes do not fix

**References written in FHIR form.** Aidbox stores a reference written through its API as `{"id": "123", "resourceType": "Patient"}`, and every search by reference, with either setting, compares those two fields. A record loaded around the API, by direct SQL or a raw dump, may keep `{"reference": "Patient/123"}` instead. No search by patient finds that record, and no index changes that. Check a sample of a large table:

```sql
SELECT count(*) FILTER (WHERE resource #>> '{subject,id}' IS NULL
                          AND resource #>> '{subject,reference}' IS NOT NULL) AS reference_only,
       count(*) AS sampled
FROM condition TABLESAMPLE SYSTEM (0.05);
```

**The count of a member's type history.** Aidbox counts every row of the member's history before it returns a page, and `_total=none` doesn't turn that off. The indexes of [Type history read by a member](#type-history-read-by-a-member) make the count fast; nothing makes it go away.

## Creating the indexes

Two ways work. Aidbox's `$sql` endpoint does not: it runs every query inside a transaction, which `CREATE INDEX CONCURRENTLY` refuses.

{% tabs %}
{% tab title="psql" %}
Connect to the primary database. A `SET` in the same session raises the memory for the build:

```sql
SET maintenance_work_mem = '1GB';   -- per session; the default 64 MB makes large builds slow
\timing on
CREATE INDEX CONCURRENTLY IF NOT EXISTS procedure_pt_idx ON procedure ((resource #>> '{subject,id}'));
ANALYZE procedure;                  -- gives the planner the new index's statistics
```
{% endtab %}
{% tab title="Aidbox $psql" %}
`POST /$psql` with `Aidbox-Sql-Autocommit: true`, which `CONCURRENTLY` needs, and `Aidbox-Sql-Async: true`. Aidbox answers `202` with an operation id at once and runs the build in the background, so no HTTP timeout ends it:

```bash
curl -s -X POST "<base>/\$psql" -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -H 'Aidbox-Sql-Autocommit: true' -H 'Aidbox-Sql-Async: true' \
  -d '{"query": "CREATE INDEX CONCURRENTLY IF NOT EXISTS procedure_pt_idx ON procedure ((resource #>> '"'"'{subject,id}'"'"'))"}'
# -> 202 {"operation-id": "…"}

curl -s "<base>/\$async-operations/<operation-id>" -H "Authorization: Bearer $TOKEN"   # counts.succeeded / failed
curl -s -X POST "<base>/\$async-operations/<operation-id>/\$cancel" -H "Authorization: Bearer $TOKEN"
```

- Send one statement per request. Several statements in one query string run as one implicit transaction, and `CONCURRENTLY` fails.
- A `SET maintenance_work_mem` cannot be sent along with the build, so the build uses the database default.
- The build runs on a connection of the Aidbox pod. If Aidbox restarts during a build of several hours, the build stops and leaves an invalid index (see below). Builds that long are safer from `psql`.
- Run `ANALYZE <table>` as a separate request when the build has finished.
{% endtab %}
{% endtabs %}

Follow a running build in either case:

```sql
SELECT relid::regclass, phase, blocks_done, blocks_total, tuples_done, tuples_total
FROM pg_stat_progress_create_index;
```

- `CONCURRENTLY` does not block writes, but it reads the table twice. A 120 GB table takes hours. Build during a maintenance window and watch disk space: the index, sort space and WAL (shipped to every replica) all need room.
- `CONCURRENTLY` cannot run inside a transaction. Run each statement on its own, without `BEGIN`.
- A build that fails or is cancelled leaves an invalid index that PostgreSQL ignores. Find it, drop it, and run the statement again:

  ```sql
  SELECT indexrelid::regclass FROM pg_index WHERE NOT indisvalid;
  DROP INDEX CONCURRENTLY <name>;
  ```

- `IF NOT EXISTS` checks only the name. Before you create an index, list what the table already has, so you do not build the same expression twice under another name:

  ```sql
  SELECT indexname, indexdef FROM pg_indexes WHERE tablename = 'condition';
  ```

## Finding what to index on your deployment

The lists above cover Payerbox itself. Your own apps and reports may search other fields. Aidbox records every search that completes, and it can list candidate indexes:

- `aidbox.index/get-search-param-stats` with `by: param` and `order-by: mean-time-ms` lists the slowest search parameters and whether a candidate index exists.
- `aidbox.index/list-search-param-indexes` with `resource-types` and `search-param` returns Aidbox's candidate `CREATE INDEX` statements for one parameter.
- PostgreSQL's `pg_stat_statements`, if enabled, shows the slowest SQL, including searches Aidbox does not record.

```bash
curl -s -X POST <base>/rpc -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"method": "aidbox.index/get-search-param-stats",
       "params": {"by": "param", "order-by": "mean-time-ms", "limit": 50}}'
```

Read the results with two caveats:

- A search that ran past the timeout is not recorded. A table where every search times out is missing from the statistics altogether.
- The candidate lists and the `has_index` flag know only Aidbox's own names and the `@>` form. They propose a whole-resource GIN for every reference parameter and show `has_index: false` for the `*_pt_idx` btrees of this page, even when those are used. Trust the plan from `_explain=plan,no-analyze`.

The `aidbox.index/suggest-index` and `aidbox.index/suggest-index-query` RPCs, still described in parts of the Aidbox documentation, are not available in Aidbox 2610.

## See also

- [Architecture](../architecture.md): the Aidbox instances and databases of a deployment
- [Deploy](../deploy.md): where Aidbox environment variables such as `BOX_FHIR_SEARCH_TOKEN_OPERATOR` are set
- [Upgrade](upgrade.md)
