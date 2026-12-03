---
description: Da Vinci PDex $provider-member-match operation reference — async kick-off, status polling, ndjson output, cancellation.
---

# $provider-member-match

Matches a batch of provider-submitted members against payer-side Patients and produces one to three `Group` resources, defined by the [Da Vinci PDex IG](https://hl7.org/fhir/us/davinci-pdex/STU2.2/) STU 2.2.0. The `MatchedMembers` Group id is the input to [`$davinci-data-export`](davinci-data-export.md) for the Provider Access bulk export.

Payerbox loads PDex STU 2.1.0, which does not define this operation, and adds the STU 2.2.0 profiles the operation uses as a separate package. See [Implementation Guides](../implementation-guides.md#provider-member-match-profiles).

The operation is **always asynchronous** and follows the [FHIR Bulk Data kick-off pattern](https://hl7.org/fhir/uv/bulkdata/export.html#bulk-data-kick-off-request): kick-off returns `202 Accepted` with `Content-Location`, the client polls the status URL, and downloads the result as a single-line ndjson `Parameters` resource.

## Test dataset

Request and Response examples on this page reference this dataset. Load it first to reproduce them.

Load it in two passes from the Aidbox REST Console: FHIR resources and `Client` through `/fhir`, `AccessPolicy` through the Aidbox base endpoint.

<details>

<summary>Click to view test dataset bundle JSON</summary>

First, the FHIR resources and the clients. Each `Client` carries the `client-hl7B2b` extension pointing at the Organization whose NPI it presents, and goes through `/fhir` (see [Registering a B2B client](../authentication.md#registering-a-b2b-client)):

```http
POST /fhir
Content-Type: application/fhir+json

{
  "resourceType": "Bundle",
  "type": "transaction",
  "entry": [
    {
      "request": {"method": "PUT", "url": "/Organization/test-payer-001"},
      "resource": {
        "resourceType": "Organization",
        "id": "test-payer-001",
        "name": "Test Payer Organization",
        "identifier": [{"system": "http://hl7.org/fhir/sid/us-npi", "value": "5555555555"}]
      }
    },
    {
      "request": {"method": "PUT", "url": "/Organization/test-provider-001"},
      "resource": {
        "resourceType": "Organization",
        "id": "test-provider-001",
        "name": "Test Provider Organization",
        "identifier": [{"system": "http://hl7.org/fhir/sid/us-npi", "value": "1982947230"}]
      }
    },
    {
      "request": {"method": "PUT", "url": "/Organization/other-payer-001"},
      "resource": {
        "resourceType": "Organization",
        "id": "other-payer-001",
        "name": "Other Payer (not the requester)",
        "identifier": [{"system": "http://hl7.org/fhir/sid/us-npi", "value": "9999999946"}]
      }
    },
    {
      "request": {"method": "PUT", "url": "/Patient/test-member-001"},
      "resource": {
        "resourceType": "Patient",
        "id": "test-member-001",
        "name": [{"family": "Johnson", "given": ["Robert"]}],
        "gender": "male",
        "birthDate": "1952-07-25",
        "identifier": [{"system": "http://example.org/member-id", "value": "M12345"}]
      }
    },
    {
      "request": {"method": "PUT", "url": "/Patient/test-member-002"},
      "resource": {
        "resourceType": "Patient",
        "id": "test-member-002",
        "name": [{"family": "Williams", "given": ["Sarah"]}],
        "gender": "female",
        "birthDate": "1985-03-12",
        "identifier": [{"system": "http://example.org/member-id", "value": "M67890"}]
      }
    },
    {
      "request": {"method": "PUT", "url": "/Coverage/test-coverage-001"},
      "resource": {
        "resourceType": "Coverage",
        "id": "test-coverage-001",
        "status": "active",
        "identifier": [{"type": {"coding": [{"system": "http://terminology.hl7.org/CodeSystem/v2-0203", "code": "MB"}]}, "value": "MB-001"}],
        "subscriberId": "SUB-001",
        "beneficiary": {"reference": "Patient/test-member-001"},
        "payor": [{"reference": "Organization/test-payer-001"}]
      }
    },
    {
      "request": {"method": "PUT", "url": "/Coverage/test-coverage-002"},
      "resource": {
        "resourceType": "Coverage",
        "id": "test-coverage-002",
        "status": "active",
        "subscriberId": "SUB-002",
        "beneficiary": {"reference": "Patient/test-member-002"},
        "payor": [{"reference": "Organization/test-payer-001"}]
      }
    },
    {
      "request": {"method": "PUT", "url": "/Consent/test-optout-member-002"},
      "resource": {
        "resourceType": "Consent",
        "id": "test-optout-member-002",
        "status": "active",
        "scope": {"coding": [{"system": "http://terminology.hl7.org/CodeSystem/consentscope", "code": "patient-privacy"}]},
        "patient": {"reference": "Patient/test-member-002"},
        "category": [{"coding": [{"system": "http://hl7.org/fhir/us/davinci-pdex/CodeSystem/pdex-consent-api-purpose", "code": "provider-access"}]}],
        "provision": {"type": "deny"},
        "policyRule": {"coding": [{"system": "http://terminology.hl7.org/CodeSystem/v3-ActCode", "code": "OPTIN"}]}
      }
    },
    {
      "request": {"method": "PUT", "url": "/Client/test-payer-client"},
      "resource": {
        "resourceType": "Client",
        "id": "test-payer-client",
        "secret": "test-payer-secret",
        "grant_types": ["client_credentials"],
        "auth": {"client_credentials": {"token_format": "jwt", "access_token_expiration": 3600}},
        "extension": [{
          "url": "http://health-samurai.io/fhir/core/StructureDefinition/client-hl7B2b",
          "extension": [
            {"url": "organization", "valueReference": {"reference": "Organization/test-payer-001"}},
            {"url": "organizationIdentifierSystem", "valueUri": "http://hl7.org/fhir/sid/us-npi"},
            {"url": "purposeOfUse", "valueCoding": {"system": "http://terminology.hl7.org/CodeSystem/v3-ActReason", "code": "HPAYMT"}}
          ]
        }]
      }
    },
    {
      "request": {"method": "PUT", "url": "/Client/test-provider-client"},
      "resource": {
        "resourceType": "Client",
        "id": "test-provider-client",
        "secret": "test-provider-secret",
        "grant_types": ["client_credentials"],
        "auth": {"client_credentials": {"token_format": "jwt", "access_token_expiration": 3600}},
        "extension": [{
          "url": "http://health-samurai.io/fhir/core/StructureDefinition/client-hl7B2b",
          "extension": [
            {"url": "organization", "valueReference": {"reference": "Organization/test-provider-001"}},
            {"url": "organizationIdentifierSystem", "valueUri": "http://hl7.org/fhir/sid/us-npi"},
            {"url": "purposeOfUse", "valueCoding": {"system": "http://terminology.hl7.org/CodeSystem/v3-ActReason", "code": "TREAT"}}
          ]
        }]
      }
    }
  ]
}
```

Then the access policies, through the Aidbox base endpoint:

```http
POST /
Content-Type: application/json

{
  "resourceType": "Bundle",
  "type": "transaction",
  "entry": [
    {
      "request": {"method": "PUT", "url": "/AccessPolicy/allow-test-payer-client"},
      "resource": {
        "resourceType": "AccessPolicy",
        "id": "allow-test-payer-client",
        "engine": "allow",
        "link": [{"resourceType": "Client", "id": "test-payer-client"}]
      }
    },
    {
      "request": {"method": "PUT", "url": "/AccessPolicy/allow-test-provider-client"},
      "resource": {
        "resourceType": "AccessPolicy",
        "id": "allow-test-provider-client",
        "engine": "allow",
        "link": [{"resourceType": "Client", "id": "test-provider-client"}]
      }
    }
  ]
}
```

</details>

## Auth

SMART Backend Services. Caller identity comes from the [UDAP HL7 B2B `organization_id` claim](../authentication.md#hl7-b2b-authorization-extension-udap), which Aidbox emits when the calling `Client` carries a `client-hl7B2b` extension. A token without it is rejected with `403`.

Examples below use a token issued to `test-provider-client` from the [Test dataset](#test-dataset); its claim reads `http://hl7.org/fhir/sid/us-npi#1982947230`. That client authenticates with a shared secret ([Client Credentials](../authentication.md#client-credentials)); production callers use asymmetric JWT.

## Kick-off

### Endpoint

```
POST <base>/fhir/Group/$provider-member-match
```

`Prefer: respond-async` is required. Requests without it are rejected with `400`.

### Parameters

The request body is a `Parameters` resource with one or more `MemberBundle` entries, validated against the [`provider-parameters-multi-member-match-bundle-in`](https://hl7.org/fhir/us/davinci-pdex/STU2.2/StructureDefinition-provider-parameters-multi-member-match-bundle-in.html) profile. The whole body is validated at once: if any `MemberBundle` does not conform, the request is rejected with `422` and no member is processed.

| Direction | Parameter | Type | Cardinality | Description |
|---|---|---|---|---|
| IN | `MemberBundle` | part group | 1..* | One per submitted member; contains `MemberPatient`, `CoverageToMatch` and `Consent`, each exactly once |
| IN | `MemberBundle.MemberPatient` | Patient | 1..1 | [HRex Patient Demographics](https://hl7.org/fhir/us/davinci-hrex/StructureDefinition/hrex-patient-demographics). The profile requires `name` with `family` and `given`, `birthDate`, and `gender` or the US Core `birthsex` extension. Matching also needs the `birthDate` to be a full date; `identifier` is optional (see [Matching behavior](#matching-behavior)) |
| IN | `MemberBundle.CoverageToMatch` | Coverage | 1..1 | [HRex Coverage](https://hl7.org/fhir/us/davinci-hrex/StructureDefinition/hrex-coverage). The profile requires `relationship`, and the member ID (`identifier` typed `v2-0203#MB`), `subscriberId`, or both. `payor[0].reference` resolves `managingEntity` |
| IN | `MemberBundle.Consent` | Consent | 1..1 | [Provider Treatment Relationship Consent](https://hl7.org/fhir/us/davinci-pdex/STU2.2/StructureDefinition-provider-treatment-relationship-consent.html). The profile requires `status` `active` or `entered-in-error`, `scope` `patient-privacy`, `patient`, `dateTime` and `performer`, and allows only `permit` in `provision.type`. The attestation is then checked before matching (see [Matching behavior](#matching-behavior)) |
| IN | `MemberBundle.CoverageToLink` | Coverage | 0..1 | Not part of the PDex 2.2.0 request profile. Accepted and ignored |
| OUT (kick-off) | — | — | — | `202 Accepted` with `Content-Location` header pointing at the status URL |

### Example

{% tabs %}
{% tab title="Request" %}
```http
POST /fhir/Group/$provider-member-match
Authorization: Bearer <access-token>
Content-Type: application/fhir+json
Prefer: respond-async

{
  "resourceType": "Parameters",
  "parameter": [
    {
      "name": "MemberBundle",
      "part": [
        {"name": "MemberPatient", "resource": {
          "resourceType": "Patient", "id": "test-member-001",
          "name": [{"family": "Johnson", "given": ["Robert"]}],
          "gender": "male", "birthDate": "1952-07-25"
        }},
        {"name": "CoverageToMatch", "resource": {
          "resourceType": "Coverage", "status": "active",
          "relationship": {"coding": [{"system": "http://terminology.hl7.org/CodeSystem/subscriber-relationship", "code": "self"}]},
          "identifier": [{"type": {"coding": [{"system": "http://terminology.hl7.org/CodeSystem/v2-0203", "code": "MB"}]}, "value": "MB-001"}],
          "beneficiary": {"reference": "Patient/test-member-001"},
          "payor": [{"reference": "Organization/test-payer-001"}]
        }},
        {"name": "Consent", "resource": {
          "resourceType": "Consent", "status": "active",
          "scope": {"coding": [{"system": "http://terminology.hl7.org/CodeSystem/consentscope", "code": "patient-privacy"}]},
          "category": [
            {"coding": [{"system": "http://terminology.hl7.org/CodeSystem/v3-ActCode", "code": "IDSCL"}]},
            {"coding": [{"system": "http://loinc.org", "code": "64292-6"}]}
          ],
          "patient": {"reference": "Patient/test-member-001"},
          "dateTime": "2026-01-15T10:00:00Z",
          "performer": [{"identifier": {"system": "http://hl7.org/fhir/sid/us-npi", "value": "1982947230"}, "display": "Test Provider"}],
          "provision": {"type": "permit", "period": {"start": "2026-01-01"}},
          "policyRule": {"coding": [{"system": "http://terminology.hl7.org/CodeSystem/v3-ActCode", "code": "OPTIN"}]}
        }}
      ]
    },
    {
      "name": "MemberBundle",
      "part": [
        {"name": "MemberPatient", "resource": {
          "resourceType": "Patient", "id": "test-member-002",
          "name": [{"family": "Williams", "given": ["Sarah"]}],
          "gender": "female", "birthDate": "1985-03-12"
        }},
        {"name": "CoverageToMatch", "resource": {
          "resourceType": "Coverage", "status": "active",
          "relationship": {"coding": [{"system": "http://terminology.hl7.org/CodeSystem/subscriber-relationship", "code": "self"}]},
          "subscriberId": "SUB-002",
          "beneficiary": {"reference": "Patient/test-member-002"},
          "payor": [{"reference": "Organization/test-payer-001"}]
        }},
        {"name": "Consent", "resource": {
          "resourceType": "Consent", "status": "active",
          "scope": {"coding": [{"system": "http://terminology.hl7.org/CodeSystem/consentscope", "code": "patient-privacy"}]},
          "category": [
            {"coding": [{"system": "http://terminology.hl7.org/CodeSystem/v3-ActCode", "code": "IDSCL"}]},
            {"coding": [{"system": "http://loinc.org", "code": "64292-6"}]}
          ],
          "patient": {"reference": "Patient/test-member-002"},
          "dateTime": "2026-01-15T10:00:00Z",
          "performer": [{"identifier": {"system": "http://hl7.org/fhir/sid/us-npi", "value": "1982947230"}, "display": "Test Provider"}],
          "provision": {"type": "permit", "period": {"start": "2026-01-01"}},
          "policyRule": {"coding": [{"system": "http://terminology.hl7.org/CodeSystem/v3-ActCode", "code": "OPTIN"}]}
        }}
      ]
    },
    {
      "name": "MemberBundle",
      "part": [
        {"name": "MemberPatient", "resource": {
          "resourceType": "Patient", "id": "test-member-unknown",
          "name": [{"family": "Unknown", "given": ["Nobody"]}],
          "gender": "male", "birthDate": "2000-01-01"
        }},
        {"name": "CoverageToMatch", "resource": {
          "resourceType": "Coverage", "status": "active",
          "relationship": {"coding": [{"system": "http://terminology.hl7.org/CodeSystem/subscriber-relationship", "code": "self"}]},
          "subscriberId": "SUB-999",
          "beneficiary": {"reference": "Patient/test-member-unknown"},
          "payor": [{"reference": "Organization/test-payer-001"}]
        }},
        {"name": "Consent", "resource": {
          "resourceType": "Consent", "status": "active",
          "scope": {"coding": [{"system": "http://terminology.hl7.org/CodeSystem/consentscope", "code": "patient-privacy"}]},
          "category": [
            {"coding": [{"system": "http://terminology.hl7.org/CodeSystem/v3-ActCode", "code": "IDSCL"}]},
            {"coding": [{"system": "http://loinc.org", "code": "64292-6"}]}
          ],
          "patient": {"reference": "Patient/test-member-unknown"},
          "dateTime": "2026-01-15T10:00:00Z",
          "performer": [{"identifier": {"system": "http://hl7.org/fhir/sid/us-npi", "value": "1982947230"}, "display": "Test Provider"}],
          "provision": {"type": "permit", "period": {"start": "2026-01-01"}},
          "policyRule": {"coding": [{"system": "http://terminology.hl7.org/CodeSystem/v3-ActCode", "code": "OPTIN"}]}
        }}
      ]
    }
  ]
}
```

Three submitted MemberBundles drive the three output buckets:

- **Johnson** → demographics and member ID `MB-001` match `Patient/test-member-001`; no opt-out → `MatchedMembers`
- **Williams** → demographics and `subscriberId` `SUB-002` match `Patient/test-member-002`; active opt-out `Consent/test-optout-member-002` → `ConsentConstrainedMembers`
- **Unknown** → no seeded Patient has these demographics and `subscriberId` → `NonMatchedMembers`

{% endtab %}
{% tab title="Response (accepted)" %}
```http
HTTP/1.1 202 Accepted
Content-Location: <base>/fhir/Group/$provider-member-match-status/<task-id>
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
{% tab title="Response (validation fail)" %}
```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/fhir+json
```

The body is the `OperationOutcome` returned by Aidbox `$validate` against the input profile. Each issue names the failing element in `expression`, for example `Parameters.parameter[0].part[1].resource.relationship` for a `CoverageToMatch` without `relationship`.
{% endtab %}
{% endtabs %}

## Status polling

### Endpoint

```
GET <base>/fhir/Group/$provider-member-match-status/<task-id>
```

`<task-id>` is the id at the end of the `Content-Location` from kick-off. Calls from a client other than the originating requester get `404` (cross-tenant guard).

### Parameters

Response shape depends on the underlying `Task` status:

| Task status | HTTP | Headers | Body |
|---|---|---|---|
| `requested` | 202 | `Retry-After: 5` | — |
| `in-progress` | 202 | `Retry-After: 5`, `X-Progress: Processing members` | — |
| `completed` | 200 | `Content-Type: application/json` | Bulk Data manifest |
| `failed` | 500 | — | `OperationOutcome` |
| `cancelled` / not found | 404 | — | `OperationOutcome` |

### Example

{% tabs %}
{% tab title="Request" %}
```http
GET /fhir/Group/$provider-member-match-status/<task-id>
```
{% endtab %}
{% tab title="Response (in progress)" %}
```http
HTTP/1.1 202 Accepted
Retry-After: 5
X-Progress: Processing members
```
{% endtab %}
{% tab title="Response (completed)" %}
```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "transactionTime": "2026-04-20T12:34:56Z",
  "request": "<base>/fhir/Group/$provider-member-match",
  "requiresAccessToken": true,
  "output": [
    {"type": "Parameters", "url": "<base>/output/<task-id>.ndjson"}
  ],
  "error": []
}
```
{% endtab %}
{% tab title="Response (failed)" %}
```http
HTTP/1.1 500 Internal Server Error
Content-Type: application/fhir+json

{
  "resourceType": "OperationOutcome",
  "issue": [{
    "severity": "error",
    "code": "exception",
    "diagnostics": "Internal error processing request"
  }]
}
```
{% endtab %}
{% endtabs %}

## Output download

### Endpoint

```
GET <base>/output/<task-id>.ndjson
```

URL comes from `output[0].url` in the manifest. Body is a single ndjson line — a `Parameters` resource conforming to the [`provider-parameters-multi-member-match-bundle-out`](https://hl7.org/fhir/us/davinci-pdex/STU2.2/StructureDefinition-provider-parameters-multi-member-match-bundle-out.html) profile, with each bucket as one inline `Group`. `MatchedMembers` is always present; `NonMatchedMembers` and `ConsentConstrainedMembers` are omitted when empty.

### Parameters

| Direction | Parameter | Type | Cardinality | Description |
|---|---|---|---|---|
| OUT | `MatchedMembers` | Group | 1..1 | [`pdex-provider-member-match`](https://hl7.org/fhir/us/davinci-pdex/STU2.2/StructureDefinition-pdex-provider-member-match.html); members matched, attestation valid, no opt-out. Returned with `quantity` `0` and no `member` when no member matched. Group id is the input to `$davinci-data-export`. |
| OUT | `NonMatchedMembers` | Group | 0..1 | [`pdex-provider-member-no-match`](https://hl7.org/fhir/us/davinci-pdex/STU2.2/StructureDefinition-pdex-provider-member-no-match.html); no match, ambiguous match, or failed attestation. Submitted Patients are carried in `Group.contained[]` (fragment refs `#submitted-1`, `#submitted-2`, …). |
| OUT | `ConsentConstrainedMembers` | Group | 0..1 | [`pdex-member-opt-out`](https://hl7.org/fhir/us/davinci-pdex/STU2.2/StructureDefinition-pdex-member-opt-out.html); matched member with an active opt-out `Consent`. |

### Example

{% tabs %}
{% tab title="Request" %}
```http
GET /output/<task-id>.ndjson
```
{% endtab %}
{% tab title="Response" %}
```http
HTTP/1.1 200 OK
Content-Type: application/fhir+ndjson
```

Body (single ndjson line, formatted for readability):

```json
{
  "resourceType": "Parameters",
  "meta": {"profile": ["http://hl7.org/fhir/us/davinci-pdex/StructureDefinition/provider-parameters-multi-member-match-bundle-out"]},
  "parameter": [
    {
      "name": "MatchedMembers",
      "resource": {
        "resourceType": "Group",
        "id": "<task-id>-matched",
        "meta": {"profile": ["http://hl7.org/fhir/us/davinci-pdex/StructureDefinition/pdex-provider-member-match"]},
        "active": true, "type": "person", "actual": true,
        "code": {"coding": [{"system": "http://hl7.org/fhir/us/davinci-pdex/CodeSystem/PdexMultiMemberMatchResultCS", "code": "match"}]},
        "identifier": [{"system": "http://hl7.org/fhir/sid/us-npi", "value": "1982947230"}],
        "managingEntity": {"identifier": {"system": "http://hl7.org/fhir/sid/us-npi", "value": "5555555555"}, "display": "Payer Organization"},
        "characteristic": [{
          "code": {"coding": [{"system": "http://hl7.org/fhir/us/davinci-pdex/CodeSystem/PdexMultiMemberMatchResultCS", "code": "match"}]},
          "valueReference": {"identifier": {"system": "http://hl7.org/fhir/sid/us-npi", "value": "1982947230"}, "display": "Provider Organization"},
          "exclude": false,
          "period": {"start": "2026-05-28", "end": "2026-06-27"}
        }],
        "quantity": 1,
        "member": [{"entity": {"reference": "Patient/test-member-001", "display": "Johnson, Robert"}, "inactive": false}]
      }
    },
    {
      "name": "NonMatchedMembers",
      "resource": {
        "resourceType": "Group",
        "id": "<task-id>-nomatch",
        "meta": {"profile": ["http://hl7.org/fhir/us/davinci-pdex/StructureDefinition/pdex-provider-member-no-match"]},
        "active": true, "type": "person", "actual": true,
        "code": {"coding": [{"system": "http://hl7.org/fhir/us/davinci-pdex/CodeSystem/PdexMultiMemberMatchResultCS", "code": "nomatch"}]},
        "managingEntity": {"identifier": {"system": "http://hl7.org/fhir/sid/us-npi", "value": "5555555555"}, "display": "Payer Organization"},
        "contained": [{"resourceType": "Patient", "id": "submitted-1", "name": [{"family": "Unknown", "given": ["Nobody"]}], "gender": "male", "birthDate": "2000-01-01"}],
        "characteristic": [{
          "code": {"coding": [{"system": "http://hl7.org/fhir/us/davinci-pdex/CodeSystem/PdexMultiMemberMatchResultCS", "code": "nomatch"}]},
          "valueBoolean": true,
          "exclude": false,
          "period": {"start": "2026-05-28", "end": "2026-06-27"}
        }],
        "quantity": 1,
        "member": [{
          "entity": {
            "reference": "#submitted-1",
            "extension": [{
              "url": "http://hl7.org/fhir/us/davinci-pdex/StructureDefinition/base-ext-match-parameters",
              "valueReference": {"reference": "#submitted-1"}
            }]
          },
          "inactive": false
        }]
      }
    },
    {
      "name": "ConsentConstrainedMembers",
      "resource": {
        "resourceType": "Group",
        "id": "<task-id>-consent",
        "meta": {"profile": ["http://hl7.org/fhir/us/davinci-pdex/StructureDefinition/pdex-member-opt-out"]},
        "active": true, "type": "person", "actual": true,
        "code": {"coding": [{"system": "http://hl7.org/fhir/us/davinci-pdex/CodeSystem/PdexMultiMemberMatchResultCS", "code": "consentconstraint", "display": "Consent Constraint"}]},
        "managingEntity": {"identifier": {"system": "http://hl7.org/fhir/sid/us-npi", "value": "5555555555"}, "display": "Payer Organization"},
        "characteristic": [{
          "code": {"coding": [{"system": "http://hl7.org/fhir/us/davinci-pdex/CodeSystem/PdexMultiMemberMatchResultCS", "code": "consentconstraint", "display": "Consent Constraint"}]},
          "valueCodeableConcept": {"coding": [{"system": "http://hl7.org/fhir/us/davinci-pdex/CodeSystem/opt-out-scope", "code": "provider-specific"}]},
          "exclude": false,
          "period": {"start": "2026-05-28", "end": "2026-06-27"}
        }],
        "quantity": 1,
        "member": [{"entity": {"reference": "Patient/test-member-002", "display": "Williams, Sarah"}, "inactive": false}]
      }
    }
  ]
}
```
{% endtab %}
{% tab title="Response (no member matched)" %}
`MatchedMembers` is still returned, with `quantity` `0` and no `member` element. `NonMatchedMembers` is as in the previous tab.

```json
{
  "name": "MatchedMembers",
  "resource": {
    "resourceType": "Group",
    "id": "<task-id>-matched",
    "meta": {"profile": ["http://hl7.org/fhir/us/davinci-pdex/StructureDefinition/pdex-provider-member-match"]},
    "active": true, "type": "person", "actual": true,
    "code": {"coding": [{"system": "http://hl7.org/fhir/us/davinci-pdex/CodeSystem/PdexMultiMemberMatchResultCS", "code": "match"}]},
    "identifier": [{"system": "http://hl7.org/fhir/sid/us-npi", "value": "1982947230"}],
    "managingEntity": {"identifier": {"system": "http://hl7.org/fhir/sid/us-npi", "value": "5555555555"}, "display": "Payer Organization"},
    "characteristic": [{
      "code": {"coding": [{"system": "http://hl7.org/fhir/us/davinci-pdex/CodeSystem/PdexMultiMemberMatchResultCS", "code": "match"}]},
      "valueReference": {"identifier": {"system": "http://hl7.org/fhir/sid/us-npi", "value": "1982947230"}, "display": "Provider Organization"},
      "exclude": false,
      "period": {"start": "2026-05-28", "end": "2026-06-27"}
    }],
    "quantity": 0
  }
}
```
{% endtab %}
{% endtabs %}

All three Groups carry `managingEntity`. Its `identifier` is the payer's, read from the Organization that the first member's `Coverage.payor[0]` references: the identifier in the caller's identifier system (the payer's NPI for a caller registered by NPI), or the Organization's first identifier when none is in that system. When the Organization cannot be read or has no identifier, `managingEntity` carries only `display`. `characteristic[].period` is a 30-day validity window — `start = today`, `end = today + 30 days`.

A contained submitted Patient is the `MemberPatient` as submitted, with its id replaced by `submitted-N` and `meta.versionId`, `meta.lastUpdated`, and `meta.security` removed, as FHIR requires for contained resources.

## Cancellation

### Endpoint

```
DELETE <base>/fhir/Group/$provider-member-match-cancel/<task-id>
```

A custom URL is used (rather than `DELETE` on the status URL) because Aidbox operation dispatch is keyed on method + URL. Cross-tenant calls return `404`.

### Parameters

Behaviour depends on the current `Task` status:

| Task status | Action | Response |
|---|---|---|
| `requested` / `in-progress` | Set `Task.status = "cancelled"`. The background worker stops at its next checkpoint (per-member loop + pre-persist) without writing Groups or the Binary. | `202 Accepted` |
| `completed` / `failed` / `cancelled` | Delete the `Task` and every resource referenced from `Task.output` (Groups, Binary). | `202 Accepted` |
| not found | — | `404` with `OperationOutcome` |

### Example

{% tabs %}
{% tab title="Request" %}
```http
DELETE /fhir/Group/$provider-member-match-cancel/<task-id>
```
{% endtab %}
{% tab title="Response" %}
```http
HTTP/1.1 202 Accepted
```
{% endtab %}
{% endtabs %}

## Matching behavior

Validation covers the whole request: a `MemberBundle` that does not conform to the input profile fails the request with `422` (see [Parameters](#parameters)). After validation, each submitted member is evaluated independently and lands in exactly one bucket. From here on, a member's failure never fails the batch — the member is routed to `NonMatchedMembers`.

**Treatment attestation.** The interop app checks the `Consent` part before the member match. A member whose attestation fails any check goes to `NonMatchedMembers` without a Patient search, and the output does not say which check failed. The interop app logs it as `match-async/member-reason`. The attestation must:

- have `status` = `active`. The profile also allows `entered-in-error`, which fails this check; any other status fails validation with `422`
- not be a deny. The profile allows only `permit` in `provision.type`, so a `deny` fails validation with `422`. A missing `provision` or `provision.type` passes, since the profile makes both optional
- be in force now when `provision.period` is present:
  - from `start`, or from any time when `start` is absent. A `start` without a time, such as `2026` or `2026-06`, counts from its first day
  - through `end`, or forever when `end` is absent. An `end` without a time covers its whole day, month or year
  - a bound that cannot be read fails
- name the submitted `MemberPatient` in `Consent.patient`, as `Patient/<MemberPatient.id>` or by an `identifier` equal to one of `MemberPatient.identifier` on `system` and `value`
- carry the caller's `hl7-b2b` `organization_id` as a `performer[].identifier` or `organization[].identifier`, equal on `system` and `value`

**Member match.** Deterministic: the payer Patient must match the submitted demographics **and** be the beneficiary of a Coverage with the submitted member ID or `subscriberId`. Demographics alone never match, following the HRex rule that a deterministic match requires the member ID or subscriber ID at a minimum. [`$bulk-member-match`](bulk-member-match.md#matching-behavior) uses the same algorithm.

Demographics, from the submitted `MemberPatient`:

| Field | Required | Search |
|---|---|---|
| `name[0].family` | Yes | `family:eq`: the whole value, ignoring case and accents. `johnson` finds `Johnson` and `Jose` finds `José`, but `John` does not find `Johnson` |
| `name[0].given[0]` | Yes | `given:eq`, same rules; matches any `given` of the payer Patient |
| `birthDate` | Yes, full `YYYY-MM-DD` | `birthdate`. A partial date (`1952`, `1952-07`) is not searched |
| `gender` | At least one of `gender` and `birthsex` | `gender` |
| US Core `birthsex` extension | At least one of `gender` and `birthsex` | `birthsex` (the `Patient-birthsex` SearchParameter from the Payerbox init bundle) |

If both `gender` and `birthsex` are provided, at least one must match. If only one is provided, it must match. A request with neither fails validation.

Coverage IDs, from the submitted `CoverageToMatch`. At least one is required:

| ID | Search |
|---|---|
| Member ID: `Coverage.identifier` with `type` `http://terminology.hl7.org/CodeSystem/v2-0203#MB` | `_has:Coverage:beneficiary:identifier:of-type=http://terminology.hl7.org/CodeSystem/v2-0203\|MB\|<value>`. `Identifier.system` is ignored |
| `Coverage.subscriberId` | `_has:Coverage:beneficiary:subscriber-id=<subscriberId>` |

Each search removes candidates with conflicting `Patient.identifier` values (see below) before counting candidates or moving to the next step:

1. `birthDate` is not a full date (`1952`, `1952-07`): no search, the member goes to `NonMatchedMembers`. A missing `family`, `given` or `birthDate`, or a Coverage with neither ID, does not get this far: the request fails validation.
2. Member ID submitted: search by demographics plus member ID. Exactly one candidate is the match.
3. Member ID found nobody, or was not submitted: search by demographics plus `subscriberId`, if submitted. Member ID found several candidates and `subscriberId` was submitted: keep the candidates the `subscriberId` search also found, or all of them if it found none of them.
4. Several candidates left: keep those carrying a submitted `Patient.identifier` (`system` and `value`, or `value` alone when `system` is absent).
5. Exactly one candidate left: match. Otherwise the member goes to `NonMatchedMembers`.

`Patient.identifier` never makes a match on its own. It only narrows candidates and can drop one: a candidate that has identifiers in a submitted `system`, none of them with the submitted value, is dropped, even when it is the only candidate. Systems the payer Patient does not carry are ignored, so a provider MRN the payer does not store never blocks a match. Blank values count as absent.

Every search reads all result pages. A search that exceeds the page cap (50 pages) or fails gives no match, and the member goes to `NonMatchedMembers`.

**Opt-out check.** After a successful match, the interop app searches the matched Patient's Consents. PDex 2.1.0 requires only the `IDSCL` category on a provider consent, and the PDex 2.2.0 draft adds the `provider-access` code from the `pdex-consent-api-purpose` CodeSystem, so the search accepts either:

```http
GET /fhir/Consent
  ?patient=<matched-patient-id>
  &status=active
  &category=http://terminology.hl7.org/CodeSystem/v3-ActCode|IDSCL,http://hl7.org/fhir/us/davinci-pdex/CodeSystem/pdex-consent-api-purpose|provider-access
  &provision-type=deny
```

`IDSCL` marks any disclosure consent, so a result whose `pdex-consent-api-purpose` codes name only other APIs (for example `payer-to-payer`) is ignored: a Payer-to-Payer decision does not constrain Provider Access. The search cannot express dates, so each result is then checked against its `provision.period`: a deny counts from `start`, forever when `end` is absent, and through the whole day, month or year `end` names when it has no time; a deny with no period counts. A deny that has ended, or whose `start` is still ahead, does not constrain. Any `Consent` that passes both checks constrains the member to `ConsentConstrainedMembers`. Revocations (`provision.type = "permit"`) do not surface in the query and therefore do not block. If the opt-out query itself fails (non-2xx), the member fails safe to `ConsentConstrainedMembers`.

## Group lifecycle

Each output Group carries a 30-day validity window in `Group.characteristic[0].period`. A background job inside the interop app runs hourly:

1. `MatchedMembers` and `NonMatchedMembers` Groups whose `period.end` is in the past and whose `active = true` are flipped to `active = false`. A `ConsentConstrainedMembers` Group stays `active = true`, the value its profile fixes.
2. Groups whose `period.end` is more than 90 days in the past are hard-deleted along with the Task and Binary they belong to: `MatchedMembers` and `NonMatchedMembers` Groups with `active = false`, and every `ConsentConstrainedMembers` Group.

The scan filters on `_profile`: the three profiles above, plus `pdex-treatment-relationship` and `pdex-member-no-match-group`, which earlier versions put on `MatchedMembers` and `NonMatchedMembers`. Non-PDex Groups in the same Aidbox instance are left alone.

## Errors

| Status | Where | Cause |
|---|---|---|
| 400 | Kick-off | `Prefer: respond-async` header missing |
| 404 | Status / cancel / output | Unknown `<task-id>`, status `cancelled`, or caller is not the originating requester |
| 422 | Kick-off | Input `Parameters` failed `$validate` against the input profile: no `MemberBundle`, or a `MemberBundle` whose `MemberPatient`, `CoverageToMatch` or `Consent` is missing or does not conform |
| 500 | Status | Background processing failed; generic `OperationOutcome` returned (real cause in interop-app logs) |
| 500 | Kick-off / status / cancel | Upstream Aidbox read or write failed transiently |

A member that passes validation and then fails the attestation or the match routes to `NonMatchedMembers` and does not fail the batch. The interop app logs the reason for each one as `match-async/member-reason` with the task id, for example `Invalid treatment attestation: caller` or `No member match found`. An exception while evaluating a member is also logged as `evaluate-member/error`.

## Current limitations

- **Empty `MatchedMembers` and its profile.** The PDex 2.2.0 OperationDefinition makes `MatchedMembers` 1..1 and expects it even with no members, while the published `pdex-provider-member-match` profile requires at least one `Group.member`. Payerbox follows the OperationDefinition and loads the profile with `Group.member` 0..*. A validator that uses the published profile reports an empty `MatchedMembers` Group as invalid.
- **One `Parameters` file.** The result is a single ndjson `Parameters` resource. The separate per-Group ndjson files PDex 2.2.0 describes are not produced.
- **`ConsentConstrainedMembers` is always returned when it has members.** PDex lets a payer fold opted-out members into `NonMatchedMembers` where revealing the opt-out is a privacy concern; Payerbox has no setting for that.

After a `MatchedMembers` Group is returned, the provider uses its id with [`$davinci-data-export`](davinci-data-export.md) to pull the matched patients' clinical data. Architectural context lives in the [Provider Access API](../../interop-apis/provider-access.md) pillar.
