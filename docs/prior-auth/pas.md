# PAS

The Payerbox PAS API enables direct submission of prior authorization requests from EHR/UM systems using FHIR. Built on the [HL7 Da Vinci Prior Authorization Support Implementation Guide](https://hl7.org/fhir/us/davinci-pas/STU2.1/).

When combined with [CRD](crd.md) and [DTR](dtr/README.md), PAS ensures authorizations are submitted when necessary with all required information for initial decision-making.

Payerbox implements Da Vinci PAS STU 2.1.0. See [Compliance / CMS-0057](../compliance/cms-0057.md) for the regulatory context.

## What Payerbox covers

- **The three PAS operations** — `Claim/$submit`, `Claim/$inquire` and `$submit-attachment`, exposed as FHIR operations with SMART Backend Services authorization.
- **Profile validation before anything is stored** — submissions are checked against the Da Vinci PAS profiles, strictly by default, with a lenient mode for onboarding environments.
- **The full request lifecycle** — initial submissions, updates and cancellations, each with the 2.1.0 rules about what a change may do to an existing authorization.
- **Forwarding to the payer's UM system** — asynchronous delivery with retries and reconciliation, through a conformant PAS delegate or the GuidingCare connector.
- **Decisions delivered both ways** — pulled with `Claim/$inquire`, or pushed to a subscriber as the decision is recorded.
- **Metrics out of the box** — the PAS IG's suggested metrics, computed from the stored FHIR data.

## Lifecycle

PAS supports three operations forming a typical flow:

1. **[Claim/$submit](../api-reference/operations/claim-submit.md)** — Submit a prior authorization request as a FHIR Bundle. Payerbox returns a `ClaimResponse` with `outcome = "queued"`; the payer's UM system later updates the same `ClaimResponse` to convey the decision via the `reviewAction` extension (e.g. X12 code `A1` = certified / approved, `A3` = not certified / denied, `A4` = pended).
2. **[Claim/$inquire](../api-reference/operations/claim-inquire.md)** — Poll the status of a previously submitted request.
3. **[$submit-attachment](../api-reference/operations/submit-attachment.md)** — (Optional) Submit clinical documentation associated with an existing prior authorization, when the payer requests additional information.

The Da Vinci PAS Request Bundle profile requires exactly one focal `Claim` per Bundle — the underlying X12 278 transaction carries one prior authorization per BHT. Submit multiple requests with multiple `Claim/$submit` calls.

Changing or cancelling an authorization is another `Claim/$submit` call with a new `Claim` pointing at the previous one through `Claim.related`. Under PAS 2.1.0 it reuses the original `ClaimResponse` instead of creating a second one, and an update to an already denied authorization is rejected. See [Update flow](../api-reference/operations/claim-submit.md#update-flow).

## Authentication

PAS uses **SMART Backend Services Authorization**. The payer admin provisions Client credentials per partner integration (EHR vendor, UM vendor, integrator). See [API Reference / Authentication](../api-reference/authentication.md) for the onboarding and token exchange flow.

## Example

Submit a prior authorization. The payloads below are abbreviated to show the shape — elements the PAS profiles require (`Claim.identifier`, `Claim.item`, the MB-typed member identifier on `Patient`, entry `fullUrl`s, the referenced `Organization` resources, and more) are elided, so this exact Bundle would be rejected by [validation](#validation-strictness). For a complete request that passes strict validation, see [Claim/$submit](../api-reference/operations/claim-submit.md#initial-submit).

{% tabs %}
{% tab title="Request (abbreviated)" %}

```http
POST /fhir/Claim/$submit
Content-Type: application/json
Accept: application/json

{
  "resourceType": "Bundle",
  "meta": { "profile": ["http://hl7.org/fhir/us/davinci-pas/StructureDefinition/profile-pas-request-bundle"] },
  "type": "collection",
  "identifier": { "system": "http://example.org/PATIENT_EVENT_TRACE_NUMBER", "value": "trace-0001" },
  "timestamp": "2025-12-08T16:48:02Z",
  "entry": [
    { "resource": { "resourceType": "Claim", "id": "claim-1", "status": "active", "use": "preauthorization", "patient": { "reference": "Patient/patient-1" }, "insurer": { "reference": "Organization/payer-org-1" } } },
    { "resource": { "resourceType": "Patient", "id": "patient-1", "name": [{ "family": "Smith", "given": ["John"] }] } },
    { "resource": { "resourceType": "Coverage", "id": "coverage-1", "status": "active", "beneficiary": { "reference": "Patient/patient-1" } } }
  ]
}
```

{% endtab %}
{% tab title="Response (abbreviated)" %}

```json
{
  "resourceType": "Bundle",
  "meta": { "profile": ["http://hl7.org/fhir/us/davinci-pas/StructureDefinition/profile-pas-response-bundle"] },
  "type": "collection",
  "identifier": { "system": "http://example.org/PATIENT_EVENT_TRACE_NUMBER", "value": "trace-0001" },
  "timestamp": "2025-12-08T16:48:03Z",
  "entry": [
    {
      "fullUrl": "<base>/fhir/ClaimResponse/62424909-3c59-4a09-be78-2032c4e081f5",
      "resource": {
        "resourceType": "ClaimResponse",
        "id": "62424909-3c59-4a09-be78-2032c4e081f5",
        "status": "active",
        "use": "preauthorization",
        "outcome": "queued",
        "request": { "reference": "Claim/claim-1" }
      }
    }
  ]
}
```

The real response Bundle carries the `ClaimResponse` first, followed by the resources it references, each with an absolute `fullUrl` under the deployment's FHIR base URL.

{% endtab %}
{% endtabs %}

Full Bundle profiles, all parameters, and edge cases: [Claim/$submit](../api-reference/operations/claim-submit.md). For status checks and attachment workflows: [Claim/$inquire](../api-reference/operations/claim-inquire.md), [$submit-attachment](../api-reference/operations/submit-attachment.md).

## Validation strictness

Every `Claim/$submit` Bundle is validated against the Da Vinci PAS profiles before anything is persisted. By default validation is strict: any error-level finding rejects the submission with `422` and an `OperationOutcome` listing all findings.

Operators can relax this per deployment:

```
FHIR_VALIDATION_LENIENT=true
```

In lenient mode, findings that do not affect the integrity of the submission — terminology display-name mismatches and referenced-resource profile mismatches — are logged as warnings instead of rejecting the request, and a `422` response body carries only the blocking findings. Structural errors, profile violations, and references to resources missing from the Bundle still reject the submission.

A display-name mismatch is handled by removing the label, not by ignoring the finding: the display texts validation calls wrong are taken out of the request, the codes kept, and the request is validated again and stored without them. So in lenient mode a stored resource can differ from the one sent by a missing `display`; no code is changed. The same is done for any coding refused under a terminology binding, whatever the refusal says: a wrong label is sometimes reported in words about the code system. A code that is itself outside the value set is refused again on the second validation, and the request is rejected.

The flag is about what providers send. A decision coming back from the UM system is treated this way regardless of it, because there is nobody to return it to: see [UM System Integration](um-integration.md).

Lenient mode is intended for sandbox and onboarding environments, where trading partners iterate on their payloads and cosmetic findings should not block end-to-end testing. Keep production deployments strict. Default (unset) — strict. The same flag also controls [CRD hook-context validation](crd.md#validation-strictness).

## Forwarding to the payer's UM system

After `Claim/$submit` returns the queued `ClaimResponse`, Payerbox forwards the request to the payer's utilization management (UM) system for adjudication and writes the decision back onto the same `ClaimResponse`. Forwarding is enabled per payer with a [`UMTenantConfig`](../api-reference/configuration-resources/um-tenant-config.md) resource; with no matching config the request is stored and stays `queued`.

See [UM System Integration](um-integration.md) for the connectors, the delivery lifecycle and its limitations.

## Notifications

Rather than polling `Claim/$inquire`, a downstream system can subscribe to decision events and be notified when a `ClaimResponse` is recorded. See [Event Notifications](event-notifications.md) for how to set up a FHIR topic-based subscription.

## Recording inquiry exchanges

`Claim/$inquire` is a read operation and stores nothing by default. Two of the [PAS metrics](../analytics/pas-metrics.md) — the query bucket of metric 2 and metric 3 — measure query exchanges, so they stay empty unless the deployment records them:

```
PAS_PERSIST_INQUIRIES=true
```

With the flag on, each successful `$inquire` additionally stores one small `AuditEvent` naming the inquiring provider and the `Claim` the inquiry resolved to. The record never appears in `$inquire` responses, and a failure to write it does not affect the response; unmatched inquiries are not recorded.

Default (unset) — off.
