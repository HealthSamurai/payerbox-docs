---
description: Delegating prior authorization to the payer's utilization management system, across CRD, DTR and PAS.
---

# UM System Integration

Payerbox does not adjudicate. [`Claim/$submit`](../api-reference/operations/claim-submit.md) validates and stores the request, returns a `ClaimResponse` with `outcome = "queued"`, and forwards it to the payer's utilization management (UM) system, which produces the authoritative decision. Payerbox writes that decision back onto the same `ClaimResponse`, where [`Claim/$inquire`](../api-reference/operations/claim-inquire.md) and [Event Notifications](event-notifications.md) pick it up.

Forwarding is enabled by a [`UMTenantConfig`](../api-reference/configuration-resources/um-tenant-config.md) resource — one per UM system, holding where it is, how to authenticate to it, and which services it reviews. With no matching config, Payerbox stores the request and returns `queued` — the UM leg is simply skipped.

A plan may delegate part of its utilization management rather than all of it: one vendor reviews imaging, another musculoskeletal surgery, the plan reviews the rest. The same record then also serves the two steps before PAS — [CRD](crd.md) hooks and [DTR](dtr/README.md) questionnaires for those services are answered by the vendor that will decide them, so the provider sees one plan and never has to know who reviews what.

## What Payerbox covers

- **Routing by service, or by payer.** A `ConceptMap` of service codes names the reviewer per code; `Claim.insurer` matched against the tenant's Organization reference or identifier covers a payer delegated in full. Both are data: moving a service from one reviewer to another is an edit, not a deploy.
- **One reviewer for all three steps.** CRD hooks and DTR questionnaires for a delegated service go to the UM system that will decide the authorization, or are answered locally on its behalf when it has no such endpoint of its own.
- **Two connectors out of the box** — HealthEdge GuidingCare, and any UM system that itself implements Da Vinci PAS.
- **Asynchronous delivery** through a FHIR `Task` outbox with retries, backoff and lease recovery, so `$submit` latency never depends on the UM system.
- **Ambiguous outcomes reconciled, not re-sent** — a timeout after the UM system may have accepted the request is resolved by lookup, never by a blind second submission.
- **Runtime-editable mapping.** Payer-specific code translation lives in `ConceptMap` resources; secrets are referenced by environment-variable name and never stored in the config.
- **Initial, update and cancel** submissions forwarded as separate deliveries, ordered against the prior authorization.

## Which reviewer a request belongs to

One rule answers that question for all three steps, from the request itself — the service codings of its claim lines or orders, or the questionnaire canonical it names:

1. **The service codes.** Each `UMTenantConfig` names the plan's route map (`services.conceptMap`) and its own code in it (`services.code`). The codes that resolve to that code are the services it reviews. Claim lines are read on both `item.productOrService` and `item.revenue`, each in its own pool of groups.
2. **The insurer.** A request no code answers falls back to matching `Claim.insurer`, as before.
3. **The plan itself.** A request neither answers is reviewed locally: stored and returned `queued`, with no UM leg.

A destination the map names but no `UMTenantConfig` exists for is the plan itself — that is how a map says "these services are reviewed here", and it is also what `group.unmapped` supplies for every code the map does not list.

Two refusals protect the provider from a silent wrong answer: a request whose lines or orders belong to **different** reviewers is refused as one to submit separately, and a code the map sends to **two** reviewers is refused as a map to correct. Follow-ups never re-route — an `update`, a `cancel` or an attachment inherits the reviewer of the authorization it changes, so editing the map cannot split an authorization in flight.

Full element reference and the map's shape: [`UMTenantConfig`](../api-reference/configuration-resources/um-tenant-config.md#the-service-code-map).

## Choosing a connector

The `connector` governs the PAS leg — how a submission is delivered and how its decision is read. The CRD and DTR legs are plain FHIR relays and are the same for either value.

| `connector` | Use when | Wire contract |
|---|---|---|
| `pas-passthrough` | The UM system implements Da Vinci PAS itself | The request Bundle is rebuilt and POSTed to the delegate's `Claim/$submit`; status refresh via its `Claim/$inquire` |
| `guidingcare` | The payer runs HealthEdge GuidingCare | GuidingCare Interoperability API (`/claim/$submit`, `/claimresponse`), FHIR-shaped but not Da Vinci PAS, with `ConceptMap`-driven code translation |

{% hint style="info" %}
The `guidingcare` connector is scheduled for deprecation.
{% endhint %}

With `pas-passthrough`, onboarding a conformant delegate is configuration only — endpoint, auth and routing keys, no code. `guidingcare` additionally needs the tenant's picklist values and crosswalks, because GuidingCare fields are configured inside the UM tenant and are not discoverable through its API.

A UM system that speaks neither contract needs a new connector implementation.

## Delivery lifecycle

Delivery is asynchronous: a FHIR `Task` per Claim acts as the outbox and the delivery journal, so `$submit` latency never depends on the UM system. Its status tracks each attempt — queued, in flight, completed, held for reconciliation, or failed with the reason written to `ClaimResponse.error[]`.

How a failed attempt is classified:

| Failure | Action |
|---|---|
| `4xx` from the UM system | No retry — `ClaimResponse.error[]` is set, `Task` fails |
| `5xx`, or failure before the request left the process | Retry with backoff until attempts are exhausted |
| Timeout after the request was sent | Initial submission goes `on-hold` for reconciliation; an update is retried, because the UM system deduplicates it |

Update and cancel deliveries wait until the prior authorization's own delivery has settled, and carry the authorization id obtained from it.

## Status refresh on `$inquire`

By default `Claim/$inquire` answers from the stored `ClaimResponse`. With `inquireRefresh: true`, Payerbox queries the UM system for a live decision when the stored outcome is still `queued`, persists anything it gets back, and falls through to the stored response on any failure.

The refresh also requires the stored `ClaimResponse` to already carry the UM system's authorization id — a `preAuthRef`, or an identifier typed `authorization ID`. Until the delivery leg has obtained one, no UM query is made and `$inquire` answers from the stored response.

## CRD and DTR for delegated services

Both legs are plain FHIR relays over the same channel as PAS — the same `endpoint.auth`, headers and timeouts — and both fall back to the plan when the UM system has no endpoint of its own.

**CRD.** A hook's draft orders are split by reviewer. Each UM system with `crd.baseUrl` receives the hook narrowed to its own orders at `{crd.baseUrl}/cds-services/{hook}`, and its cards and `ext-coverage-information` system actions are returned to the EHR among the rest. A UM system with only `crd.questionnaire` has its orders answered locally: authorization needed, with that questionnaire canonical in the assertion, so the EHR launches DTR straight at the vendor's questionnaire. Orders nobody delegates go to the plan's [Decision Service](crd.md#decision-service) as before. An order whose own codings name two reviewers cannot be split and stops the hook.

**DTR.** `/fhir/dtr/Questionnaire/$questionnaire-package`, `/fhir/dtr/Questionnaire/$next-question` and the `Questionnaire` / `ValueSet` searches are one entry for every questionnaire, whoever serves it: the reviewer follows from the canonical the request names (`dtr.canonicalPrefixes`) and then from its order codes. A UM system with `dtr.baseUrl` gets the call as it came; otherwise the plan's own Aidbox answers it, which is also what happens for a service nobody delegates. `/fhir/um/{id}/Questionnaire/...` addresses one reviewer explicitly.

A forwarded hook's resources are validated and stored by Payerbox before the split, as any hook's are. The DTR relay stores nothing: a questionnaire a UM system serves stays its own, and the QuestionnaireResponse comes back to Payerbox with the PAS submission.

## Operating

`GET /health` reports every tenant config and whether it is usable:

```json
{
  "ok": true,
  "um": {
    "tenants": {
      "payer-1-um": { "status": "ready", "gaps": [], "warnings": [] },
      "payer-2-um": { "status": "invalid", "gaps": ["env UM_PAYER2_SECRET not set"], "warnings": [] }
    }
  }
}
```

An `invalid` tenant is excluded from routing — its Claims are stored and returned as `queued`, undelivered. Configs are re-read from Aidbox about once a minute, so edits take effect without a restart.

## Current limitations

- `guidingcare` is [scheduled for deprecation](#choosing-a-connector) and does not forward cancel requests; such a Task is parked for manual handling.
- `pas-passthrough` has no correlation search, so an ambiguous initial submission goes to manual review instead of being reconciled automatically.
- The worker runs as a single instance per deployment.

## Related

- [`UMTenantConfig`](../api-reference/configuration-resources/um-tenant-config.md) — full element reference and examples
- [PAS](pas.md), [`Claim/$submit`](../api-reference/operations/claim-submit.md), [`Claim/$inquire`](../api-reference/operations/claim-inquire.md)
- [Compliance / CMS-0057](../compliance/cms-0057.md)
