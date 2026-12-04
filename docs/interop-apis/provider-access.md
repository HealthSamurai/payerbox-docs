---
description: Da Vinci PDex Provider Access API — backend-services auth, member matching, and bulk clinical data export for in-network treating providers under CMS-0057-F.
---

# Provider Access API

![Provider Access flow: an in-network provider with an attested treatment relationship calls $provider-member-match and receives data via $davinci-data-export, asynchronously (202 plus polling). Members submit their opt-out choice through the Member portal, and the FHIR platform applies the opt-out filter on read. Health plan data sources feed Payerbox.](../../assets/interop-apis/provider-access-flow-v2.svg)

The [Da Vinci PDex Provider Access API](https://build.fhir.org/ig/HL7/davinci-epdx/provider-access-api-v2.html) lets an in-network provider with a treatment relationship to a payer's member pull that member's clinical, claims, encounter, and prior-authorization data in bulk. Established by [CMS-0057-F](../compliance/cms-0057.md), effective January 1, 2027.

## What Payerbox covers

- PDex Implementation Guide preconfigured.
- `$provider-member-match` and `$davinci-data-export` operations available on the Interop bundle.
- Exports from the payer's attribution roster when the payer keeps one as `Group` resources in Payerbox. Payerbox does not build or sync the roster.
- Member opt-out filtering applied before any Provider Access response.
- Audit logging per provider request, scoped to the requesting provider.

## Caller and auth

| Property | Value |
|---|---|
| Caller | In-network provider system (EHR, care-coordination platform) |
| Authentication | SMART Backend Services (asymmetric JWT) per PDex's SHOULD-level recommendation for CMS-0057-F conformance. OAuth 2.0 Client Credentials (`client_id` + `client_secret`) is supported as a simpler alternative for sandboxes and trusted internal services. |
| Token endpoint | `<base>/auth/token` |
| Scope | `system/<type>.read` for each exported type: US Core 6.1.0 plus ExplanationOfBenefit. `system/*.read` does not grant ExplanationOfBenefit, so it exports no claims. See [Provider Access and Payer-to-Payer scopes](../api-reference/authentication.md#provider-access-and-payer-to-payer-scopes). |
| Caller identity | UDAP HL7 B2B `organization_id` claim in the access token, from the `client-hl7B2b` extension on the caller's `Client`. See [Authentication](../api-reference/authentication.md#hl7-b2b-authorization-extension-udap). |

See [API Reference / Authentication](../api-reference/authentication.md).

## Two paths to the data

PDex keeps two patterns for delivering Provider Access data. For **CMS-0057-F conformance the IG recommends v2** (Attestation). v1 is retained primarily for value-based-care attribution workflows.

### v1 — Payer-attributed Group export

The payer maintains an attribution roster mapping each in-network provider to the members the payer considers attributed to that provider, as one `Group` per provider. The payer creates and updates these Groups through the FHIR API; Payerbox does not build or sync the roster. Each Group must carry the [`pdex-provider-group`](https://build.fhir.org/ig/HL7/davinci-epdx/StructureDefinition-pdex-provider-group.html) profile in `meta.profile`, otherwise the export is rejected with `422`.

Each Group must also name its provider in `Group.identifier`: the profile has an `npi` slice (system `http://hl7.org/fhir/sid/us-npi`) and a `tin` slice (system `urn:oid:2.16.840.1.113883.4.4`) for this. Payerbox exports a Group only to a client whose [`organization_id` claim](../api-reference/authentication.md#hl7-b2b-authorization-extension-udap) equals one of these identifiers, on both system and value, and answers `403` otherwise. The claim carries a single identifier, so a client registered by NPI cannot export a Group that carries only the TIN; put both on the Group when providers may register by either.

The provider calls `$davinci-data-export` against its Group:

```
POST <base>/fhir/Group/<group-id>/$davinci-data-export
Prefer: respond-async
```

No per-call match step — the roster is the gating mechanism, augmented by the member opt-out list.

### v2 — Provider-attested member match

The provider asserts the treatment relationship at request time, the payer matches the provider's patient list against enrolled members, and the provider then exports the matched Group.

1. **Match members.** Submit a batch of patient demographics, coverage references, and a treatment-relationship attestation to `$provider-member-match`:

   ```
   POST <base>/fhir/Group/$provider-member-match
   Prefer: respond-async
   ```

   The payer returns one to three Group resources in the response:
   - `MatchedMembers` — members successfully matched and whose treatment attestation has been verified. Always returned, with no members when nobody matched
   - `NonMatchedMembers` — members the payer could not match, or whose attestation could not be verified
   - `ConsentConstrainedMembers` — matched members who have opted out of provider data sharing (the payer may suppress this group for privacy)

2. **Export data.** Use the `MatchedMembers` Group id with `$davinci-data-export`:

   ```
   POST <base>/fhir/Group/<matched-members-group-id>/$davinci-data-export
   Prefer: respond-async
   ```

   The async pattern follows FHIR Bulk Data semantics: poll `Content-Location`, retrieve NDJSON manifests when complete.

Both `$provider-member-match` and `$davinci-data-export` are **always asynchronous** — kick-off returns `202 Accepted` with a `Content-Location` header; the client polls until the result is ready.

`$davinci-data-export` is defined in the [Da Vinci ATR IG](http://hl7.org/fhir/us/davinci-atr/) and **referenced** by PDex; it is a profiled extension of FHIR Bulk Data Export and is the only bulk entry point for Provider Access.

## Consent model

CMS-0057-F prescribes **opt-out** for Provider Access. Default is share-on; a member who opts out is removed from the data response for all in-network providers — PDex 2.1.0 frames the opt-out as all-or-nothing, not per-provider. The member can opt out and reverse the choice at any time.

Opt-out is captured by the payer and surfaced to Payerbox so the API filters out opted-out members before responding, regardless of whether v1 or v2 is used. Members can record it themselves on the member portal's [Data sharing page](../fhir-app-portal/member-portal/consent-panel.md), or the payer delivers it in the [member consent feed](../data-integration/consent/README.md).

## Data scope

Same data set Provider Access shares with Patient Access, **excluding provider remittances and enrollee cost-sharing**.

| Data class | FHIR resources | IG |
|---|---|---|
| USCDI clinical | Patient, Condition, Observation, MedicationRequest, ... | US Core (PDex 2.1.0 accepts 3.1.1 or 6.1; pick the version your USCDI obligation requires) |
| Claims and encounters (no remittance, no cost-sharing) | ExplanationOfBenefit (CARIN BB Non-Financial Basis profiles), Coverage | PDex 2.1.0 |
| Prior authorization request and decision (drug PA excluded) | ExplanationOfBenefit (`use=preauthorization`) | PDex |

Service date floor: **January 1, 2016**.

{% hint style="info" %}
Money fields are stripped from `ExplanationOfBenefit` and `Coverage` at the field level, and drug claims / drug PAs are dropped whole. Filtered resources carry Aidbox's `SUBSETTED` tag rather than being re-tagged to the CARIN BB Non-Financial Basis profiles. See [`$davinci-data-export`](../api-reference/operations/davinci-data-export.md#server-applied-filters).
{% endhint %}

## Operations

### `$provider-member-match`

v2 only. The provider submits one or more `MemberBundle` parameters, each carrying a `MemberPatient` (demographics), `CoverageToMatch`, and a `Consent` that attests the treatment relationship ([Provider Treatment Relationship Consent](https://hl7.org/fhir/us/davinci-pdex/STU2.2/StructureDefinition-provider-treatment-relationship-consent.html)). The request is validated against the PDex 2.2.0 request profile first, and a request in which any member does not conform is rejected whole with `422`. The interop app then checks each attestation before matching. It must be active and in force, must name the `MemberPatient`, and must carry the caller's organization identifier in `performer` or `organization`. A member whose attestation fails goes to `NonMatchedMembers`. The full rules are in [Matching behavior](../api-reference/operations/provider-member-match.md#matching-behavior). The kick-off returns `202 Accepted` with a `Content-Location`; when polled, the manifest points at an ndjson `Parameters` resource holding one to three inline `Group` resources (`MatchedMembers`, always present, and `NonMatchedMembers` and `ConsentConstrainedMembers` when they have members).

{% tabs %}
{% tab title="Request" %}
```http
POST <base>/fhir/Group/$provider-member-match
Authorization: Bearer <access-token>
Content-Type: application/fhir+json
Prefer: respond-async

{
  "resourceType": "Parameters",
  "parameter": [{
    "name": "MemberBundle", "part": [
      {"name": "MemberPatient", "resource": {
        "resourceType": "Patient", "id": "patient-1",
        "name": [{"family": "Smith", "given": ["John"]}], "gender": "male", "birthDate": "1970-05-15"
      }},
      {"name": "CoverageToMatch", "resource": {
        "resourceType": "Coverage", "status": "active", "subscriberId": "SUB-001",
        "relationship": {"coding": [{"system": "http://terminology.hl7.org/CodeSystem/subscriber-relationship", "code": "self"}]},
        "beneficiary": {"reference": "Patient/patient-1"}, "payor": [{"reference": "Organization/payer-org-1"}]
      }},
      {"name": "Consent", "resource": {
        "resourceType": "Consent", "status": "active",
        "scope": {"coding": [{"system": "http://terminology.hl7.org/CodeSystem/consentscope", "code": "patient-privacy"}]},
        "category": [{"coding": [{"system": "http://terminology.hl7.org/CodeSystem/v3-ActCode", "code": "IDSCL"}]}],
        "patient": {"reference": "Patient/patient-1"}, "dateTime": "2026-01-15T10:00:00Z",
        "performer": [{"identifier": {"system": "http://hl7.org/fhir/sid/us-npi", "value": "1234567893"}, "display": "Attending practitioner"}],
        "organization": [{"identifier": {"system": "http://hl7.org/fhir/sid/us-npi", "value": "0123456789"}, "display": "Requesting provider"}],
        "provision": {"type": "permit", "period": {"start": "2026-01-01"}},
        "policyRule": {"coding": [{"system": "http://terminology.hl7.org/CodeSystem/v3-ActCode", "code": "OPTIN"}]}
      }}
    ]
  }]
}
```
{% endtab %}

{% tab title="Response" %}
```http
HTTP/1.1 202 Accepted
Content-Location: <base>/fhir/Group/$provider-member-match-status/<task-id>
```

Poll the status URL until `200 OK`; the manifest's `output[0].url` points at the ndjson `Parameters` body with the inline `Group` resources.
{% endtab %}
{% endtabs %}

Full parameter table, status / output / cancel endpoints, and all response variants: [`$provider-member-match` reference](../api-reference/operations/provider-member-match.md).

### `$davinci-data-export`

v1 and v2. Async bulk export against a Group of attributed (v1) or matched (v2) members. Defined in the [Da Vinci ATR IG](http://hl7.org/fhir/us/davinci-atr/) and referenced by PDex.

{% tabs %}
{% tab title="Request" %}
```http
POST <base>/fhir/Group/<group-id>/$davinci-data-export
Authorization: Bearer <access-token>
Content-Type: application/fhir+json
Prefer: respond-async

{
  "resourceType": "Parameters",
  "parameter": [
    {"name": "exportType", "valueCanonical": "hl7.fhir.us.davinci-pdex#provider-download"},
    {"name": "_type",      "valueString":    "Patient,Coverage,ExplanationOfBenefit"}
  ]
}
```
{% endtab %}

{% tab title="Response" %}
```http
HTTP/1.1 202 Accepted
Content-Location: <base>/fhir/$export-status/<job-id>
```

Poll the `Content-Location` URL. When complete, it returns a manifest whose `output[].url` entries are pre-signed ndjson URLs grouped by resource type.
{% endtab %}
{% endtabs %}

Full parameter table (`exportType` allowed values, `_since`, `_until`, `_type`, `_typeFilter`, `_outputFormat`, `patient`), poll / output / cancel endpoints, and error responses: [`$davinci-data-export` reference](../api-reference/operations/davinci-data-export.md).
