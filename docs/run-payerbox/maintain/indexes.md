---
description: The Aidbox setting and the PostgreSQL indexes a Payerbox deployment needs for large tables, per API and app.
---
# Database Indexes

Aidbox stores each FHIR resource type in its own PostgreSQL table and creates no search indexes. Without an index, a search reads the whole table, and on large tables Payerbox APIs time out. This page lists the setting and the indexes each part of Payerbox needs.

Create the indexes for tables that hold more than about 100,000 rows or will soon. In order:

1. Set the [token operator](#token-operator).
2. Create the [patient indexes](#patient-access-and-provider-access).
3. If the audit log is on, add the [AuditEvent override](#auditevent-read-by-a-member).
4. Create the [export indexes](#bulk-export).
5. For types whose history members read, add the [history indexes](#type-history-read-by-a-member).
6. Add the indexes of the other sections for the apps you run.
7. [Run `ANALYZE` and check the plans](#creating-the-indexes).

## Token operator

Set this on every Aidbox that serves the Payerbox APIs:

```yaml
BOX_FHIR_SEARCH_TOKEN_OPERATOR: "#>>"
```

| Setting | SQL for `Condition?patient=123` | Index that serves it |
|---|---|---|
| `@>` (default) | `resource @> '{"subject":{"resourceType":"Patient","id":"123"}}'` | GIN on the whole resource |
| `#>>` | `resource #>> '{subject,id}' = '123'` | btree on `(resource #>> '{subject,id}')` |

Btree indexes are small, and the planner estimates them correctly; with `@>` it often skips the GIN and reads the table. `#>>` applies only to paths without arrays: searches on codes, identifiers and lists of references keep `@>` and use a GIN on the whole resource.

Aidbox restarts to apply the setting. Check it on a running box:

```bash
curl -s -H "Authorization: Bearer $TOKEN" \
  "<base>/fhir/Condition?patient=123&_explain=plan,no-analyze"
```

Expect `#>>` in `query` and `Index Scan using condition_pt_idx` in `plan`.

{% hint style="danger" %}
Do not use `_explain=analyze` on a large database: it runs the query.
{% endhint %}

## Patient Access and Provider Access

[Patient Access](../../interop-apis/patient-access.md) searches always carry `patient`. One btree per type serves them, including searches that also filter by date, code, category or status:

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

[Provider Access](../../interop-apis/provider-access.md) and [Payer-to-Payer](../../interop-apis/payer-to-payer.md) read the same records through [bulk export](#bulk-export).

## Member match

`$member-match`, `$bulk-member-match`, `$provider-member-match` and the Admin Portal's member enrollment look up a Patient by name and birth date, then the member's Coverage:

```sql
CREATE INDEX CONCURRENTLY IF NOT EXISTS patient_birthdate_param_knife_date_min_low_tstz  ON patient  USING btree ((knife_extract_min_timestamptz(resource, '[["birthDate"]]')));
CREATE INDEX CONCURRENTLY IF NOT EXISTS patient_birthdate_param_knife_date_max_high_tstz ON patient  USING btree ((knife_extract_max_timestamptz(resource, '[["birthDate"]]')));
CREATE INDEX CONCURRENTLY IF NOT EXISTS patient_family_param_knife_string_exact          ON patient  USING gin ((knife_extract_text(resource, '[["name","family"]]')));
CREATE INDEX CONCURRENTLY IF NOT EXISTS patient_given_param_knife_string_exact           ON patient  USING gin ((knife_extract_text(resource, '[["name","given"]]')));
CREATE INDEX CONCURRENTLY IF NOT EXISTS coverage_subscriber_id_idx                       ON coverage ((resource #>> '{subscriberId}'));
CREATE INDEX CONCURRENTLY IF NOT EXISTS coverage_resource_jsonb                          ON coverage USING gin (resource);
```

Aidbox compares names with a case-insensitive collation. Check with `_explain=plan,no-analyze` that the name indexes are used.

## Provider Directory and MPF publishing

[Provider Directory](../../interop-apis/provider-directory.md) is searched by name, specialty, location, network and organization. The [MPF pipeline](../provider-directory-pipeline.md) reads the same tables by `_profile`:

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

Create `<table>_resource_profile` the same way for the other directory tables that hold many rows. The trigram indexes need `CREATE EXTENSION IF NOT EXISTS pg_trgm;`.

## Prior authorization

[PAS](../../prior-auth/pas.md) looks up a Claim by identifier and its ClaimResponse by request. The UM worker polls Tasks by code and status:

```sql
CREATE INDEX CONCURRENTLY IF NOT EXISTS claim_resource_jsonb      ON claim         USING gin (resource);
CREATE INDEX CONCURRENTLY IF NOT EXISTS claimresponse_request_idx ON claimresponse ((resource #>> '{request,id}'));
CREATE INDEX CONCURRENTLY IF NOT EXISTS task_resource_jsonb       ON task          USING gin (resource);
```

## Interop and data loads

Interop checks Consents by `patient`, which `consent_pt_idx` serves. Interbox feeds look up Patient, Organization and Claim by `identifier`; Organization and Claim are covered above:

```sql
CREATE INDEX CONCURRENTLY IF NOT EXISTS patient_resource_jsonb ON patient USING gin (resource);
```

## FHIR App Portal

The Admin Portal's audit log reads AuditEvent with its own SQL. Create `auditevent_resource_recorded` on the Developer Portal's Aidbox too:

```sql
CREATE INDEX CONCURRENTLY IF NOT EXISTS auditevent_resource_agent_gin   ON auditevent USING gin ((resource -> 'agent') jsonb_path_ops);
CREATE INDEX CONCURRENTLY IF NOT EXISTS auditevent_resource_entity_gin  ON auditevent USING gin ((resource -> 'entity') jsonb_path_ops);
CREATE INDEX CONCURRENTLY IF NOT EXISTS auditevent_resource_subtype_gin ON auditevent USING gin ((resource -> 'subtype') jsonb_path_ops);
CREATE INDEX CONCURRENTLY IF NOT EXISTS auditevent_resource_recorded ON auditevent ((resource ->> 'recorded') DESC NULLS LAST, id DESC);
CREATE INDEX CONCURRENTLY IF NOT EXISTS auditevent_nonrest_recorded  ON auditevent ((resource ->> 'recorded') DESC NULLS LAST, id DESC)
  WHERE (resource -> 'type' ->> 'code') <> 'rest';
```

## AuditEvent read by a member

A member's token reads AuditEvent through `agent.who` and `entity.what`. Both are arrays, so no btree serves the search. Override the `patient` parameter with an Aidbox `Search` resource and index its expression:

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

Put the `Search` resource into the Aidbox init bundle (`PUT Search/AuditEvent.patient`). The override covers `patient` only; `agent` and `entity` searches are unchanged.

## Type history read by a member

A member's `GET /fhir/<Type>/_history` filters by every compartment parameter of the type, over the table and its `_history` table. Index each parameter on both tables. For Condition (`subject`, `asserter`) and ExplanationOfBenefit (`patient`, `payee`):

```sql
CREATE INDEX CONCURRENTLY IF NOT EXISTS condition_asserter_idx ON condition ((resource #>> '{asserter,id}'));
CREATE INDEX CONCURRENTLY IF NOT EXISTS condition_history_pt_idx ON condition_history ((resource #>> '{subject,id}'));
CREATE INDEX CONCURRENTLY IF NOT EXISTS condition_history_asserter_idx ON condition_history ((resource #>> '{asserter,id}'));
CREATE INDEX CONCURRENTLY IF NOT EXISTS explanationofbenefit_payee_idx ON explanationofbenefit ((resource #>> '{payee,party,id}'));
CREATE INDEX CONCURRENTLY IF NOT EXISTS explanationofbenefit_history_pt_idx ON explanationofbenefit_history ((resource #>> '{patient,id}'));
CREATE INDEX CONCURRENTLY IF NOT EXISTS explanationofbenefit_history_payee_idx ON explanationofbenefit_history ((resource #>> '{payee,party,id}'));
```

Index other types the same way if members read their history; their parameters are the paths in [Bulk export](#bulk-export). Paths through arrays (`Observation.performer`, `Procedure.performer.actor`, `CareTeam.participant.member`, `Coverage.payor`) need a whole-resource GIN instead.

## Bulk export

Provider Access and Payer-to-Payer use Aidbox's `$export`. It filters each type with a `jsonb_path_query_array(...) ?| ARRAY[<patient ids>]` condition per compartment path, and each condition needs a GIN on its exact expression. An export without `_type` includes AuditEvent:

```sql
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
CREATE INDEX CONCURRENTLY IF NOT EXISTS medicationdispense_export_patient ON "medicationdispense" USING gin (jsonb_path_query_array(resource, '$."subject"?(@."resourceType" == "Patient")?(@."resourceType" == "Patient")."id"'::jsonpath));
CREATE INDEX CONCURRENTLY IF NOT EXISTS medicationdispense_export_receiver ON "medicationdispense" USING gin (jsonb_path_query_array(resource, '$."receiver"?(@."resourceType" == "Patient")."id"'::jsonpath));
CREATE INDEX CONCURRENTLY IF NOT EXISTS questionnaireresponse_export_author ON "questionnaireresponse" USING gin (jsonb_path_query_array(resource, '$."author"?(@."resourceType" == "Patient")."id"'::jsonpath));
CREATE INDEX CONCURRENTLY IF NOT EXISTS questionnaireresponse_export_subject ON "questionnaireresponse" USING gin (jsonb_path_query_array(resource, '$."subject"?(@."resourceType" == "Patient")."id"'::jsonpath));
CREATE INDEX CONCURRENTLY IF NOT EXISTS relatedperson_export_patient ON "relatedperson" USING gin (jsonb_path_query_array(resource, '$."patient"?(@."resourceType" == "Patient")."id"'::jsonpath));
CREATE INDEX CONCURRENTLY IF NOT EXISTS servicerequest_export_subject ON "servicerequest" USING gin (jsonb_path_query_array(resource, '$."subject"?(@."resourceType" == "Patient")."id"'::jsonpath));
CREATE INDEX CONCURRENTLY IF NOT EXISTS servicerequest_export_performer ON "servicerequest" USING gin (jsonb_path_query_array(resource, '$."performer"?(@."resourceType" == "Patient")."id"'::jsonpath));
CREATE INDEX CONCURRENTLY IF NOT EXISTS specimen_export_subject ON "specimen" USING gin (jsonb_path_query_array(resource, '$."subject"?(@."resourceType" == "Patient")."id"'::jsonpath));
```

These are the expressions Aidbox 2610.6 generates with Payerbox's implementation guides. A box with other SearchParameters may generate others. To read them, set `log_statement = all` on a copy of the database, run one `Patient/$export`, and take the paths from the log's `DETAIL: Parameters:` lines.

## References in FHIR form

Aidbox searches match references stored as `{"id": "123", "resourceType": "Patient"}`. Records loaded around the API with `{"reference": "Patient/123"}` are never found by patient, with or without an index. Check a sample of a large table:

```sql
SELECT count(*) FILTER (WHERE resource #>> '{subject,id}' IS NULL
                          AND resource #>> '{subject,reference}' IS NOT NULL) AS reference_only,
       count(*) AS sampled
FROM condition TABLESAMPLE SYSTEM (0.05);
```

## Creating the indexes

Use `psql` or Aidbox's `$psql`. The `$sql` endpoint runs each query in a transaction, which `CREATE INDEX CONCURRENTLY` refuses.

{% tabs %}
{% tab title="psql" %}
Connect to the primary database:

```sql
SET maintenance_work_mem = '1GB';   -- per session; the default 64 MB makes large builds slow
\timing on
CREATE INDEX CONCURRENTLY IF NOT EXISTS procedure_pt_idx ON procedure ((resource #>> '{subject,id}'));
ANALYZE procedure;                  -- gives the planner the new index's statistics
```
{% endtab %}
{% tab title="Aidbox $psql" %}
`Aidbox-Sql-Autocommit: true` is required for `CONCURRENTLY`; `Aidbox-Sql-Async: true` runs the build in the background and answers `202` with an operation id:

```bash
curl -s -X POST "<base>/\$psql" -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -H 'Aidbox-Sql-Autocommit: true' -H 'Aidbox-Sql-Async: true' \
  -d '{"query": "CREATE INDEX CONCURRENTLY IF NOT EXISTS procedure_pt_idx ON procedure ((resource #>> '"'"'{subject,id}'"'"'))"}'
# -> 202 {"operation-id": "…"}

curl -s "<base>/\$async-operations/<operation-id>" -H "Authorization: Bearer $TOKEN"   # counts.succeeded / failed
curl -s -X POST "<base>/\$async-operations/<operation-id>/\$cancel" -H "Authorization: Bearer $TOKEN"
```

- Send one statement per request, and `ANALYZE <table>` as a separate request after the build.
- The build uses the database's `maintenance_work_mem` and stops if Aidbox restarts. Run builds of several hours from `psql`.
{% endtab %}
{% endtabs %}

Follow a running build in either case:

```sql
SELECT relid::regclass, phase, blocks_done, blocks_total, tuples_done, tuples_total
FROM pg_stat_progress_create_index;
```

- `CONCURRENTLY` does not block writes but reads the table twice; a large table takes hours. Build in a maintenance window and watch disk space, WAL included.
- A failed or cancelled build leaves an invalid index. Drop it and run the statement again:

  ```sql
  SELECT indexrelid::regclass FROM pg_index WHERE NOT indisvalid;
  DROP INDEX CONCURRENTLY <name>;
  ```

- `IF NOT EXISTS` checks only the name. List the table's indexes first, so you do not build the same expression twice:

  ```sql
  SELECT indexname, indexdef FROM pg_indexes WHERE tablename = 'condition';
  ```

## Finding what to index on your deployment

Your own apps and reports may search fields this page does not cover. Aidbox records completed searches:

- `aidbox.index/get-search-param-stats` with `by: param` lists the slowest search parameters.
- `aidbox.index/list-search-param-indexes` returns Aidbox's candidate indexes for one parameter.
- PostgreSQL's `pg_stat_statements`, if enabled, shows the slowest SQL.

```bash
curl -s -X POST <base>/rpc -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"method": "aidbox.index/get-search-param-stats",
       "params": {"by": "param", "order-by": "mean-time-ms", "limit": 50}}'
```

A search that ran past the timeout is not recorded, so check slow tables with `_explain=plan,no-analyze` as well.

## See also

- [Architecture](../architecture.md): the Aidbox instances and databases of a deployment
- [Deploy](../deploy.md): where Aidbox environment variables such as `BOX_FHIR_SEARCH_TOKEN_OPERATOR` are set
- [Upgrade](upgrade.md)
