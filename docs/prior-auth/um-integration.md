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

1. **The service codes.** Each `UMTenantConfig` names the plan's route map (`services.conceptMap`) and its own code in it (`services.code`). The codes that resolve to that code are the services it reviews. Claim lines are read on both `item.productOrService` and `item.revenue`, each in its own pool of groups. A map can send one code to different reviewers [depending on the diagnosis](../api-reference/configuration-resources/um-tenant-config.md#a-reviewer-that-depends-on-the-diagnosis) the service is requested for.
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
| `401` with OAuth2 authentication | The cached token is dropped and the request is sent once more with a fresh one |
| `401` after that, or `403` | No retry. Recorded as not delivered rather than as a refusal: the UM system did not look at the request, and Payerbox's credentials or access have to be put right |
| `408` or `429` | Retry with backoff, like a `5xx` |
| `5xx`, or failure before the request left the process | Retry with backoff until attempts are exhausted; then `ClaimResponse.error[]` is set and the `Task` fails |
| Timeout after the request was sent | Initial submission goes `on-hold` for reconciliation; an update is retried, because the UM system deduplicates it |

Update and cancel deliveries wait until the prior authorization's own delivery has settled, and carry the authorization id obtained from it.

### What the provider sees when delivery fails

A failed delivery is recorded as one entry in `ClaimResponse.error`. Its `code` carries an X12 reject reason first, as the PAS `ClaimResponse` profile requires, then a code of Payerbox's own (system `urn:prior-auth:um:error`) that tells a refusal from a request nobody reviewed. `code.text` holds the reason in words. Codings carry no `display`.

What the UM system itself said is quoted and attributed to it by the config's `title`, or by the resource id when there is no title, for example `Acme UM answered HTTP 400: "member id is not known"`. Those words are passed on as they came, on one line; everything outside the quotes is Payerbox's. The whole text stays within 500 characters: longer words are cut inside the quotes and end with `…`.

| Case | X12 901 | Payerbox code | `code.text` |
|---|---|---|---|
| The UM system refused the request (`4xx`) | `33`, on loop `2000E` | `um-rejected` | `<UM system> answered HTTP <status>`, followed by the UM system's own message in quotes when it sent one |
| The UM system does not take the operation (see below) | `41`, with follow-up action `N` | `um-rejected` | The refusal, naming the UM system |
| The request was not delivered: attempts exhausted, access refused (`401`, `403`), or the request it follows did not go through | `80` | `um-delivery` | `delivery failed after retries: …`, `<UM system> answered HTTP 401`, or the reason the follow-up could not be sent |
| The UM system answered, and the answer could not be stored even in a reduced form (see below) | `80` | `um-delivery` | `The reviewer answered, but its answer could not be recorded`. Not retried; the UM Task keeps the answer and the store's reason |

A UM system can take a request and still answer the delivery with an error. When the attempts run out and its decision for that same request has already arrived as a notification, no error is written: the decision stands, and the request counts as delivered.

The follow-up action (X12 889, extension `errorFollowupAction`) is written only where it is certain. A request that was not delivered is not delivered again when the same `Claim` is submitted a second time; that submission is answered from what is stored, like any [duplicate](../api-reference/operations/claim-submit.md#duplicate-submissions).

When a decision arrives after an error was written to the `ClaimResponse`, whichever way it arrives (the answer to a delivery, a notification, a status refresh), the decision is written and the earlier error is removed, in the stored resource and in the response of the `Claim/$inquire` that fetched it. An answer that carries errors of its own keeps them. A notification or a status refresh that is still `queued` decides nothing and leaves an earlier error where it is.

With the `pas-passthrough` connector the UM system's `disposition` and `processNote` travel with its answer: they are written to the `ClaimResponse` as sent, and a later answer that carries none removes the earlier ones. A note is passed on without a `type` or `number` FHIR would not accept and without elements a note does not have, and is left out when it has no text; a line's `noteNumber` that points at a note left out is removed.

The `ClaimResponse` is stored as a whole, so one element of the answer that FHIR validation refuses would cost the decision that came with it. When that happens Payerbox stores less of the answer, in this order:

1. without the display texts validation called wrong, the codes kept. A review action sent as `Not certified` where the code system says `Not Certified` is stored with its code and no display;
2. without `disposition`, the notes and the lines' `noteNumber`. The note `The reviewer sent notes with this decision that could not be recorded here.` takes the notes' place.

The decision itself (`outcome`, `preAuthRef`, the lines) is never reduced. If it is refused as well, nothing is stored and the provider is told so, as in the table above.

Two things are removed from an answer before it is stored at all, because the store cannot hold them: a NUL character in a string, and an empty array or object, at any depth.

A follow-up that cannot be sent because the request it follows failed does not replace that request's error: the `ClaimResponse` keeps saying why the authorization itself did not go through.

### Follow-ups the UM system does not take

`steps.pas.accepts` in the [`UMTenantConfig`](../api-reference/configuration-resources/um-tenant-config.md#how-each-step-is-worked) lists the follow-up operations a UM system takes. An update or a cancel outside the list is refused by `Claim/$submit` with `422` and an `OperationOutcome` (`business-rule`), and nothing is stored:

```
The reviewer of this authorization (Acme UM) does not take cancellations through this interface.
```

A line withdrawn with the `infoCancelled` modifier extension counts as a cancellation, like one marked with certificationType `3`. A follow-up accepted before its UM system was known is checked at delivery instead; a refusal is then recorded on the `ClaimResponse` as in the table above.

## Status refresh on `$inquire`

By default `Claim/$inquire` answers from the stored `ClaimResponse`. With `inquireRefresh: true`, Payerbox queries the UM system for a live decision when the stored outcome is still `queued`, persists what it gets back (reduced as described under delivery when validation refuses part of it), and falls through to the stored response on any failure.

The refresh also requires the stored `ClaimResponse` to already carry the UM system's key for the authorization. Which identifier that is depends on the UM system's [`UMTenantConfig`](../api-reference/configuration-resources/um-tenant-config.md):

- with `pas.requestIdentifierSystem`, the identifier of that system on the `ClaimResponse`, and nothing else: a `preAuthRef` does not replace it, and without such an identifier there is no key;
- without it, the `preAuthRef`, else an identifier the UM system gave its `ClaimResponse` (one typed `authorization ID` first, otherwise the first one with a value).

So a UM system that has not decided yet, or never sends `preAuthRef`, is asked by its own number for the request. A `pas-passthrough` UM system gets that identifier, system included, as the identifier of the inquiry `Claim`. Until the delivery leg has obtained a key, no UM query is made and `$inquire` answers from the stored response.

## Decision notifications from the UM system

A UM system with `notification.clientId` posts its decisions to `POST /webhooks/pas-status`, authenticated as that Aidbox Client. The body is a notification `Bundle`: the subscription status `Parameters`, then the PAS response `Bundle` with the `ClaimResponse`. Payerbox finds the request by the `ClaimResponse` identifiers, then by its `request` reference, and writes the decision onto the `ClaimResponse` the provider reads.

What each answer means to the sender:

| Status | Meaning | Send again? |
|---|---|---|
| `200` | The decision was applied, in full or without the parts validation refused (one applied without the notes and disposition is kept for review); or no request matches it and the notification was kept for review | No |
| `409` | Another write to the same `ClaimResponse` was in progress | Yes |
| `422` | The body is not a notification; or the store refused the decision itself; or the request it belongs to has no `ClaimResponse` to record the decision on. The `OperationOutcome` names the element and the reason; a refused notification is kept for review | No, not unchanged |
| `503` | The decision could not be written for a reason that may pass, or a notification that had to be kept for review could not be kept | Yes |
| `403` | No UM system accepts notifications from this client | No |

A notification kept for review is a `DocumentReference` whose attachment is the `Bundle` exactly as it was sent, tagged in system `urn:prior-auth:um`:

- `unmatched-notification`: no request matches the decision;
- `refused-notification`: the request was found and the decision could not be recorded: the store refused the content, or the request has no `ClaimResponse` to record it on. Its description says which. Sent again, the same notification replaces its kept copy.
- `reduced-notification`: the decision was applied without the UM system's notes and disposition, which only this copy still holds. Its description says why. Sent again, the same notification replaces its kept copy.

To list them: `GET /fhir/DocumentReference?_tag=urn:prior-auth:um|refused-notification`. Where the notification named one, the UM system's authorization id is on `identifier` with system `urn:prior-auth:um:pre-auth-ref`.

### Requests for documentation

A pended decision comes with `CommunicationRequest` resources in the same PAS response `Bundle`: what the reviewer asks the provider for. Payerbox stores each of them based on the request's `Claim` (`basedOn`) and lists them in `ClaimResponse.communicationRequest`, which is where the provider's DTR client finds them.

- **They are written together with the decision or not at all.** A `CommunicationRequest` the store refuses refuses the whole notification (`422`, kept as `refused-notification`): a pend the provider cannot act on is not recorded as a pend.
- **Two things UM systems send are removed first**, because validation refuses them: a `contentModifier` extension on a payload none of whose codings is one of the LOINC attachment modifiers the extension is bound to (the 32 codes of `X12278DiagnosisInformationType`; with one such coding the extension stays as it came, without that coding's `version`), and the `display` of a coding under `https://codesystem.x12.org/`. The code and the identifiers of the request are never changed. A NUL character and an empty array or object are removed as they are from a decision.
- **The id is the reviewer's when it is a FHIR id.** One that is not (a space, a slash, more than 64 characters) is replaced by an id derived from the `Claim` and the reviewer's id, so the same request keeps one id however many times it is sent; the reviewer's own id stays on the resource as an identifier with system `urn:prior-auth:um:reviewer-request-id`. A request sent without an id gets one derived from its content.

### Answers carried by another service

A plan may deliver its requests to UM systems through a service of its own, such as an integration engine, and have that service bring the answers back. One Aidbox Client then stands for several UM systems, so it cannot be the `notification.clientId` of each. Name it once, in the environment of the Prior Auth service:

```
UM_NOTIFICATION_RELAY_CLIENT=integration-engine
```

With the variable set, two operations are served for that client and for no other (`403`). Unset, neither exists. The client needs an `AccessPolicy` that admits it to both paths, for example a `matcho` policy with `uri: "#^/webhooks/pas-status/[^/]+(/failure)?$"`.

**`POST /webhooks/pas-status/{id}`** takes the same notification `Bundle` as above, for the UM system whose `UMTenantConfig` id is in the path. It is applied the same way, with three differences:

- the request is the `Claim` named by `ClaimResponse.request`, and nothing else is tried: the service knows the `Claim` it delivered;
- an `{id}` that is not a ready config is `404`;
- a `Claim` that is not there is `422`, with the notification kept as `unmatched-notification`. Sent again, it replaces its kept copy.

**`POST /webhooks/pas-status/{id}/failure`** reports a request that got no answer. The body is a `Parameters` resource:

<table>
<colgroup>
<col style="width: 20%"><col style="width: 20%"><col style="width: 60%">
</colgroup>
<thead>
<tr><th>Parameter</th><th>Type</th><th>Value</th></tr>
</thead>
<tbody>
<tr><td><code>claim</code></td><td>Reference</td><td>The <code>Claim</code> of the request</td></tr>
<tr><td><code>kind</code></td><td>code</td><td><code>refused</code>: the UM system answered the request with a refusal. <code>undelivered</code>: the request could not be delivered</td></tr>
<tr><td><code>text</code></td><td>string</td><td>What the provider is told. Kept to 1000 characters</td></tr>
</tbody>
</table>

Payerbox writes it to `ClaimResponse.error` as it writes [a failed delivery of its own](#what-the-provider-sees-when-delivery-fails): `refused` as X12 `33` with `um-rejected`, `undelivered` as X12 `80` with `um-delivery`. The `text` is written as sent, without the `<UM system> answered` attribution. `undelivered` is not written beside a decision already recorded for that same request, and a report for a request a later one has replaced is dropped; both are answered `200`.

| Status | Meaning | Send again? |
|---|---|---|
| `200` | Recorded, or there was nothing to write | No |
| `409` | Another write to the same `ClaimResponse` was in progress | Yes |
| `422` | The body is not a report; or the `Claim` is not there or has no `ClaimResponse`; or the store refused the error | No, not unchanged |
| `503` | The error could not be written for a reason that may pass | Yes |
| `403`, `404` | Another client; an `{id}` that is not a ready config | No |

## CRD and DTR for delegated services

Both legs are plain FHIR relays over the same channel as PAS — the same `endpoint.auth`, headers and timeouts — and both fall back to the plan when the UM system has no endpoint of its own.

**CRD.** A hook's draft orders are split by reviewer. Each UM system with `crd.baseUrl` receives the hook narrowed to its own orders at `{crd.baseUrl}/cds-services/{hook}`, and its cards and `ext-coverage-information` system actions are returned to the EHR among the rest. A UM system with only `crd.questionnaire` has its orders answered locally: authorization needed, with that questionnaire canonical in the assertion, so the EHR launches DTR straight at the vendor's questionnaire. Orders nobody delegates go to the plan's [Decision Service](crd.md#decision-service) as before. An order whose own codings name two reviewers cannot be split and stops the hook.

**DTR.** `/fhir/dtr/Questionnaire/$questionnaire-package`, `/fhir/dtr/Questionnaire/$next-question` and the `Questionnaire` / `ValueSet` searches are one entry for every questionnaire, whoever serves it: the reviewer follows from the canonical the request names (`dtr.canonicalPrefixes`) and then from its order codes. A UM system with `dtr.baseUrl` gets the call as it came; otherwise the plan's own Aidbox answers it, which is also what happens for a service nobody delegates. `/fhir/um/{id}/Questionnaire/...` addresses one reviewer explicitly.

When the route map sends a service to a reviewer [for a diagnosis](../api-reference/configuration-resources/um-tenant-config.md#a-reviewer-that-depends-on-the-diagnosis), both steps read it from the order: its `reasonCode`, or the `Condition` its `reasonReference` names. CRD finds the `Condition` in the hook, or among the resources Payerbox already holds. A DTR call does not carry one, so it is read from what an earlier hook stored. If a `Condition` that should be there cannot be read, the hook or the call is refused, not answered for the wrong reviewer: as a transient error when the read may succeed later, and as a setup error when the service is not permitted to read `Condition`. Only an order whose code the map routes by diagnosis is read for, so an order the map always sends one way is not held up by it. Payerbox's CDS services do not ask for the patient's conditions in prefetch: only the one an order refers to is read.

A forwarded hook's resources are validated and stored by Payerbox before the split, as any hook's are. The DTR relay stores nothing: a questionnaire a UM system serves stays its own, and the QuestionnaireResponse comes back to Payerbox with the PAS submission.

## Operating

`GET /health` reports every tenant config and whether it is usable:

```json
{
  "ok": true,
  "um": {
    "tenants": {
      "payer-1-um": { "status": "ready", "gaps": [], "warnings": [] },
      "payer-2-um": { "status": "invalid", "gaps": ["env UM_PAYER2_SECRET not set"], "warnings": [] },
      "payer-3-um": { "status": "stale", "gaps": ["ConceptMap/um-payer3-pos not found"], "warnings": [] }
    },
    "readFailing": false,
    "degraded": true
  }
}
```

Configs are re-read from Aidbox about once a minute, so a valid edit takes effect without a restart. What a config's `status` means:

- `ready`: in use as stored.
- `stale`: a config that was valid became invalid while the service was running: an edit that [Aidbox does not refuse](../api-reference/configuration-resources/um-tenant-config.md#refused-when-written), or a `ConceptMap` it names that went away. The edit does not take effect: the last valid version keeps serving, and `gaps` says what is wrong with the stored one. Fix the config, or delete it to stop routing to that UM system. A restart drops a stale config from routing, since a new process has no earlier version.
- `invalid`: never valid in this process. The config is excluded from routing: its Claims are stored and returned as `queued`, undelivered.

`readFailing` is `true` while the configs cannot be read from Aidbox. The service then keeps the configs of its last successful read, every one still showing its earlier status, and does not see edits until a read works again. A service that starts while the read fails has none to keep: every request is the payer's own until a read works. `degraded` is `true` when any config is `stale` or `invalid`, or when `readFailing` is. `ok` stays `true` in all of these; point a readiness probe at `degraded` if a broken config should hold a rollout.

## Current limitations

- `guidingcare` is [scheduled for deprecation](#choosing-a-connector) and does not take cancel requests: a cancel is [refused at `Claim/$submit`](#follow-ups-the-um-system-does-not-take).
- `pas-passthrough` has no correlation search, so an ambiguous initial submission goes to manual review instead of being reconciled automatically.
- The worker runs as a single instance per deployment.

## Related

- [`UMTenantConfig`](../api-reference/configuration-resources/um-tenant-config.md) — full element reference and examples
- [PAS](pas.md), [`Claim/$submit`](../api-reference/operations/claim-submit.md), [`Claim/$inquire`](../api-reference/operations/claim-inquire.md)
- [Compliance / CMS-0057](../compliance/cms-0057.md)
