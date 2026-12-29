---
description: Configuration resource that connects a payer to its utilization management system.
---

# UMTenantConfig

Custom resource that configures forwarding of Prior Auth submissions to a payer's utilization management (UM) system. Its `StructureDefinition` is registered by Payerbox at startup; instances are managed over the FHIR REST API at `<base>/fhir/UMTenantConfig`.

One instance per payer per UM system. Instances are re-read about once a minute, so a valid change applies without a restart; a change that leaves an instance invalid does not apply (see [Readiness](#readiness)). Narrative overview: [UM System Integration](../../prior-auth/um-integration.md).

{% hint style="info" %}
The `guidingcare` connector is scheduled for deprecation. See [Choosing a connector](../../prior-auth/um-integration.md#choosing-a-connector).
{% endhint %}

## Authentication

`UMTenantConfig` is an administrative resource — access is governed by the same Aidbox access policies as any other resource, and is not part of the PAS partner-facing scope set. See [Authentication](../authentication.md).

## Routing

<table>
<colgroup>
<col style="width: 32%"><col style="width: 8%"><col style="width: 10%"><col style="width: 50%">
</colgroup>
<thead>
<tr><th>Element</th><th>Card.</th><th>Type</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td><code>connector</code></td><td>1..1</td><td>code</td><td><code>guidingcare</code> or <code>pas-passthrough</code>. Any other value is <a href="#refused-when-written">refused when the config is written</a></td></tr>
<tr><td><code>services.conceptMap</code></td><td>1..1</td><td>string</td><td>Canonical URL of the plan's service-code &rarr; reviewer <code>ConceptMap</code>, resolved by <code>url</code> and never by id</td></tr>
<tr><td><code>services.code</code></td><td>1..1</td><td>string</td><td>The target code that names this UM system in that map</td></tr>
<tr><td><code>insurer.reference</code></td><td>0..1</td><td>string</td><td>Organization reference matched against <code>Claim.insurer</code></td></tr>
<tr><td><code>insurer.identifier.system</code></td><td>0..1</td><td>uri</td><td>Identifier system matched against the submitted insurer Organization</td></tr>
<tr><td><code>insurer.identifier.value</code></td><td>0..1</td><td>string</td><td>Identifier value</td></tr>
<tr><td><code>insurer.otherIdentifier</code></td><td>0..*</td><td>BackboneElement</td><td>Other identifiers the same payer is named by, for example a payer id next to an NPI, or a number that differs between environments. Each is matched as <code>insurer.identifier</code> is</td></tr>
<tr><td><code>insurer.otherIdentifier.system</code></td><td>1..1</td><td>uri</td><td>Identifier system</td></tr>
<tr><td><code>insurer.otherIdentifier.value</code></td><td>1..1</td><td>string</td><td>Identifier value</td></tr>
</tbody>
</table>

A request is routed by its service codes first and by its insurer second. Both halves are optional: with `services` only, this UM system is reached by the codes it reviews; with `insurer` only, by the payer whose requests it reviews in full; with both, by either. A request no config answers is reviewed by the payer itself.

Identifier match is attempted first: every identifier of the insurer `Organization` is compared with `insurer.identifier` and with each `insurer.otherIdentifier`, and one match is enough. The `Organization` is taken from the submitted Bundle, or read from the payer's store when the Bundle does not carry it. The `Organization`'s system and value are compared as written, so `P-1` and `p-1` are different values. In the config, spaces around a system or a value are not part of it, and an identifier whose system or value is blank names nobody: the config is stored and stays ready, but nothing is matched by that identifier. Reference match compares the last two path segments, so `Organization/payer-1` and `http://example.org/fhir/Organization/payer-1` are equivalent.

An identifier here is a system and a value and nothing else. An `Identifier` copied from an `Organization` together with its `type` is [refused when the config is written](#refused-when-written).

Name an identifier in one config only. When two configs name the same system and value, a request that carries it reaches one of them, the config whose `id` sorts last, and the service logs an error naming both. `GET /health` does not report it.

When one `Organization` carries identifiers of two different configs, for example an NPI named by one and a payer id named by the other, the order of `Organization.identifier` decides: the first identifier that any config names is the match.

### The service-code map

One `ConceptMap` per plan, shared by every UM system the plan delegates to: each names it by canonical in `services.conceptMap` and names itself in `services.code`. One group per code system, and `target.code` is the `UMTenantConfig` id of the reviewer.

```json
{
  "resourceType": "ConceptMap",
  "id": "um-route",
  "url": "http://payer-1.example.org/ConceptMap/um-route",
  "status": "active",
  "group": [
    {
      "source": "http://www.ama-assn.org/go/cpt",
      "target": "http://payer-1.example.org/CodeSystem/um-reviewer",
      "unmapped": { "mode": "fixed", "code": "payer-1-self", "display": "Reviewed by the plan" },
      "element": [
        { "code": "0002U", "target": [{ "code": "payer-1-um", "equivalence": "equivalent" }] },
        { "code": "0003U", "target": [{ "code": "payer-1-um", "equivalence": "equivalent" }] }
      ]
    },
    {
      "source": "https://www.nubc.org/CodeSystem/RevenueCodes",
      "target": "http://payer-1.example.org/CodeSystem/um-reviewer",
      "unmapped": { "mode": "fixed", "code": "payer-1-self", "display": "Reviewed by the plan" },
      "element": [
        { "code": "0124", "target": [{ "code": "payer-1-um", "equivalence": "equivalent" }] }
      ]
    }
  ]
}
```

- **A destination with no config is the plan itself.** `payer-1-self` above has no `UMTenantConfig`, and that is how a map says "these services are reviewed here". `group.unmapped` with `mode: "fixed"` is what every unlisted code resolves to.
- **A map with no `group.unmapped` is a closed list.** A service it does not list then belongs to nobody, and every step says so in the same words: the service "is not in the payer's list of services for prior authorization here, and the list names no reviewer for a service outside it".

  | Step | A service outside the list |
  |---|---|
  | PAS `$submit` | 422 with a `business-rule` outcome |
  | DTR call that names an order | 422 with a `business-rule` outcome, also when the call names listed orders beside it |
  | CRD hook | an `info` card for that order ("No prior authorization information for ..."). On `order-sign` the order is also annotated with coverage information that says nothing was determined: `covered` = `conditional`, `info-needed` = `OTH`, the card's sentence as the `reason`, and no `pa-needed` (an order that names no `Coverage`, itself or in the prefetch, gets the card alone). The other orders of the hook are answered as usual. Orders are routed by the map on `order-sign` and `order-select`; `order-dispatch` and `appointment-book` get the plan's usual answer |

  To keep some services for the plan in a closed list, list them under the plan's own name (a destination with no `UMTenantConfig`, like `payer-1-self`). The rule needs a list and a code: with no route map at all, for an order or a line with no code, and for a follow-up of an authorization that already has a reviewer, nothing changes.
- **Procedure and revenue codes are separate pools.** Revenue codes (`Claim.item.revenue`) are looked up in the revenue groups, procedure codes (`Claim.item.productOrService`, and the service codings of CRD orders) in the others. A map with no revenue group is never routed by a revenue code, and a four-digit revenue code never matches a procedure code that reads the same.
- **Revenue codes are normalised to four NUBC digits** on both sides, so `124`, `0124` and `00124` are one code. Procedure codes are matched as written.
- **Every coding takes part.** All codings of a claim line or an order are looked up, exactly matched `(system, code)` first across every group, then by bare code. A code two groups send to two reviewers is a contradiction in the map: requests touching it are refused, every other code of the map keeps working.
- Targets with equivalence `unmatched` or `disjoint` are ignored, and so is a target with a `dependsOn` on anything but [a diagnosis](#a-reviewer-that-depends-on-the-diagnosis).
- A request whose lines or orders belong to **different** reviewers is refused with a `business-rule` outcome asking for them to be submitted separately. A follow-up (`update`, `cancel`, an attachment) is not re-routed: it inherits the reviewer of the authorization it changes, so editing the map never splits an authorization in flight.

## Endpoint and delivery policy

<table>
<colgroup>
<col style="width: 28%"><col style="width: 7%"><col style="width: 9%"><col style="width: 17%"><col style="width: 39%">
</colgroup>
<thead>
<tr><th>Element</th><th>Card.</th><th>Type</th><th>Default</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td><code>endpoint.baseUrl</code></td><td>0..1</td><td>url</td><td>—</td><td>Base URL of the UM API</td></tr>
<tr><td><code>endpoint.timeoutMs</code></td><td>0..1</td><td>integer</td><td><code>30000</code></td><td>Per-attempt request timeout</td></tr>
<tr><td><code>endpoint.connectTimeoutMs</code></td><td>0..1</td><td>integer</td><td><code>10000</code></td><td>Connect timeout</td></tr>
<tr><td><code>endpoint.retry.maxAttempts</code></td><td>0..1</td><td>integer</td><td><code>5</code></td><td>Delivery attempts before the Task fails</td></tr>
<tr><td><code>endpoint.retry.backoffSeconds</code></td><td>0..*</td><td>integer</td><td><code>[30, 120, 600, 1800]</code></td><td>Delay per attempt; the last value repeats</td></tr>
<tr><td><code>endpoint.reconcile.maxAttempts</code></td><td>0..1</td><td>integer</td><td><code>5</code></td><td>Reconciliation attempts for an ambiguous delivery</td></tr>
<tr><td><code>endpoint.reconcile.delaySeconds</code></td><td>0..1</td><td>integer</td><td><code>300</code></td><td>Delay between reconciliation attempts</td></tr>
<tr><td><code>endpoint.headers.name</code></td><td>1..1</td><td>string</td><td>—</td><td>Gateway header name</td></tr>
<tr><td><code>endpoint.headers.value</code></td><td>0..1</td><td>string</td><td>—</td><td>Literal header value</td></tr>
<tr><td><code>endpoint.headers.valueEnv</code></td><td>0..1</td><td>string</td><td>—</td><td>Environment variable holding the value</td></tr>
</tbody>
</table>

Each header entry needs exactly one of `value` or `valueEnv`.

## Authentication to the UM system

<table>
<colgroup>
<col style="width: 32%"><col style="width: 8%"><col style="width: 10%"><col style="width: 50%">
</colgroup>
<thead>
<tr><th>Element</th><th>Card.</th><th>Type</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td><code>endpoint.auth.type</code></td><td>0..1</td><td>code</td><td><code>oauth2-client-credentials</code>, <code>api-key</code>, or <code>none</code> (default when absent)</td></tr>
<tr><td><code>endpoint.auth.tokenUrl</code></td><td>0..1</td><td>url</td><td>OAuth2 token endpoint</td></tr>
<tr><td><code>endpoint.auth.clientId</code></td><td>0..1</td><td>string</td><td>OAuth2 client id, literal</td></tr>
<tr><td><code>endpoint.auth.clientIdEnv</code></td><td>0..1</td><td>string</td><td>Environment variable holding the client id</td></tr>
<tr><td><code>endpoint.auth.clientSecretEnv</code></td><td>0..1</td><td>string</td><td>Environment variable holding the client secret</td></tr>
<tr><td><code>endpoint.auth.scope</code></td><td>0..1</td><td>string</td><td>OAuth2 scope, literal</td></tr>
<tr><td><code>endpoint.auth.scopeEnv</code></td><td>0..1</td><td>string</td><td>Environment variable holding the scope</td></tr>
<tr><td><code>endpoint.auth.headerName</code></td><td>0..1</td><td>string</td><td>Header carrying the key, for <code>api-key</code></td></tr>
<tr><td><code>endpoint.auth.valueEnv</code></td><td>0..1</td><td>string</td><td>Environment variable holding the key value</td></tr>
</tbody>
</table>

Secrets are always referenced by environment-variable name. There is no element that stores a secret value.

An OAuth2 token is cached until it expires. When the UM system answers `401`, the cached token is dropped and the request is sent once more with a fresh one; a second `401` is taken as the UM system's answer.

## Where each leg lives

`endpoint` is the channel to the UM system — its own base URL, and the auth, headers, timeouts and delivery policy every leg borrows. `pas`, `dtr` and `crd` say only where each leg lives, so a UM system that serves PAS at its root needs none of them.

<table>
<colgroup>
<col style="width: 30%"><col style="width: 8%"><col style="width: 10%"><col style="width: 52%">
</colgroup>
<thead>
<tr><th>Element</th><th>Card.</th><th>Type</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td><code>pas.baseUrl</code></td><td>0..1</td><td>string</td><td>Base for <code>Claim/$submit</code>, <code>Claim/$inquire</code> and <code>$submit-attachment</code>. Defaults to <code>endpoint.baseUrl</code>. No trailing slash</td></tr>
<tr><td><code>pas.operations.name</code></td><td>1..1</td><td>string</td><td><code>submit</code>, <code>inquire</code> or <code>submit-attachment</code></td></tr>
<tr><td><code>pas.operations.url</code></td><td>1..1</td><td>string</td><td>Absolute URL, or a path appended to <code>pas.baseUrl</code>. An operation nobody names keeps the conformant default (<code>/Claim/$submit</code>, <code>/Claim/$inquire</code>, <code>/$submit-attachment</code>)</td></tr>
<tr><td><code>pas.requestIdentifierSystem</code></td><td>0..1</td><td>uri</td><td>System of the identifier this UM system gives a request in its answers and finds it by. See <a href="#the-number-a-um-system-gives-a-request">the number a UM system gives a request</a></td></tr>
<tr><td><code>dtr.baseUrl</code></td><td>0..1</td><td>string</td><td>Base for <code>Questionnaire/$questionnaire-package</code>, <code>Questionnaire/$next-question</code> and the <code>Questionnaire</code> / <code>ValueSet</code> searches. Absent: the plan's own Aidbox answers DTR for this reviewer's services. No trailing slash</td></tr>
<tr><td><code>dtr.canonicalPrefixes</code></td><td>0..*</td><td>string</td><td>Questionnaire canonical prefixes this UM system owns. A DTR request naming one is routed here without looking at service codes</td></tr>
<tr><td><code>crd.baseUrl</code></td><td>0..1</td><td>string</td><td>The vendor's CDS base; a hook is forwarded to <code>{baseUrl}/cds-services/{hook}</code>. No trailing slash</td></tr>
<tr><td><code>crd.questionnaire</code></td><td>0..1</td><td>string</td><td>For a UM system with no CRD service: every order it reviews is answered "authorization needed" with this questionnaire canonical</td></tr>
<tr><td><code>notification.clientId</code></td><td>0..1</td><td>string</td><td>The Aidbox Client this UM system authenticates as when it posts a decision notification</td></tr>
</tbody>
</table>

How each leg behaves follows from which of its fields are set:

<table>
<colgroup>
<col style="width: 14%"><col style="width: 43%"><col style="width: 43%">
</colgroup>
<thead>
<tr><th>Leg</th><th>Set</th><th>Absent</th></tr>
</thead>
<tbody>
<tr><td>PAS</td><td>Delivered to this UM system by the <code>connector</code></td><td><code>pas.baseUrl</code> falls back to <code>endpoint.baseUrl</code></td></tr>
<tr><td>DTR</td><td><code>dtr.baseUrl</code> &mdash; <code>$questionnaire-package</code> and <code>$next-question</code> are forwarded to the vendor</td><td>The plan's own Aidbox serves the questionnaire, as for a service nobody delegates</td></tr>
<tr><td>CRD</td><td><code>crd.baseUrl</code> &mdash; the hook, narrowed to this reviewer's orders, is forwarded to its CDS service. <code>crd.questionnaire</code> only &mdash; those orders are answered locally with that questionnaire</td><td>The orders go to the plan's Decision Service like any other</td></tr>
</tbody>
</table>

A CRD hook carrying orders for several reviewers is split: each reviewer receives only its own orders, and the plan's Decision Service the rest. An order whose own codings name two reviewers cannot be split and stops the hook.

DTR has one entry for every questionnaire, `/fhir/dtr/Questionnaire/...`: the reviewer follows from the canonical the request names (`dtr.canonicalPrefixes`) and then from its order codes. `/fhir/um/{id}/Questionnaire/...` names the reviewer explicitly.

## How each step is worked

By default the way Payerbox works with a UM system on each step follows from the elements above: a `crd.baseUrl` means hooks are forwarded, a `notification.clientId` means the UM system posts its decisions. `steps` names a mode outright, and a named mode wins. Use it to keep an address in the record while the step is switched off, or to say what the UM system does not take.

<table>
<colgroup>
<col style="width: 26%"><col style="width: 8%"><col style="width: 12%"><col style="width: 54%">
</colgroup>
<thead>
<tr><th>Element</th><th>Card.</th><th>Type</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td><code>title</code></td><td>0..1</td><td>string</td><td>The UM system's name as providers should read it. Names the UM system in the error text of a failed delivery and of a refused follow-up; the resource id is used when absent or blank</td></tr>
<tr><td><code>steps.crd.mode</code></td><td>0..1</td><td>code</td><td><code>proxy</code> (hooks are forwarded to <code>crd.baseUrl</code>), <code>static</code> (every order is answered "authorization needed" with <code>crd.questionnaire</code>) or <code>none</code> (the plan's own decision service answers). Default: <code>proxy</code> when <code>crd.baseUrl</code> is set, else <code>static</code> when <code>crd.questionnaire</code> is set, else <code>none</code></td></tr>
<tr><td><code>steps.dtr.mode</code></td><td>0..1</td><td>code</td><td><code>proxy</code> (DTR requests are forwarded to <code>dtr.baseUrl</code>) or <code>payer</code> (the plan's own Aidbox answers). Default: <code>proxy</code> when <code>dtr.baseUrl</code> is set, else <code>payer</code></td></tr>
<tr><td><code>steps.pas.decision</code></td><td>0..1</td><td>code</td><td><code>subscription</code> (the UM system posts its decisions) or <code>inquire</code> (Payerbox asks for them). Default: <code>subscription</code> when <code>notification.clientId</code> is set, else <code>inquire</code></td></tr>
<tr><td><code>steps.pas.pollSeconds</code></td><td>0..1</td><td>positiveInt</td><td>Reserved for a periodic status poll. Not used yet</td></tr>
<tr><td><code>steps.pas.accepts</code></td><td>0..*</td><td>code</td><td>The follow-up operations the UM system takes: <code>update</code>, <code>cancel</code>, <code>attachment</code>. A UM system that takes none says <code>none</code>, which stands alone. Default: what the connector can carry (<code>guidingcare</code>: <code>update</code>, <code>attachment</code>; <code>pas-passthrough</code>: all three)</td></tr>
</tbody>
</table>

A follow-up outside `accepts` is refused: see [Follow-ups the UM system does not take](../../prior-auth/um-integration.md#follow-ups-the-um-system-does-not-take).

{% hint style="info" %}
`steps` is not known to earlier releases. Before rolling back to one, remove the block from the records: an older release ignores the named modes and cannot store an edit of a record that still carries `steps`.
{% endhint %}

## Transform

<table>
<colgroup>
<col style="width: 32%"><col style="width: 8%"><col style="width: 10%"><col style="width: 50%">
</colgroup>
<thead>
<tr><th>Element</th><th>Card.</th><th>Type</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td><code>insurerReference</code></td><td>0..1</td><td>string</td><td>Organization reference stamped on the outgoing UM Claim. Required in practice — a blank value invalidates the config</td></tr>
<tr><td><code>defaults.authRequester</code></td><td>0..1</td><td>string</td><td>Fallback <code>authRequester</code>. Without it, delivery fails unless the request supplies the value</td></tr>
<tr><td><code>defaults.authType</code></td><td>0..1</td><td>string</td><td>Fallback <code>authType</code></td></tr>
<tr><td><code>defaults.treatmentType</code></td><td>0..1</td><td>string</td><td>Fallback <code>treatmentType</code></td></tr>
<tr><td><code>defaults.authCurrentOwner</code></td><td>0..1</td><td>string</td><td>Sent only when present</td></tr>
<tr><td><code>requiredSupplemental.name</code></td><td>1..1</td><td>string</td><td>Supplemental field the UM tenant template requires</td></tr>
<tr><td><code>requiredSupplemental.value</code></td><td>0..1</td><td>string</td><td>Fallback value when the request carries no matching <code>Claim.supportingInfo</code> entry</td></tr>
<tr><td><code>lobBenId.identifierSystem</code></td><td>0..1</td><td>uri</td><td><code>Coverage.identifier</code> system carrying the member's line-of-business benefit id</td></tr>
<tr><td><code>conceptMaps.name</code></td><td>1..1</td><td>string</td><td>Mapping name from the table below</td></tr>
<tr><td><code>conceptMaps.reference</code></td><td>1..1</td><td>string</td><td><code>ConceptMap</code> reference</td></tr>
<tr><td><code>inquireRefresh</code></td><td>0..1</td><td>boolean</td><td>Fetch the live decision from the UM system on <code>Claim/$inquire</code> (default <code>false</code>)</td></tr>
<tr><td><code>passThroughExtensions</code></td><td>0..1</td><td>boolean</td><td>Forward vendor extensions already present on the inbound Claim (default <code>false</code>)</td></tr>
</tbody>
</table>

The transform elements above are consumed by the `guidingcare` connector. `pas-passthrough` forwards the PAS Bundle unchanged and uses only routing, endpoint, the leg addresses and `inquireRefresh`.

### ConceptMap names

<table>
<colgroup>
<col style="width: 24%"><col style="width: 38%"><col style="width: 38%">
</colgroup>
<thead>
<tr><th><code>conceptMaps.name</code></th><th>Translates</th><th>Notes</th></tr>
</thead>
<tbody>
<tr><td><code>claimType-&gt;authClass</code></td><td><code>Claim.type</code> → UM authorization class</td><td>Falls back to <code>outpatient</code></td></tr>
<tr><td><code>service-&gt;authType</code></td><td><code>Claim.item[0].productOrService</code> → <code>authType</code></td><td>Overridden by <code>Claim.subType</code>; falls back to <code>defaults.authType</code></td></tr>
<tr><td><code>service-&gt;treatmentType</code></td><td><code>Claim.item[0].productOrService</code> → <code>treatmentType</code></td><td>Falls back to <code>defaults.treatmentType</code></td></tr>
<tr><td><code>priority-&gt;authPriority</code></td><td><code>Claim.priority</code> → UM priority</td><td>Required — no mapping and no <code>unmapped</code> default fails delivery</td></tr>
<tr><td><code>pos-&gt;label</code></td><td><code>Claim.item[0].locationCodeableConcept</code> → place-of-service label</td><td>May depend on the resolved auth class via <code>dependsOn</code> on property <code>urn:prior-auth:um:authClass</code></td></tr>
<tr><td><code>careTeamRole-&gt;slot</code></td><td><code>Claim.careTeam.role</code> → <code>referred-by</code>, <code>referred-to</code>, <code>rendering</code>, <code>facility</code>, <code>admitting</code></td><td>Target system <code>urn:prior-auth:um:provider-slot</code></td></tr>
<tr><td><code>providerNpi-&gt;gcId</code></td><td>NPI → the UM system's internal provider id</td><td>Falls back to the NPI when unmapped</td></tr>
<tr><td><code>decisionStatus-&gt;reviewAction</code></td><td>UM decision status → X12 005010/306 <code>reviewAction</code></td><td>Falls back to <code>A4</code> (Pended)</td></tr>
</tbody>
</table>

A `ConceptMap` group may declare `unmapped` with `mode: "fixed"` to supply a default target. Targets with equivalence `unmatched` or `disjoint` are ignored.

### The number a UM system gives a request

A `pas-passthrough` UM system answers a delivery with a `ClaimResponse`, and Payerbox keeps one number from it: the number an update or a cancel of the same authorization is sent with, and the one the [status refresh on `$inquire`](../../prior-auth/um-integration.md#status-refresh-on-inquire) asks by. `pas.requestIdentifierSystem` says which element of the answer that number is.

<table>
<colgroup>
<col style="width: 30%"><col style="width: 70%">
</colgroup>
<thead>
<tr><th><code>pas.requestIdentifierSystem</code></th><th>The number</th></tr>
</thead>
<tbody>
<tr><td>Named</td><td>The identifier of that system on the UM system's <code>ClaimResponse</code>, and nothing else. A <code>preAuthRef</code> on the same answer does not replace it</td></tr>
<tr><td>Absent</td><td>The <code>preAuthRef</code>; without one, the identifier typed <code>authorization ID</code>; without one, the first identifier</td></tr>
</tbody>
</table>

Name the system when the UM system finds a request by a number of its own that is not the first identifier of its answer, or when it sends a `preAuthRef` it does not take inquiries by.

The system is compared as written: a trailing `/` makes it another system. Spaces around the configured value are not part of it, and an identifier whose value is blank is not a number.

An answer without an identifier of the named system has no number. Payerbox does not fall back to another element:

- the delivery keeps the id of the UM system's `ClaimResponse` in its place;
- the status refresh does not ask the UM system, and `Claim/$inquire` answers from the stored `ClaimResponse`.

So a system the UM system does not send turns the refresh off for this config: every `Claim/$inquire` keeps answering `queued` until a decision arrives another way. The config stays `ready`, and `GET /health` shows nothing.

## Examples

{% tabs %}
{% tab title="pas-passthrough" %}

```json
{
  "resourceType": "UMTenantConfig",
  "id": "payer-1-um",
  "connector": "pas-passthrough",
  "services": {
    "conceptMap": "http://payer-1.example.org/ConceptMap/um-route",
    "code": "payer-1-um"
  },
  "endpoint": {
    "baseUrl": "https://um.example.org/fhir",
    "timeoutMs": 30000,
    "retry": { "maxAttempts": 5, "backoffSeconds": [30, 120, 600, 1800] },
    "auth": {
      "type": "oauth2-client-credentials",
      "tokenUrl": "https://um.example.org/auth/token",
      "clientIdEnv": "UM_PAYER1_CLIENT_ID",
      "clientSecretEnv": "UM_PAYER1_CLIENT_SECRET",
      "scopeEnv": "UM_PAYER1_SCOPE"
    }
  },
  "pas": {
    "baseUrl": "https://um.example.org/fhir/pas",
    "operations": [
      { "name": "submit", "url": "https://submit.example.org/fhir/claim/$submit" }
    ],
    "requestIdentifierSystem": "https://um.example.org/request-number"
  },
  "dtr": {
    "baseUrl": "https://um.example.org/fhir/dtr",
    "canonicalPrefixes": ["http://um.example.org/Questionnaire/"]
  },
  "crd": { "questionnaire": "http://um.example.org/Questionnaire/general-prior-auth" },
  "insurerReference": "Organization/payer-1",
  "inquireRefresh": true
}
```

This UM system is reached by the service codes that name `payer-1-um` in the plan's route map, rather than by `Claim.insurer`. It serves PAS under `/fhir/pas` but answers `$submit` on another host, finds a request by the identifier of its `request-number` system, has its own DTR endpoint, and has no CRD service — so the orders it reviews are answered locally with the questionnaire above.

{% endtab %}
{% tab title="guidingcare" %}

```json
{
  "resourceType": "UMTenantConfig",
  "id": "payer-2-guidingcare",
  "connector": "guidingcare",
  "insurer": {
    "reference": "Organization/payer-2",
    "identifier": { "system": "http://hl7.org/fhir/sid/us-npi", "value": "9999999953" },
    "otherIdentifier": [
      { "system": "http://payer-2.example.net/payer-id", "value": "PAYER2" }
    ]
  },
  "endpoint": {
    "baseUrl": "https://um-gateway.example.net/epa",
    "timeoutMs": 90000,
    "retry": { "maxAttempts": 5, "backoffSeconds": [30, 120, 600, 1800] },
    "auth": {
      "type": "oauth2-client-credentials",
      "tokenUrl": "https://login.example.net/oauth2/v2.0/token",
      "clientIdEnv": "UM_PAYER2_CLIENT_ID",
      "clientSecretEnv": "UM_PAYER2_CLIENT_SECRET",
      "scopeEnv": "UM_PAYER2_SCOPE"
    },
    "headers": [
      { "name": "ocp-apim-subscription-key", "valueEnv": "UM_PAYER2_SUBSCRIPTION_KEY" },
      { "name": "tenant-id", "value": "payer-2-tenant" }
    ]
  },
  "insurerReference": "Organization/payer2.example.net",
  "defaults": {
    "authRequester": "CONTRACTED PROVIDER",
    "authType": "Durable Medical Equipment Medicaid (MLTC)",
    "treatmentType": "Durable Medical Equipment"
  },
  "requiredSupplemental": [{ "name": "AOR on File?", "value": "Yes" }],
  "lobBenId": { "identifierSystem": "https://example.net/lobBenID" },
  "conceptMaps": [
    { "name": "claimType->authClass", "reference": "ConceptMap/um-payer2-authclass" },
    { "name": "priority->authPriority", "reference": "ConceptMap/um-payer2-authpriority" },
    { "name": "pos->label", "reference": "ConceptMap/um-payer2-pos" },
    { "name": "careTeamRole->slot", "reference": "ConceptMap/um-payer2-provider-roles" },
    { "name": "providerNpi->gcId", "reference": "ConceptMap/um-payer2-provider-npi" },
    { "name": "decisionStatus->reviewAction", "reference": "ConceptMap/um-payer2-reviewaction" }
  ],
  "inquireRefresh": false,
  "passThroughExtensions": false
}
```

{% endtab %}
{% endtabs %}

### A reviewer that depends on the diagnosis

One service can belong to one reviewer with a diagnosis and to another without it: a drug the plan reviews itself, and a UM system reviews when it is requested for cancer. The map says so on the target, with `dependsOn`:

```json
{
  "code": "J9000",
  "target": [
    { "code": "payer-1-self", "equivalence": "equivalent" },
    {
      "code": "payer-1-um",
      "equivalence": "equivalent",
      "dependsOn": [
        {
          "property": "http://health-samurai.io/fhir/prior-auth/route-property/diagnosis",
          "value": "http://payer-1.example.org/ValueSet/oncology-diagnoses"
        }
      ]
    }
  ]
}
```

<table>
<colgroup>
<col style="width: 30%"><col style="width: 70%">
</colgroup>
<thead>
<tr><th><code>dependsOn</code></th><th>Means</th></tr>
</thead>
<tbody>
<tr><td><code>property</code></td><td>Always <code>http://health-samurai.io/fhir/prior-auth/route-property/diagnosis</code></td></tr>
<tr><td><code>system</code> and <code>value</code></td><td>One diagnosis: the code system (<code>http://hl7.org/fhir/sid/icd-10-cm</code>) and the code</td></tr>
<tr><td><code>value</code> alone</td><td>A list of diagnoses: the canonical URL of a <code>ValueSet</code> in the plan's Aidbox. Any diagnosis of the set satisfies it</td></tr>
</tbody>
</table>

- **The target for a diagnosis wins** over the target without `dependsOn`, when the request carries the diagnosis. Several `dependsOn` on one target all have to hold. Only a diagnosis is read: a target that names a diagnosis and another property is not followed, and requests for that code are refused.
- **A code with targets for a diagnosis also needs one target without `dependsOn`**: the reviewer of a request with another diagnosis, or with none. Without it, requests for that code are refused; the rest of the map keeps working.
- **Two targets that hold for one request must name the same reviewer.** Otherwise that request is refused.
- **An ICD-10-CM code is compared without its dot and without regard to case**, so `C50.911` and `C50911` are one diagnosis.
- **A `ValueSet` has to hold its codes**: in `compose.include.concept`, or in the `expansion` stored with it. A set defined by a filter, by a whole code system or by another `ValueSet` is read from its expansion only, so store such a set expanded; nothing is expanded for you. An expansion that is one page of a longer one (`total` greater than the entries it holds, or an `offset`) is not read. A set that is missing or cannot be listed refuses the requests for that code. The set is read together with the map, so an edit takes effect within the map's refresh interval.

Where the diagnosis of a request is read:

<table>
<colgroup>
<col style="width: 20%"><col style="width: 80%">
</colgroup>
<thead>
<tr><th>Step</th><th>The diagnosis</th></tr>
</thead>
<tbody>
<tr><td>PAS</td><td><code>Claim.diagnosis</code>: the entries a line names in <code>diagnosisSequence</code>, or all of them for a line that names none</td></tr>
<tr><td>CRD</td><td>The order's <code>reasonCode</code>, and the <code>Condition</code> its <code>reasonReference</code> names: in the hook's context or prefetch, else among the resources Payerbox already holds, else fetched from the EHR's <code>fhirServer</code> when the hook names one</td></tr>
<tr><td>DTR</td><td>The order's <code>reasonCode</code>, and the <code>Condition</code> its <code>reasonReference</code> names among the resources Payerbox already holds, which is where an earlier CRD hook left it</td></tr>
</tbody>
</table>

An order or a line with no diagnosis takes the target without `dependsOn`.

A `Condition` that Payerbox already holds is read by its id, and only where it can change the answer:

- only for an order whose code has a target for a diagnosis in the route map. An order the map always sends one way is answered without the read;
- not for a DTR call that names a questionnaire a reviewer owns (`dtr.canonicalPrefixes`): the questionnaire decides by itself;
- a `Condition` recorded for another patient than the order's is not that order's diagnosis.

A `Condition` that is not there is a diagnosis nobody stated. One that cannot be read refuses the hook or the call: with `transient` when the read may succeed later, and with `exception` ("the application is not permitted to read Condition") when the client the prior-auth service uses on the plan's Aidbox has no `read` on `Condition`. A deployment that narrows that client's access has to keep `read` on `Condition` and the search of `ValueSet`.

A PAS update that changes only the diagnosis of a line is checked like one that changes its code, when the line's code has a target for a diagnosis: if the line would now belong to another reviewer, the update is refused with `422` `business-rule`, and the text names the code, the diagnosis and the reviewer it would go to:

```
This update adds or changes services so that another system reviews them (J9000 with C61 -> payer-1-um); the authorization is at payer-1-self. Submit a new request instead
```

A corrected diagnosis on a line whose code the map does not route by diagnosis is not a change of route, and the update is taken.

## Readiness

Each config is `ready`, `stale` or `invalid`. A config that was never valid in the running service is `invalid` and excluded from routing on every step, CRD and DTR included: its payer's submissions are stored and returned as `queued`, but never delivered. A config that was valid and is edited into an invalid one is `stale` instead: the edit does not take effect, the last valid version keeps serving on every step, and `gaps` names what is wrong with the stored one. A restart drops a stale config from routing. Check `GET /health`:

```json
{
  "um": {
    "tenants": {
      "payer-1-um": { "status": "ready", "gaps": [], "warnings": [] },
      "payer-2-guidingcare": {
        "status": "invalid",
        "gaps": ["env UM_PAYER2_CLIENT_SECRET not set", "ConceptMap/um-payer2-pos not found"],
        "warnings": []
      }
    },
    "readFailing": false,
    "degraded": true
  }
}
```

`degraded` is `true` when any config is `stale` or `invalid`, or when the configs cannot be read from Aidbox (`readFailing`; the service then keeps the configs of its last successful read and does not see edits). `ok` stays `true`. The configs are read about once a minute, so `readFailing` can lag an outage by up to a minute either way. A service that starts while the read fails has no earlier read to keep: `tenants` is empty and every request is the payer's own until a read works.

### Refused when written

Some mistakes never reach the registry: Aidbox refuses the write with `422` and an `OperationOutcome` (`constraint-error`) that names the rule. This holds for every way of writing the resource: a create, an update, a patch, an entry of a transaction.

A value outside its list:

<table>
<colgroup>
<col style="width: 40%"><col style="width: 60%">
</colgroup>
<thead>
<tr><th>Element</th><th>Values</th></tr>
</thead>
<tbody>
<tr><td><code>connector</code></td><td><code>guidingcare</code>, <code>pas-passthrough</code></td></tr>
<tr><td><code>endpoint.auth.type</code></td><td><code>oauth2-client-credentials</code>, <code>api-key</code>, <code>none</code></td></tr>
<tr><td><code>steps.crd.mode</code></td><td><code>proxy</code>, <code>static</code>, <code>none</code></td></tr>
<tr><td><code>steps.dtr.mode</code></td><td><code>proxy</code>, <code>payer</code></td></tr>
<tr><td><code>steps.pas.decision</code></td><td><code>subscription</code>, <code>inquire</code></td></tr>
<tr><td><code>steps.pas.accepts</code></td><td><code>update</code>, <code>cancel</code>, <code>attachment</code>, <code>none</code></td></tr>
</tbody>
</table>

The values are matched as written: `Proxy` and `none ` (with a space) are outside the list. For a list the `OperationOutcome` names the element, for example `UMTenantConfig.steps.pas.accepts[1]`.

A step named without what it needs:

- `steps.crd.mode` `proxy` without `crd.baseUrl`, or `static` without `crd.questionnaire`;
- `steps.dtr.mode` `proxy` without `dtr.baseUrl`;
- `steps.pas.decision` `subscription` without `notification.clientId`;
- `steps.pas.accepts` with `none` beside another operation.

For these the `OperationOutcome` names the rule in `diagnostics`, for example `steps.dtr.mode proxy needs dtr.baseUrl`.

An insurer identifier in another shape:

- an `insurer.otherIdentifier` entry without `system` or without `value`, or `insurer.otherIdentifier` written as one object and not as a list;
- `insurer.identifier` written as a list: it holds one identifier, the rest go to `insurer.otherIdentifier`;
- an element other than `system` and `value` in either, such as `type`.

The check is made on the write alone. A config Aidbox already holds is read and served as it is, whatever it contains, and is judged by the registry as described below. A script that writes the same config again at every rollout fails on a config that breaks a rule.

### What the registry finds

In the table below a gap makes a config `invalid` when it was never valid in the running service, and `stale` when it was. A condition that Aidbox refuses when the config is written is listed too: it can still be found in a config Aidbox already held.

<table>
<colgroup>
<col style="width: 50%"><col style="width: 50%">
</colgroup>
<thead>
<tr><th>Condition</th><th>Effect</th></tr>
</thead>
<tbody>
<tr><td>Environment variable named by <code>clientSecretEnv</code>, <code>valueEnv</code> or a header <code>valueEnv</code> not set</td><td>Gap — invalid</td></tr>
<tr><td>Referenced <code>ConceptMap</code> missing or not compilable</td><td>Gap — invalid</td></tr>
<tr><td><code>steps.pas.accepts</code> naming an operation the connector cannot carry</td><td>Gap — invalid</td></tr>
<tr><td><code>insurerReference</code> blank</td><td>Gap — invalid</td></tr>
<tr><td><code>oauth2-client-credentials</code> with neither <code>clientId</code> nor <code>clientIdEnv</code></td><td>Gap — invalid</td></tr>
<tr><td><code>connector</code> unknown</td><td>Gap — invalid</td></tr>
<tr><td>A <code>steps</code> mode outside its list; <code>proxy</code> without the leg's <code>baseUrl</code>; <code>static</code> without <code>crd.questionnaire</code></td><td>Gap — invalid</td></tr>
<tr><td><code>steps.pas.decision</code> <code>subscription</code> without <code>notification.clientId</code></td><td>Gap — invalid: nothing could deliver the decision</td></tr>
<tr><td><code>steps.pas.accepts</code> with <code>none</code> beside another value</td><td>Gap — invalid</td></tr>
<tr><td><code>services</code> present without <code>services.code</code></td><td>Warning — config stays ready, but nothing is routed to it by service code</td></tr>
<tr><td><code>services.conceptMap</code> not readable</td><td>Warning — config stays ready; routing by code starts working once the map is there</td></tr>
<tr><td><code>defaults.authRequester</code> absent</td><td>Warning — config stays ready; delivery fails unless the request supplies the value</td></tr>
</tbody>
</table>

Gaps found at delivery time rather than at load time (for example a `Coverage` without the `lobBenId` identifier system) fail that Task and are recorded in `ClaimResponse.error[]`.

{% hint style="info" %}
Header and auth values are read from the environment of the Prior Auth service. Adding a new environment variable requires a restart; changing anything inside the resource does not.
{% endhint %}
