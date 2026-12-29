---
description: Da Vinci PDex $davinci-data-export operation reference — async bulk export of member data scoped to a Group.
---

# $davinci-data-export

Exports clinical, claims, encounter, and prior-authorization data for the members of a `Group` as ndjson, defined by the [Da Vinci ATR IG](http://hl7.org/fhir/us/davinci-atr/) and referenced by the [Da Vinci PDex IG](https://build.fhir.org/ig/HL7/davinci-epdx/). It is the bulk entry point for both [Provider Access](../../interop-apis/provider-access.md) (Group produced by [`$provider-member-match`](provider-member-match.md)) and [Payer-to-Payer](../../interop-apis/payer-to-payer.md) (Group produced by [`$bulk-member-match`](bulk-member-match.md)).

The operation is **always asynchronous** and follows the [FHIR Bulk Data export pattern](https://hl7.org/fhir/uv/bulkdata/export.html): kick-off returns `202 Accepted` with `Content-Location`, the client polls the status URL, and downloads each ndjson file referenced in the completed manifest.

`exportType` selects the PDex scenario the request runs under (see [`exportType` values](#exporttype-values)). Scope follows the Da Vinci [Payer-to-Payer Bulk Data Exchange](https://build.fhir.org/ig/HL7/davinci-epdx/payertopayerbulkexchange.html) and [ATR `$davinci-data-export` requirements](https://hl7.org/fhir/us/davinci-atr/STU2.1/spec.html#requirements-for-implementation-of-the-davinci-data-export-operation):

- Opt-in / opt-out consent, per exportType
- Financial fields excluded from `ExplanationOfBenefit` and `Coverage`
- Drug claims and drug PAs dropped
- 5-year `ExplanationOfBenefit` `service-date` window for `payertopayer`

The kick-off endpoint is owned by Payerbox's interop app; status polling, output download, and cancellation are served by Aidbox at its standard Bulk Data Export URLs (`$export-status`, signed output URLs).

## Auth

SMART Backend Services and Client Credentials. A B2B client needs no access policy of its own (see [Access for B2B clients](../authentication.md#access-for-b2b-clients)). The export carries only the types the token's scope reads. Claims need `system/ExplanationOfBenefit.read`, which `system/*.read` does not grant (see [Provider Access and Payer-to-Payer scopes](../authentication.md#provider-access-and-payer-to-payer-scopes)). See [Authentication](../authentication.md).

Every `exportType` is limited to the organization the Group belongs to. The interop app compares the caller's [UDAP HL7 B2B `organization_id` claim](../authentication.md#hl7-b2b-authorization-extension-udap) with the identifiers recorded on the Group (every `Group.identifier` entry, plus `characteristic.valueReference.identifier` of the `match` characteristic that `$provider-member-match` and `$bulk-member-match` write) and requires the same `system` and `value`. Any other caller gets `403`. A caller whose token has no such claim, or a caller of a Group that records no identifier, passes only when its client id is listed in the interop app's `INTEROP_ADMIN_CLIENT_IDS` (default `box-ui`). The check runs before the Group's `active` flag and profile are looked at.

`payertopayer` gates the opt-in export on the [UDAP HL7 B2B `organization_id` claim](../authentication.md#hl7-b2b-authorization-extension-udap). A caller without the claim gets `403` from Aidbox. If an access policy of its own lets the request through, the interop app answers `401`.

## Kick-off

### Endpoint

```
POST <base>/fhir/Group/<group-id>/$davinci-data-export
```

`<group-id>` is the id of a Group resource — typically `MatchedMembers` from `$provider-member-match` or `$bulk-member-match`. `Prefer: respond-async` is required. Requests without it are rejected with `400`.

If a reverse proxy sets `X-Original-URI` to the external request URI, `Content-Location` points to `<external-base>/fhir/$export-status/<job-id>`. The completed manifest's `output[].url` entries are pre-signed object storage URLs. See [Routing and TLS](../../run-payerbox/deploy.md#routing-and-tls).

### Parameters

The request body must be a FHIR `Parameters` resource. Unsupported parameter names are rejected with `400`. Aidbox's `$export` also validates the body against its `BulkExportProfile` and returns `422` on shape errors (for example, an empty `parameter[]`).

<table>
<thead>
<tr><th>Dir.</th><th width="150">Parameter</th><th width="190">Type</th><th>Card.</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>IN</td><td><code>exportType</code></td><td>canonical (<code>valueCanonical</code>)</td><td>0..1</td><td>Selects the PDex scenario (consent rule + data scope). Supported values: <code>hl7.fhir.us.davinci-pdex#provider-download</code> and <code>hl7.fhir.us.davinci-pdex#payertopayer</code>. See <a href="#exporttype-values"><code>exportType</code> values</a>.</td></tr>
<tr><td>IN</td><td><code>_since</code></td><td>instant (<code>valueInstant</code>)</td><td>0..1</td><td>Only resources updated since this time. Must not be after <code>_until</code>.</td></tr>
<tr><td>IN</td><td><code>_until</code></td><td>instant (<code>valueInstant</code>)</td><td>0..1</td><td>Only resources updated up to this time. Must not be before <code>_since</code>.</td></tr>
<tr><td>IN</td><td><code>_type</code></td><td>string (<code>valueString</code>)</td><td>0..1</td><td>Comma-separated FHIR resource types to include (e.g. <code>Patient,Coverage,ExplanationOfBenefit</code>). Only US Core 6.1.0 types and <code>ExplanationOfBenefit</code> are allowed. Without it, the export includes those of these types that the token's scope can read.</td></tr>
<tr><td>IN</td><td><code>_typeFilter</code></td><td>string (<code>valueString</code>)</td><td>0..*</td><td>Per-type FHIR search expression (e.g. <code>Observation?category=laboratory</code>). A caller clause naming <code>ExplanationOfBenefit</code> is rejected with <code>400</code>: it would OR-merge with the interop app's injected pharmacy/service-date EOB filter and re-admit excluded data.</td></tr>
<tr><td>IN</td><td><code>_outputFormat</code></td><td>string (<code>valueString</code>)</td><td>0..1</td><td>Output format. <code>application/fhir+ndjson</code> is the default and only value supported in PDex 2.1.0.</td></tr>
<tr><td>IN</td><td><code>patient</code></td><td>reference (<code>valueReference</code>)</td><td>0..*</td><td>Narrow the export to specific Patients.</td></tr>
<tr><td>OUT</td><td>—</td><td>—</td><td>—</td><td><code>202 Accepted</code> with <code>Content-Location</code> pointing at the Aidbox status URL.</td></tr>
</tbody>
</table>

### exportType values

| Value | Used by | Consent rule | Data scope |
|---|---|---|---|
| `hl7.fhir.us.davinci-pdex#provider-download` | Provider Access | Member opt-out (`consentStrategy=opt-out`, PDex Provider Consent, `provision.type=deny`) | Full member record, minus drug claims / drug PAs and money fields |
| `hl7.fhir.us.davinci-pdex#payertopayer` | Payer-to-Payer | Active opt-in `Consent` asserted at `$bulk-member-match` time (`consentStrategy=opt-in`, HRex Consent) | Same as `provider-download`, plus `ExplanationOfBenefit` floored to a 5-year `service-date` window |

Denied PAs are not yet excluded, and a caller `_typeFilter` naming `ExplanationOfBenefit` is rejected with `400`.

{% hint style="info" %}
Financial filtering requires Aidbox's `fhir.bulk-data.export.nested-elements` setting. The [Quickstart Docker Compose](../../get-started/quickstart-run-locally.md) turns it on via `BOX_FHIR_BULK_DATA_EXPORT_NESTED_ELEMENTS`; see [Aidbox nested `_elements`](https://www.health-samurai.io/docs/aidbox/api/bulk-api/export#nested-elements).
{% endhint %}

### Example

{% tabs %}
{% tab title="Request" %}
```http
POST /fhir/Group/<group-id>/$davinci-data-export
Content-Type: application/fhir+json
Prefer: respond-async

{
  "resourceType": "Parameters",
  "parameter": [
    {"name": "exportType", "valueCanonical": "hl7.fhir.us.davinci-pdex#payertopayer"},
    {"name": "_type",      "valueString":    "Patient,Coverage,ExplanationOfBenefit,Condition,Observation,MedicationRequest"},
    {"name": "_since",     "valueInstant":   "2021-01-01T00:00:00Z"}
  ]
}
```
{% endtab %}
{% tab title="Response (accepted)" %}
```http
HTTP/1.1 202 Accepted
Content-Location: <base>/fhir/$export-status/<job-id>
```
{% endtab %}
{% tab title="Response (missing Prefer)" %}
```http
HTTP/1.1 400 Bad Request
Content-Type: application/fhir+json

{
  "resourceType": "OperationOutcome",
  "issue": [{
    "severity": "error",
    "code": "processing",
    "diagnostics": "This operation requires Prefer: respond-async header"
  }]
}
```
{% endtab %}
{% tab title="Response (bad body)" %}
```http
HTTP/1.1 400 Bad Request
Content-Type: application/fhir+json
```

Interop returns one of these diagnostics:

- `Request body must be a FHIR Parameters resource`
- `Unsupported parameter(s): <name>`
- `Parameter exportType is required`
- `Parameter exportType must appear at most once`
- `Parameter exportType must use valueCanonical`
- `Unsupported exportType: <value>`
- `_outputFormat must be application/fhir+ndjson, got: <value>`
- `Caller-supplied _typeFilter on ExplanationOfBenefit is not supported`
- `Parameter _since must not be after _until, got _since="<value>" _until="<value>"`
{% endtab %}
{% tab title="Response (missing UDAP claim)" %}
```http
HTTP/1.1 403 Forbidden
Content-Type: application/fhir+json

{
  "resourceType": "OperationOutcome",
  "id": "forbidden",
  "issue": [{
    "severity": "fatal",
    "code": "forbidden",
    "diagnostics": "Forbidden"
  }]
}
```
{% endtab %}
{% tab title="Response (not the Group's organization)" %}
```http
HTTP/1.1 403 Forbidden
Content-Type: application/fhir+json

{
  "resourceType": "OperationOutcome",
  "issue": [{
    "severity": "error",
    "code": "forbidden",
    "diagnostics": "Group/<id> is not accessible to the caller"
  }]
}
```
{% endtab %}
{% tab title="Response (group not found)" %}
```http
HTTP/1.1 404 Not Found
Content-Type: application/fhir+json

{
  "resourceType": "OperationOutcome",
  "id": "not-found",
  "issue": [{
    "severity": "fatal",
    "code": "not-found",
    "diagnostics": "Resource Group/<id> not found"
  }]
}
```
{% endtab %}
{% endtabs %}

## Export tracking

Once the export completes, Payerbox records the export on the `Group` with the PDex 2.1.0 tracking extensions:

| Extension | On | Value |
|---|---|---|
| [`base-ext-members-opted-out`](https://hl7.org/fhir/us/davinci-pdex/STU2.1/StructureDefinition-base-ext-members-opted-out.html) | `Group` | Members left out by the consent rule: opted out for `provider-download`, no valid opt-in for `payertopayer` |
| [`base-ext-last-transmission`](https://hl7.org/fhir/us/davinci-pdex/STU2.1/StructureDefinition-base-ext-last-transmission.html) | each exported `Group.member` | The manifest's `transactionTime`, or the request's `_until` if earlier |
| [`base-ext-last-types`](https://hl7.org/fhir/us/davinci-pdex/STU2.1/StructureDefinition-base-ext-last-types.html) | each exported `Group.member` | The request's `_type`, or the default type list |
| [`base-ext-last-typefilter`](https://hl7.org/fhir/us/davinci-pdex/STU2.1/StructureDefinition-base-ext-last-typefilter.html) | each exported `Group.member` | The request's `_typeFilter`; removed when the request has none |

An opt-out counts only while its `provision.period` is in force. Members left out by the consent rule, or outside the requested `patient` subset, keep their previous values. Tracking is written up to 30 s after the export completes; a cancelled, failed or timed-out export writes none, and neither does one still running when the interop app restarts. A failure there does not affect the export.

## Status polling

### Endpoint

```
GET <base>/fhir/$export-status/<job-id>
```

Served by Aidbox per the [FHIR Bulk Data status spec](https://hl7.org/fhir/uv/bulkdata/export.html#bulk-data-status-request). `<job-id>` is the id at the end of the `Content-Location` from kick-off. A B2B client polls only jobs its own client started. Another client's job and an unknown id return `403`.

### Parameters

| Job state | HTTP | Headers | Body |
|---|---|---|---|
| in progress | 202 | `X-Progress`, `Retry-After` | — |
| completed | 200 | `Content-Type: application/json` | [Bulk Data manifest](https://hl7.org/fhir/uv/bulkdata/export.html#response---complete-status) |
| failed | 500 | — | `BulkExportStatus` resource carrying `status="error"` and an `extension[BulkExportStatus.internal-error]` |
| cancelled | 404 | — | `OperationOutcome` |
| unknown, or started by another client | 403 | — | `OperationOutcome` |

An export that produces no files completes with `200`, but Aidbox leaves the `output` element out of the manifest instead of returning an empty array. This is what an export of a `MatchedMembers` Group with no members returns, so treat `200` as completion rather than waiting for `output`.

### Example

{% tabs %}
{% tab title="Request" %}
```http
GET /fhir/$export-status/<job-id>
```
{% endtab %}
{% tab title="Response (in progress)" %}
```http
HTTP/1.1 202 Accepted
X-Progress: in-progress
Retry-After: 30
```
{% endtab %}
{% tab title="Response (completed)" %}
```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "transactionTime": "2026-05-15T13:40:00Z",
  "request": "<base>/fhir/Group/<group-id>/$export",
  "requiresAccessToken": true,
  "output": [
    {"type": "Patient",              "url": "<signed-url>/patient.ndjson"},
    {"type": "Coverage",             "url": "<signed-url>/coverage.ndjson"},
    {"type": "ExplanationOfBenefit", "url": "<signed-url>/eob.ndjson"}
  ],
  "error": [],
  "deleted": []
}
```
{% endtab %}
{% tab title="Response (failed)" %}
```http
HTTP/1.1 500 Internal Server Error
Content-Type: application/json

{
  "resourceType": "BulkExportStatus",
  "id": "<job-id>",
  "status": "error",
  "request": "<base>/fhir/Group/<group-id>/$export",
  "extension": [{
    "url": "urn:url:extension:BulkExportStatus.internal-error",
    "valueString": "<reason>"
  }]
}
```
{% endtab %}
{% endtabs %}

## Output download

### Endpoint

Each entry in the completed manifest's `output[].url` is a pre-signed URL pointing at the object-store bucket Aidbox is configured to use (for example, Amazon S3, Google Cloud Storage, or an S3-compatible store such as RustFS). Fetch them directly:

```
GET <output-url>
Authorization: Bearer <token>      # only if `requiresAccessToken: true`
Accept: application/fhir+ndjson
```

Each file is newline-delimited JSON — one FHIR resource per line. Stream-parse line by line.

### Example

{% tabs %}
{% tab title="Request" %}
```http
GET <signed-url>/patient.ndjson
Accept: application/fhir+ndjson
```
{% endtab %}
{% tab title="Response" %}
```http
HTTP/1.1 200 OK
Content-Type: application/fhir+ndjson
```

Body (one resource per line):

```
{"resourceType":"Patient","id":"patient-1","name":[{"family":"Smith","given":["John"]}],"gender":"male","birthDate":"1970-05-15"}
{"resourceType":"Patient","id":"patient-2","name":[{"family":"Doe","given":["Jane"]}],"gender":"female","birthDate":"1985-03-12"}
```
{% endtab %}
{% endtabs %}

## Cancellation

### Endpoint

```
DELETE <base>/fhir/$export-status/<job-id>
```

Served by Aidbox per the [FHIR Bulk Data cancel spec](https://hl7.org/fhir/uv/bulkdata/export.html#bulk-data-delete-request). Returns `202 Accepted` for a known job (running or terminal) and `404` for a job that is already cancelled. A B2B client cancels only jobs its own client started. Another client's job and an unknown id return `403`.

### Example

{% tabs %}
{% tab title="Request" %}
```http
DELETE /fhir/$export-status/<job-id>
```
{% endtab %}
{% tab title="Response" %}
```http
HTTP/1.1 202 Accepted
```
{% endtab %}
{% endtabs %}

## Errors

| Status | Where | Cause |
|---|---|---|
| 400 | Kick-off (interop) | `Prefer: respond-async` missing |
| 400 | Kick-off (interop) | Body is not a `Parameters` resource |
| 400 | Kick-off (interop) | Unsupported parameter name |
| 400 | Kick-off (interop) | `exportType` missing, repeated, or not `valueCanonical` |
| 400 | Kick-off (interop) | `exportType` value unknown |
| 400 | Kick-off (interop) | `_outputFormat` not `application/fhir+ndjson` |
| 400 | Kick-off (interop) | Caller `_typeFilter` naming `ExplanationOfBenefit` |
| 400 | Kick-off (interop) | `_since` after `_until` |
| 400 | Kick-off (interop) | `_type` names a type outside US Core 6.1.0 and `ExplanationOfBenefit` ("_type includes resource types outside the Da Vinci data export: …"), or names no type at all ("_type must name at least one resource type") |
| 401 | Kick-off (interop) | `payertopayer` export whose access token carries no UDAP HL7 B2B `organization_id` claim, when an access policy of the caller's own lets the request through |
| 403 | Kick-off (Aidbox) | Any `exportType`: the access token carries no UDAP HL7 B2B `organization_id` claim, and the caller has no access policy of its own |
| 403 | Kick-off (interop) | Any `exportType`: the Group's identifiers do not include the caller's UDAP HL7 B2B `organization_id`, or the caller has no such claim and is not in `INTEROP_ADMIN_CLIENT_IDS` |
| 403 | Kick-off (interop) | No `_type`, and the token's scope reads none of the exportable types ("The token scope grants read access to no exportable resource types"). Without `_type` the export carries the exportable types the scope reads |
| 422 | Kick-off (interop) | `exportType` is a recognized Da Vinci canonical this server does not yet translate |
| 422 | Kick-off (interop) | Group `meta.profile` incompatible with `exportType` |
| 422 | Kick-off (interop) | Group is inactive |
| 404 | Kick-off (Aidbox) | `Group/<id>` not found |
| 403 | Status / cancel (Aidbox) | Unknown `<job-id>`, or the job was started by another client |
| 404 | Status / cancel (Aidbox) | The job is cancelled, or a caller with an access policy of its own sent an unknown `<job-id>` |
| 422 | Kick-off (Aidbox) | Body fails `BulkExportProfile` validation (for example empty `parameter[]`) |
| 500 | Status (Aidbox) | Background export failed; see `BulkExportStatus.extension[BulkExportStatus.internal-error]` |

See the [Provider Access](../../interop-apis/provider-access.md) and [Payer-to-Payer](../../interop-apis/payer-to-payer.md) pillars.
