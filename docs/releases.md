---
description: "Notable changes across Payerbox: the Interop APIs, the Prior Auth (ePA) APIs, and the FHIR App Portal."
---

# Releases

This page tracks notable changes across Payerbox: the Interop APIs, the Prior Auth (ePA) APIs, and the FHIR App Portal. Releases are listed newest first. The apps run on an Aidbox FHIR server; each component heading links to its image on Docker Hub.

## November 2026 (`2611`)

- Published the [Prior Auth Integration Guide](prior-auth/integration-guide.md) for EHR and prior authorization systems connecting to CRD, DTR, and PAS.

### Interop APIs [`2611`](https://hub.docker.com/r/healthsamurai/interop)

**Payer-to-Payer client**

- Payerbox can now act as the requesting plan. The P2P client retrieves a member's history from previous and concurrent plans with `$bulk-member-match` and `$davinci-data-export`, keeps the received files in your storage, and imports the data into your FHIR server. It requires additional configuration: [contact us](https://www.health-samurai.io/docs/aidbox/overview/contact-us#where-can-i-ask-questions-or-get-help) to enable it. See [Payerbox as the requesting plan](interop-apis/payer-to-payer.md#payerbox-as-the-requesting-plan-client).
- The P2P exchange page shows progress, matching results, and errors. **Retry** repeats failed processing, and **Request again** starts a new retrieval of the member's history. See [Exchange monitoring and follow-up](interop-apis/payer-to-payer.md#exchange-monitoring-and-follow-up).

**Provider Access**

- [`$provider-member-match`](api-reference/operations/provider-member-match.md) validates requests against the [`$provider-member-match` profiles](api-reference/implementation-guides.md#provider-member-match-profiles) and rejects a non-conforming request with `422` (see the [kick-off example](api-reference/operations/provider-member-match.md#kick-off)).
- `MatchedMembers` is always returned, even when no member matched. See the [output example](api-reference/operations/provider-member-match.md#output-download).
- A member goes to `NonMatchedMembers` when its treatment attestation `Consent` is not an active permit in force now, or does not name both the member and the caller's organization. See [Matching behavior](api-reference/operations/provider-member-match.md#matching-behavior).

**Payer-to-Payer and Provider Access**

- [`$bulk-member-match`](api-reference/operations/bulk-member-match.md#matching-behavior) links the persisted `Consent` to local `Organization` resources by identifier, so a `Consent` naming payers by NPI only no longer leaves `payertopayer` exports empty.
- A member matches only on demographics plus the member ID on their Coverage; demographics alone no longer match. See [Matching behavior](api-reference/operations/provider-member-match.md#matching-behavior).
- B2B clients no longer need an `AccessPolicy` of their own, and the Interop APIs no longer grant them the native `Group/{id}/$export`. Delete any `AccessPolicy` you created for them: it still grants the native export and bypasses the export filters. See [Access for B2B clients](api-reference/authentication.md#access-for-b2b-clients).
- A B2B client reads and exports only the Groups of its own organization; other Groups return `403`. See [Auth](api-reference/operations/davinci-data-export.md#auth) and the [kick-off example](api-reference/operations/davinci-data-export.md#kick-off).
- [`$davinci-data-export`](api-reference/operations/davinci-data-export.md) without `_type` exports only the US Core types and `ExplanationOfBenefit` that the token's scope allows; a `_type` naming any other type is rejected with `400`. See [Provider Access and Payer-to-Payer scopes](api-reference/authentication.md#provider-access-and-payer-to-payer-scopes).
- [Export tracking](api-reference/operations/davinci-data-export.md#export-tracking) is written when the export completes, not at kick-off.
- Consent periods given as a year or a year and month (`2026`, `2026-06`) are now supported.
- Behind a proxy that sets `X-Original-URI`, status and manifest URLs follow the URL the client called.
- Member matching and export tracking no longer misread results longer than one page when the Interop APIs cannot reach `BOX_WEB_BASE_URL`.
- Cancelling a member match task as it completes no longer loses the cancellation.

### Prior Auth (ePA) APIs [`2611`](https://hub.docker.com/r/healthsamurai/prior-auth)

**PAS**

- [`Claim/$submit`](api-reference/operations/claim-submit.md) rejects with `422` a request Bundle that carries a `ClaimResponse` or a `Task` reserved for Payerbox.
- Under PAS 2.1.0, an update can itself be updated or cancelled, and a resent update or cancel returns the existing `ClaimResponse`. See [Update flow](api-reference/operations/claim-submit.md#update-flow) and the [update example](api-reference/operations/claim-submit.md#update).
- [`Claim/$inquire`](api-reference/operations/claim-inquire.md) finds the request by `Claim.identifier` as well as by `Claim.id`.
- [`$submit-attachment`](api-reference/operations/submit-attachment.md) with the `TrackingId` of an updated request applies to the authorization's `ClaimResponse`. See the [example](api-reference/operations/submit-attachment.md#example).

**UM integration**

- Under PAS 2.1.0, UM decisions on updates and cancels now reach the authorization's `ClaimResponse`.
- Updates and cancels go to the UM system that holds the authorization; `Claim/$submit` rejects them with `422` if the authorization was never delivered. See [Delivery lifecycle](prior-auth/um-integration.md#delivery-lifecycle).
- `Claim/$submit` rejects with `422` an update or cancel of an authorization delegated through `pas-passthrough` when its `Claim.identifier` lacks `system` or `value`. See [Choosing a connector](prior-auth/um-integration.md#choosing-a-connector).
- A request saved by `Claim/$submit` but not queued for delivery is now picked up by the delivery worker.

### FHIR App Portal [`2611`](https://hub.docker.com/r/healthsamurai/fhir-app-portal)

**Admin Portal**

- Single-organization deployments open on a home page with **Needs your attention**, **Find a member**, and **Recent changes**.
- The single-organization menu no longer has **Organization**; its tabs moved to **Settings**, **Members**, **Data sharing**, and **Audit logs**.
- **Settings → Portal Settings → API Documentation URL** replaces the built-in API documentation with your own link.
- App review shows an error when **Approve** or **Decline** fails. See [Approve or Decline](fhir-app-portal/admin-portal.md#approve-or-decline).

**Member consent**

- In single-organization deployments, consent settings moved to **Data sharing → Consent** and **Data sharing → Payer-to-Payer plans**. See [Consent Settings](fhir-app-portal/consent-settings.md).

**Developer Portal**

- **Submit for Review** asks for confirmation, and the SMART app page shows the **Authorize URL** and **Token URL**. See [SMART App](fhir-app-portal/smart-app.md).

**SMART on FHIR access**

- Apps with `patient/` scopes can no longer read `Account`, `AuditEvent`, `Group`, `List`, or `Person`. Requires Aidbox `2611`, the updated init bundles, and `BOX_SECURITY_SMART_PATIENT_COMPARTMENT=http://smartbox.hs/CompartmentDefinition/smart-patient` on the admin and developer Aidbox. See [Scopes](api-reference/authentication.md#scopes).

## October 2026 (`2610`)

### Interop APIs [`2610`](https://hub.docker.com/r/healthsamurai/interop)

**Provider Access**

- [`$provider-member-match`](api-reference/operations/provider-member-match.md) now recognizes `IDSCL` opt-outs.
- Member matching and [export tracking](api-reference/operations/davinci-data-export.md#export-tracking) now ignore opt-outs that have expired or have not started.

### Prior Auth (ePA) APIs [`2610`](https://hub.docker.com/r/healthsamurai/prior-auth)

**PAS**

- Files attached inside a submitted questionnaire can now be stored in S3 instead of inside the request, and attachments can be sent as a link instead of the file itself. Set `SUBMIT_ATTACHMENT_OFFLOAD_QUESTIONNAIRE_RESPONSE=true` and `SUBMIT_ATTACHMENT_ACCEPT_URL=true` to enable them (off by default). See [`$submit-attachment`](api-reference/operations/submit-attachment.md).

**CRD**

- Lenient validation is now split in two. `FHIR_VALIDATION_LENIENT` still relaxes minor data mismatches. Accepting references to records Payerbox can't find now needs a separate setting, `FHIR_VALIDATION_LENIENT_REFERENCES=true`. If you relied on the old behavior, set both. See [CRD validation strictness](prior-auth/crd.md#validation-strictness).

### FHIR App Portal [`2610`](https://hub.docker.com/r/healthsamurai/fhir-app-portal)

**Member consent**

- The **Data sharing** page was redesigned: each choice is a card that shows its current state and opens its form in place, one at a time. See [Consent Panel](fhir-app-portal/member-portal/consent-panel.md).
- Completing the forms as an authorized representative is opt-in per deployment: set `MEMBER_CONSENT_REPRESENTATIVES_ENABLED=true` on the portal backend. Off by default: members complete the forms themselves, representative submissions and document uploads are refused, and Member Details shows no reviews. In `2609` it was always on. See [Authorized representatives](fhir-app-portal/member-portal/consent-panel.md#authorized-representatives) and [Consent Reviews](fhir-app-portal/consent-reviews.md).
- **Settings → Consent** was rebuilt for the plan administrator: one card holds the plan, the date Payer-to-Payer permissions end, and whether members can exclude sensitive records; an administrator whose plan is not in Aidbox yet can add it from the picker with a NAIC company code or a TIN. See [Consent Settings](fhir-app-portal/consent-settings.md).
- Other health plans that members can pick on the Payer-to-Payer form are registered by NAIC company code or TIN instead of NPI.

**MPF pipeline**

- The Bundle `entry.fullUrl` base is an admin setting in **Settings → MPF**, saved with the publications; unset, it resolves to the admin Aidbox public URL plus `/fhir`. With no publications saved, nothing is published. See [MPF Publications](fhir-app-portal/mpf-publications.md).

## September 2026 (`2609`)

- The [Data Integration Reference](data-integration/README.md) adds four feeds: [Claims](data-integration/carin-bb/README.md) (CARIN BB 2.1.0), [Prior Authorizations](data-integration/prior-auth/README.md) (PDex 2.1.0), [Drug Formulary](data-integration/drug-formulary/README.md) (PDex US Drug Formulary 2.1.0), and [Member Consent](data-integration/consent/README.md).

### Interop APIs [`2609`](https://hub.docker.com/r/healthsamurai/interop)

**Payer-to-Payer and Provider Access**

- In the `MatchedMembers` Group returned by [`$bulk-member-match`](api-reference/operations/bulk-member-match.md), each member links to the Patient the requesting payer submitted, carried in `Group.contained[]`. See the [output example](api-reference/operations/bulk-member-match.md#output-download).
- Submitted Patients contained in [`$bulk-member-match`](api-reference/operations/bulk-member-match.md) and [`$provider-member-match`](api-reference/operations/provider-member-match.md) results now have the ids `submitted-1`, `submitted-2`, … (previously `1`, `2`, …) and no `meta.versionId`, `meta.lastUpdated`, or `meta.security`.

**Deployment**

- At startup, the Interop APIs wait up to 10 minutes for their registration in Aidbox (previously about 30 seconds) and open the HTTP port only after it succeeds. See [Deploy](run-payerbox/deploy.md).

### Prior Auth (ePA) APIs [`2609`](https://hub.docker.com/r/healthsamurai/prior-auth)

**PAS**

- With `PAS_PERSIST_INQUIRIES=true`, each successful [`Claim/$inquire`](api-reference/operations/claim-inquire.md) is recorded as an `AuditEvent`. Off by default. See [Recording inquiry exchanges](prior-auth/pas.md#recording-inquiry-exchanges).
- The UM delivery worker checks for retries with one search every 60 seconds instead of three searches every 15 seconds, which reduces audit log volume.

**UM integration**

- The `guidingcare` connector is scheduled for deprecation. See [Choosing a connector](prior-auth/um-integration.md#choosing-a-connector).

**CRD**

- The Coverage Information system action now references the Coverage entry of a Bundle-valued `prefetch.coverage` instead of the first entry in the Bundle. Also in `2608.3`. See [System actions](prior-auth/crd.md#system-actions).

**Analytics**

- [PAS Metrics](analytics/pas-metrics.md) 0.1.9 adds Metric 3 and the query bucket of Metric 2, counted from the inquiry records enabled by `PAS_PERSIST_INQUIRIES`. See [Large audit logs](analytics/pas-metrics.md#large-audit-logs) for the index to create on large deployments.

### FHIR App Portal [`2609`](https://hub.docker.com/r/healthsamurai/fhir-app-portal)

**Member consent**

- On a new **Data sharing** page, members opt out of [Provider Access](interop-apis/provider-access.md#consent-model) or opt in to [Payer-to-Payer](interop-apis/payer-to-payer.md#consent) exchange. Each choice is made by the member or an authorized representative and saved as a `Consent`. See [Consent Panel](fhir-app-portal/member-portal/consent-panel.md) and the [Consent](api-reference/resources/consent.md) resource reference.
- A representative's choice that widens sharing waits for an administrator's approval on the member's details page. See [Consent Reviews](fhir-app-portal/consent-reviews.md).
- **Settings → Consent** configures the plan Organization, how long Payer-to-Payer authorizations stay valid, the non-sensitive-only option, and the list of previous payers. See [Consent Settings](fhir-app-portal/consent-settings.md).

**Admin Portal**

- **Settings → Theme → Font** sets a custom font for the Admin Portal, the Developer Portal, and the login page.

## August 2026 (`2608`)

- Published the [Data Integration Reference](data-integration/README.md): the inbound data contract for 24 [USCDI v3.1 datasets](data-integration/uscdi/README.md) mapped to US Core 6.1.0 and 4 [Provider Directory datasets](data-integration/provider-directory/README.md) mapped to Plan-Net 1.2.0, each with a downloadable CSV template. Coded columns link to their value sets, e.g. [OMB Ethnicity Categories ValueSet](https://healthsamurai.github.io/fhir-valueset-viewer/#url=http://hl7.org/fhir/us/core/ValueSet/omb-ethnicity-category).
- Payerbox now targets CARIN BB 2.1.0 and PDex Plan-Net 1.2.0 (previously 2.0.0 and 1.1.0). CARIN BB 2.1.0 adds the Non-Financial Basis profiles used by the Payer-to-Payer and Provider Access exports. See [Implementation Guides](api-reference/implementation-guides.md).

### Interop APIs [`2608`](https://hub.docker.com/r/healthsamurai/interop)

**Payer-to-Payer and Provider Access**

- [`$davinci-data-export`](api-reference/operations/davinci-data-export.md) accepts kick-off parameters on the query string (`POST Group/{id}/$davinci-data-export?_type=Patient&_until=<instant>`) and rejects with `400` an inverted `_since`/`_until` window. 
- [`$bulk-member-match`](api-reference/operations/bulk-member-match.md) and [`$provider-member-match`](api-reference/operations/provider-member-match.md) no longer fail when a `MemberBundle` references resources that exist only on the requesting side (`Coverage.beneficiary`, `Consent.patient`, `Consent.sourceReference`). Requires `BOX_FHIR_VALIDATION_SKIP_REFERENCE=true` on Aidbox; see [Deploy](run-payerbox/deploy.md).

### Prior Auth (ePA) APIs [`2608`](https://hub.docker.com/r/healthsamurai/prior-auth)

**PAS**

- Updates to a denied prior authorization are rejected regardless of how the UM system wrote the decision back. See [Update flow](api-reference/operations/claim-submit.md#update-flow).
- [`$submit-attachment`](api-reference/operations/submit-attachment.md) sets `supportingInfo.category` from the PAS `PASTempCodes` code system. The previous `PASSupportingInfoType` system URL does not exist in the IG and failed terminology validation.

**CRD**

- When the decision service cannot determine coverage for an order, the [`order-sign`](api-reference/operations/cds-hook-order-sign.md), [`order-dispatch`](api-reference/operations/cds-hook-order-dispatch.md), and [`appointment-book`](api-reference/operations/cds-hook-appointment-book.md) hook responses now include a Coverage Information system action in addition to the explanatory card: the draft order is annotated with `covered=conditional`, `info-needed=OTH`, and a human-readable reason. Da Vinci CRD 2.1.0 requires a coverage assertion on these hooks even when coverage cannot be determined. [`order-select`](api-reference/operations/cds-hook-order-select.md) responses are unchanged and return the card only.

**Analytics**

- The PAS metrics package is now published for download (`io.healthsamurai.pas-metrics` 0.1.6). An Aidbox Notebook that charts each metric is published beside it. See [PAS Metrics](analytics/pas-metrics.md).

### FHIR App Portal [`2608`](https://hub.docker.com/r/healthsamurai/fhir-app-portal)

**MPF pipeline**

- The directory is published per contract year: `InsurancePlan.period` carries the published year, and providers not in network during that year are excluded. See [MPF Publications](fhir-app-portal/mpf-publications.md).
- Network scope is derived from the configured plans: admins configure `InsurancePlan` ids only, and the in-scope network `Organization` ids are taken from each plan's `network[]` on every run. The **Network Organization IDs** setting was removed from **Settings → MPF**; previously stored values are ignored.

## July 2026 (`2607`)

### Interop APIs [`2607`](https://hub.docker.com/r/healthsamurai/interop)

**Payer-to-Payer and Provider Access**

- [`$davinci-data-export`](api-reference/operations/davinci-data-export.md) now removes remittance and enrollee cost-sharing data from exported `ExplanationOfBenefit` and `Coverage` resources. All money elements are removed including totals, payments, benefit balances, item/detail/subdetail/addItem prices and amounts, adjudication amounts, `costToBeneficiary`, and `subrogation` while clinical and administrative content, extensions, and contained resources are retained.

### Prior Auth (ePA) APIs [`2607`](https://hub.docker.com/r/healthsamurai/prior-auth)

**PAS**

- Prior authorization requests can now be routed to an external utilization management (UM) system according to `Claim.insurer`. The `pas-passthrough` connector forwards requests to any conformant Da Vinci PAS delegate, using its `Claim/$submit` and `Claim/$inquire` endpoints, preserving request identifiers and preventing duplicate submissions during retries. Configure the delivery path with [`UMTenantConfig`](api-reference/configuration-resources/um-tenant-config.md). See [UM System Integration](prior-auth/um-integration.md) and [PAS](prior-auth/pas.md).
- Added an integration with HealthEdge GuidingCare for PAS decisioning. The `guidingcare` connector uses GuidingCare's REST API and payer-configured `ConceptMap` crosswalks to translate requests and decisions. See [UM System Integration](prior-auth/um-integration.md#choosing-a-connector) and [`UMTenantConfig`](api-reference/configuration-resources/um-tenant-config.md).
- Configurable lenient FHIR validation can treat display-name and referenced-resource profile mismatches as warnings. Structural, profile, and missing-reference errors remain blocking. See [PAS validation strictness](prior-auth/pas.md#validation-strictness).

**CRD**

- Configurable lenient FHIR validation can tolerate hook-context references that exist only in the EHR and cannot be resolved by Payerbox. See [CRD validation strictness](prior-auth/crd.md#validation-strictness).

**Analytics**

- The PAS metrics SQL-on-FHIR package (`io.healthsamurai.pas-metrics` 0.1.2) is available on request. Contact us to receive the package, which includes 10 `ViewDefinition` resources and 15 `Library` resources implementing metrics suggested by the PAS Implementation Guide. See [Analytics](analytics/README.md), [flat views](analytics/flat-views.md), and [SQL on FHIR data](analytics/sql-on-fhir.md).

### FHIR App Portal [`2607`](https://hub.docker.com/r/healthsamurai/fhir-app-portal)

- MPF pipeline configuration supports publishing the provider-directory `index.json` file. See [MPF Pipeline](run-payerbox/provider-directory-pipeline.md) and the [MPF endpoint reference](api-reference/operations/mpf-pipeline-api.md).
- The app-detail page now includes a **Policies and legal links** card for the developer's privacy policy and terms of service. Missing values are marked **Not provided**, and apps requesting patient data without a privacy policy display a warning. See [Admin Portal](fhir-app-portal/admin-portal.md).
- When declining an app, an administrator can add a free-text note alongside the preset reason; developers see both on the declined app. See [Admin Portal](fhir-app-portal/admin-portal.md).

## June 2026 (`2606`)

A new `payerbox` umbrella Helm chart deploys the full stack (portals, Interop APIs, Prior Auth, and Aidbox) to Kubernetes. See [Deploy](run-payerbox/deploy.md).

### Interop APIs [`2606`](https://hub.docker.com/r/healthsamurai/interop)

**Payer-to-Payer**

- [`$bulk-member-match`](api-reference/operations/bulk-member-match.md) authenticates the calling payer via UDAP (B2B). See [Authentication](api-reference/authentication.md).
- [`$davinci-data-export`](api-reference/operations/davinci-data-export.md) adds the `payertopayer` export type for Payer-to-Payer exchange.

**Provider Directory**

- The CMS Medicare Plan Finder (MPF) provider-directory pipeline now runs its scope filters inside the `$export` query and gzip-compresses the export output. A runnable reference implementation is public in the [Aidbox examples](https://github.com/Aidbox/examples/tree/main/aidbox-features/medicare-plan-finder). See the [MPF Pipeline](run-payerbox/provider-directory-pipeline.md).

### Prior Auth (ePA) APIs [`2606`](https://hub.docker.com/r/healthsamurai/prior-auth)

**CRD**

- Upgraded to Da Vinci CRD 2.1.0. See [CRD](prior-auth/crd.md).
- When the decision service returns an error, Payerbox relays its HTTP status and surfaces the original error in the returned `OperationOutcome`.

**DTR**

- Upgraded to Da Vinci DTR 2.1.0. See [DTR](prior-auth/dtr/README.md).

**PAS**

- Upgraded to Da Vinci PAS STU 2.1.0, now the default. STU 2.0.1 remains selectable via the `PAS_IG_VERSION` environment variable. See [PAS](prior-auth/pas.md).
- [`Claim/$submit`](api-reference/operations/claim-submit.md) adds a ClaimResponse reference extension on the submitted Claim, linking it to the resulting ClaimResponse.
- `Claim/$submit` is idempotent on `Claim.identifier`: resubmitting a Claim whose identifier already exists returns the existing ClaimResponse and does not create a duplicate prior authorization.
- Under PAS 2.1.0, an updated prior authorization keeps a single ClaimResponse on the original Claim; `Claim/$submit` and [`Claim/$inquire`](api-reference/operations/claim-inquire.md) return it for any Claim in the update chain.

### FHIR App Portal [`2606`](https://hub.docker.com/r/healthsamurai/fhir-app-portal)

**Developer Portal**

- Register a backend (bulk data) service with a client secret (client-credentials), in addition to a JWKS URI. See [Backend Services](fhir-app-portal/backend-services.md).

**Admin Portal**

- Redesigned the app review card.

## May 2026 (`2605`)

### Interop APIs [`2605`](https://hub.docker.com/r/healthsamurai/interop)

**Provider Access**

- Added the [`$provider-member-match`](api-reference/operations/provider-member-match.md) operation: asynchronous demographic matching with treatment attestation and opt-out consent checks. See [Provider Access](interop-apis/provider-access.md).
- Added the [`$davinci-data-export`](api-reference/operations/davinci-data-export.md) operation: an asynchronous FHIR Bulk Data export over a member `Group`, used by Provider Access.

**Payer-to-Payer**

- Added the [`$bulk-member-match`](api-reference/operations/bulk-member-match.md) operation: asynchronous demographic matching with mandatory per-member HRex consent opt-in, returning matched, non-matched, and consent-constrained result buckets. See [Payer-to-Payer](interop-apis/payer-to-payer.md).

**Provider Directory**

- Added a CMS Medicare Plan Finder (MPF) provider-directory export (opt-in per deployment): builds the MPF provider feed and publishes a public index URL per Medicare Advantage contract and reporting year, designed to run on a daily schedule.

### Prior Auth (ePA) APIs [`2605`](https://hub.docker.com/r/healthsamurai/prior-auth)

**CDS Hooks**

- Added the [CDS Services discovery](api-reference/operations/cds-services-discovery.md) endpoint and the [`order-sign`](api-reference/operations/cds-hook-order-sign.md), [`order-select`](api-reference/operations/cds-hook-order-select.md), [`order-dispatch`](api-reference/operations/cds-hook-order-dispatch.md), and [`appointment-book`](api-reference/operations/cds-hook-appointment-book.md) hooks.
- Hooks can be enabled individually via the `CDS_ENABLED_HOOKS` setting.

**CRD**

- Custom-response mode (`CDS_DECISION_SERVICE_CUSTOM_RESPONSE`): the decision service returns simplified per-order decisions and Payerbox assembles the CDS Hooks–conformant response — a CRD STU2 `systemActions` array the EHR applies automatically, with cards kept informational.
- Required request headers can be enforced via `CDS_REQUIRED_HEADERS`. See [CRD](prior-auth/crd.md).

**DTR**

- DTR delivers coverage questionnaires and rules to the EHR or the SMART App via the [`$questionnaire-package`](prior-auth/dtr/aidbox-questionnaire-package.md) operation, with client-side FHIRPath prefill. See [DTR](prior-auth/dtr/README.md).

**PAS**

- Added the [`Claim/$submit`](api-reference/operations/claim-submit.md) (initial prior-authorization submission) and [`Claim/$inquire`](api-reference/operations/claim-inquire.md) (status check) operations. See [PAS](prior-auth/pas.md).
- Added the [`$submit-attachment`](api-reference/operations/submit-attachment.md) operation (Da Vinci CDeX) for attaching supporting clinical documents.
- Added asynchronous result delivery: completed decisions are delivered to the EHR as a PAS Response Bundle via a topic-based FHIR Subscription.
- When additional documentation is submitted via `$submit-attachment`, the prior authorization is re-queued for review (ClaimResponse disposition "Pending Review").

### FHIR App Portal [`2605`](https://hub.docker.com/r/healthsamurai/fhir-app-portal)

**Developer Portal**

- Register SMART apps with configurable scopes and supported search parameters, including DSI (decision-support intervention) transparency fields. See [SMART App](fhir-app-portal/smart-app.md).
- Register backend (system) services for the bulk data APIs; these clients authenticate with a customer-supplied `jwks_uri` (JWKS URL) rather than a client secret. See [Backend Services](fhir-app-portal/backend-services.md).

**Admin Portal**

- Enroll and manage members (patients) from the portal via a verification-email signup flow. See [Admin Portal](fhir-app-portal/admin-portal.md).
- Manage admin users: create, delete, reset passwords, and disable 2FA.
- Audit-event log viewer with search and detail, plus a PHI Access viewer scoped to SMART-app activity.
- Configurable portal branding and theming, configurable Terms of Service and Privacy Policy, configurable email provider, and single- and multi-organization support.

**FHIR App Gallery**

- Discover, launch, and test registered SMART apps. See [FHIR App Gallery](fhir-app-portal/member-portal/fhir-app-gallery.md).
- Patients can review their connected apps and revoke access.

**Security & Authentication**

- Multi-tenant deployments: host multiple organizations on one instance with per-organization data isolation, built on Aidbox OrgBAC. Org-scoped admins manage only their own organization.
- Role-based access control: admin, developer, and patient roles gate the Admin Portal, Developer Portal, and app gallery.
