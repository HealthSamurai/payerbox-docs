# Payer-to-Payer

![Payer-to-Payer in two roles. Role 1: Payerbox as the responding plan — another payer calls $bulk-member-match and receives the member's history via $davinci-data-export, with consent validated and ExplanationOfBenefit floored to a five-year window. Role 2: Payerbox as the requesting plan — its P2P client asks a prior payer for an arriving member's history and loads it. CMS-0057-F requires the plan in both roles.](../../assets/interop-apis/payer-to-payer-flow-v3.svg)

The Payer-to-Payer API lets a receiving payer (new plan) pull a member's clinical, claims, encounter, and prior-authorization history from a previous payer when the member changes coverage. Established by CMS-0057-F, effective January 1, 2027. Replaces the suspended 9115 P2P provision.

## Payerbox as the responding plan (server)

### What Payerbox covers

- Asynchronous FHIR `$bulk-member-match` with the matched member's submitted `Consent` persisted on the responding side.
- Five-year member history on demand: clinical, claims, encounters.
- FHIR `Consent` resources with full audit trail of opt-in capture and revocation.

### Caller and auth

| Property | Value |
|---|---|
| Caller | Receiving payer (the new plan) |
| Authentication | SMART Backend Services Authorization (asymmetric JWT, system-level scope) |
| Caller identity | UDAP HL7 B2B `organization_id` claim in the access token, from the `client-hl7B2b` extension on the caller's `Client` |
| Token endpoint | `<base>/auth/token` on the responding payer's deployment |

The two payers exchange JWKS endpoints out-of-band (or pre-shared keys) at onboarding time. The caller's `organization_id` claim gates the opt-in export and is matched against the submitted `Consent` recipient (`provision.actor[role=IRCP]`).

See [API Reference / Authentication](../api-reference/authentication.md#hl7-b2b-authorization-extension-udap).

### Consent

CMS-0057-F prescribes **opt-in** for Payer-to-Payer. The receiving payer collects the member's opt-in during enrollment and stores the consent record. On `$bulk-member-match`, the receiving payer asserts the consent in the request payload. The responding payer validates the consent assertion before returning data.

Members can withdraw consent. Withdrawal is captured by the receiving payer and stops further requests.

Members can give or withdraw the opt-in, naming their previous or concurrent plans, on the member portal's [Data sharing page](../fhir-app-portal/member-portal/consent-panel.md); it can also arrive in the [member consent feed](../data-integration/consent/README.md).

### Data scope

Five-year window of date-of-service, excluding remittances, cost-sharing, drug prior authorizations, and denied prior authorizations. See [Compliance / CMS-0057](../compliance/cms-0057.md) for the CFR anchor and full data-window rules.

| Data class | FHIR resources | IG |
|---|---|---|
| USCDI v3 clinical | Patient, Condition, Observation, MedicationRequest, etc. | US Core 6.1.0 |
| Claims and encounters (no remittance, no cost-sharing) | ExplanationOfBenefit (CARIN BB Non-Financial Basis profiles), Coverage | PDex 2.1.0 |
| Prior authorization request and decision (excluding drug PAs and denied PAs) | ExplanationOfBenefit (`use=preauthorization`) | PDex 2.1.0 |

{% hint style="info" %}
The export enforces most of this scope server-side: `ExplanationOfBenefit` is floored to a 5-year `service-date` window, drug claims and drug PAs are dropped, and remittance / cost-sharing money fields are stripped from `ExplanationOfBenefit` and `Coverage`. Two gaps remain: denied prior authorizations are not yet filtered, and filtered resources carry Aidbox's `SUBSETTED` tag rather than the CARIN BB Non-Financial Basis profiles. Non-EOB clinical resources are date-bounded only if you pass `_since`. See [`$davinci-data-export`](../api-reference/operations/davinci-data-export.md#server-applied-filters).
{% endhint %}

### Test dataset

Operation examples below reference the same dataset as the reference pages: two payers, two providers, two members with coverage, and one opt-out `Consent`. Load it from [`$bulk-member-match` / Test dataset](../api-reference/operations/bulk-member-match.md#test-dataset).

### Operations

#### `$bulk-member-match`

The receiving payer submits one or more `MemberBundle` parameters — each carrying a `MemberPatient` (demographics), `CoverageToMatch`, and an opt-in HRex `Consent` whose `provision.actor[role=IRCP]` recipient identifies the receiving payer. The operation is **always asynchronous** — the kick-off returns `202 Accepted` with `Content-Location`; when polled, the manifest points at an ndjson `Parameters` resource holding up to three inline `Group` resources.

The example below uses `test-member-001` (Johnson, Robert) from the [Test dataset](#test-dataset), submitted by `test-payer-client`. Get a token at `<base>/auth/token` first; the issued JWT carries the caller's `hl7-b2b` claim:

```http
POST <base>/fhir/Group/$bulk-member-match
Authorization: Bearer <access-token>
Prefer: respond-async
Content-Type: application/fhir+json

{
  "resourceType": "Parameters",
  "parameter": [{
    "name": "MemberBundle",
    "part": [
      {"name": "MemberPatient", "resource": {
        "resourceType": "Patient",
        "name": [{"family": "Johnson", "given": ["Robert"]}],
        "gender": "male", "birthDate": "1952-07-25"
      }},
      {"name": "CoverageToMatch", "resource": {
        "resourceType": "Coverage", "status": "active",
        "subscriberId": "SUB-001",
        "beneficiary": {"reference": "Patient/test-member-001"},
        "payor": [{"reference": "Organization/test-payer-001"}]
      }},
      {"name": "Consent", "resource": {
        "resourceType": "Consent", "status": "active",
        "scope": {"coding": [{"system": "http://terminology.hl7.org/CodeSystem/consentscope", "code": "patient-privacy"}]},
        "category": [{"coding": [{"system": "http://terminology.hl7.org/CodeSystem/v3-ActCode", "code": "IDSCL"}]}],
        "patient": {"reference": "Patient/test-member-001"},
        "dateTime": "2026-04-01T08:00:00Z",
        "policy": [{"uri": "http://hl7.org/fhir/us/davinci-hrex/StructureDefinition-hrex-consent.html#sensitive"}],
        "provision": {
          "type": "permit",
          "period": {"start": "2026-01-01T00:00:00Z", "end": "2027-01-01T00:00:00Z"},
          "actor": [{
            "role": {"coding": [{"system": "http://terminology.hl7.org/CodeSystem/v3-ParticipationType", "code": "IRCP"}]},
            "reference": {"reference": "Organization/test-payer-001"}
          }]
        }
      }}
    ]
  }]
}
```

Three buckets in the response:

| Group | Profile | Contents |
|---|---|---|
| `MatchedMembers` | [`pdex-member-match-group`](https://build.fhir.org/ig/HL7/davinci-epdx/StructureDefinition-pdex-member-match-group.html) | Members matched, consent valid; submitted `Consent` is persisted by the responding payer |
| `NonMatchedMembers` | [`pdex-member-no-match-group`](https://build.fhir.org/ig/HL7/davinci-epdx/StructureDefinition-pdex-member-no-match-group.html) | No match found |
| `ConsentConstrainedMembers` | [`pdex-member-no-match-group`](https://build.fhir.org/ig/HL7/davinci-epdx/StructureDefinition-pdex-member-no-match-group.html) (code `consentconstraint`) | Matched member whose Consent was rejected or could not be persisted. [Matching behavior](../api-reference/operations/bulk-member-match.md#matching-behavior) lists the causes |

`$bulk-member-match` rejects non-admin callers whose access token lacks the hl7-b2b `organization_id` claim with `403`.

See [API Reference / Operations / $bulk-member-match](../api-reference/operations/bulk-member-match.md).

#### `$davinci-data-export` with `payertopayer` exportType

The receiving payer triggers export on the MatchedMembers group:

```http
POST <base>/fhir/Group/<matched-group-id>/$davinci-data-export
Authorization: Bearer <access-token>
Content-Type: application/fhir+json
Prefer: respond-async

{
  "resourceType": "Parameters",
  "parameter": [
    {"name": "exportType", "valueCanonical": "hl7.fhir.us.davinci-pdex#payertopayer"}
  ]
}
```

Response: `202 Accepted` with `Content-Location`. On completion, the Aidbox `$export-status` manifest carries pre-signed ndjson URLs grouped by resource type.

See [API Reference / Operations / $davinci-data-export](../api-reference/operations/davinci-data-export.md).

## Payerbox as the requesting plan (client)

{% hint style="info" %}
The P2P client requires additional configuration. [Contact us](https://www.health-samurai.io/docs/aidbox/overview/contact-us#where-can-i-ask-questions-or-get-help) if you need the P2P client.
{% endhint %}

Payerbox retrieves a member's history from previous plans and from plans that cover the member at the same time (concurrent plans). It handles the exchange with each configured plan and imports the received data into your FHIR server.

### Consent and eligibility

An exchange requires current coverage with your plan and valid consent for the responding plan to share the member's data with you. Consent can come from the [member portal](../fhir-app-portal/member-portal/consent-panel.md), the [member consent feed](../data-integration/consent/README.md), or another integration. Matching also requires the member's demographics and coverage details at the responding plan.

The latest applicable consent decision governs each member's exchange with a plan. A newer refusal overrides earlier permission. Consent is checked before matching and before export. Withdrawal prevents new requests but does not delete data already received.

When consent names several plans, each receives a copy identifying only itself and your plan as the payer participants. The original consent is unchanged. Renewing or updating consent alone does not repeat an earlier retrieval.

### Member matching and data retrieval

Payerbox periodically identifies eligible members and batches requests by responding plan. It authenticates with the plan and performs two operations:

| Operation | Information sent | Result |
|---|---|---|
| [`$bulk-member-match`](../api-reference/operations/bulk-member-match.md) | Member demographics and identifiers (without identifiers assigned by other exchange plans), coverage at that plan, current coverage with your plan, and consent. | Matched, not matched, and consent-constrained members. Only matched members go on to export. |
| [`$davinci-data-export`](../api-reference/operations/davinci-data-export.md) | The matched group, members whose consent still permits the exchange, and the payer-to-payer export purpose. Update requests ask for data since the export time of the last full response (`complete`, `partial`, or `archived`); for a batch, the earliest of its members. | Exported file links and any export issues. |

Payerbox monitors both asynchronous operations and downloads the available files. Initial requests ask for available history; scheduled updates request new or changed records. The responding plan applies its consent and export rules.

### Data storage and import

Downloaded files are retained unchanged in your storage. Payerbox imports the data into your FHIR server, links it to the existing member record, and records its source and provenance. 

A FHIR `Task` records the outcome for each member included in an export: complete import, partial import with rejected records, incomplete response with errors or missing files, or files archived without import. If the import stops before loading, for example when the export is too large, the `Task` stays `received`. Accepted records remain available when others fail. Unmatched members are counted in the matching results of their batch and have no export outcome.

### Exchange monitoring and follow-up

The P2P exchange page shows progress, matching results and errors requiring attention. Temporary request failures are retried automatically, by default three times, 10 minutes apart. Operators can use **Retry** to repeat failed processing or **Request again** to initiate a new retrieval of the member's history.

Further requests follow these rules:

| Situation | Payerbox behavior |
|---|---|
| Previous plan | One follow-up, by default 60 days after the first answer. |
| Concurrent plan | A repeat request every 90 days while both plans cover the member. |
| Incomplete response | By default, another retrieval after 7 days, up to three consecutive retries. |
| Changed member matching information | A new history request when demographics or the member ID at that plan change. |
| Operator request | A new history request on the next planning pass. |

A request that still fails after the automatic retries is not planned again; an operator uses **Retry**. A member the previous plan did not find is not requested again automatically; a concurrent plan is asked again for the full history after 90 days. Each newly planned exchange requires current coverage and consent.
