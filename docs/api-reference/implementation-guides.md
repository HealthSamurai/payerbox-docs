# Implementation Guides

Payerbox implements the HL7 FHIR R4 base specification and a set of Implementation Guides recommended by CMS for CMS-0057-F and CMS-9115-F compliance.

CMS does not lock IG versions in regulation. The versions below match the [CMS APIs and Implementation Guides page](https://www.cms.gov/priorities/burden-reduction/overview/interoperability/implementation-guides-standards/application-programming-interfaces-apis-relevant-standards-implementation-guides-igs) as of this release.

## Base

| Standard | Version | Spec |
|---|---|---|
| HL7 FHIR | R4 (4.0.1) | [hl7.org/fhir/R4](https://hl7.org/fhir/R4/) |

## Authorization

| IG | Version | Spec | Used by |
|---|---|---|---|
| SMART App Launch | 2.2.0 | [hl7.org/fhir/smart-app-launch/STU2.2](https://hl7.org/fhir/smart-app-launch/STU2.2/) | Patient Access (member-authorized apps) |
| SMART Backend Services Authorization | 2.2.0 | [hl7.org/fhir/smart-app-launch/STU2.2/backend-services.html](https://hl7.org/fhir/smart-app-launch/STU2.2/backend-services.html) | Provider Access, Payer-to-Payer, PAS |

## Clinical data

| IG | Version | Spec | Used by |
|---|---|---|---|
| US Core | 6.1.0 | [hl7.org/fhir/us/core/STU6.1](https://hl7.org/fhir/us/core/STU6.1/) | USCDI v3 alignment, all clinical APIs |

## Patient Access and Payer-to-Payer

| IG | Version | Spec | Used by |
|---|---|---|---|
| CARIN Consumer-Directed Payer Data Exchange (Blue Button) | STU 2.1.0 | [hl7.org/fhir/us/carin-bb/STU2.1](https://hl7.org/fhir/us/carin-bb/STU2.1/) | Patient Access — claims and encounters |
| Da Vinci PDex | STU 2.1.0 | [hl7.org/fhir/us/davinci-pdex/STU2.1](https://hl7.org/fhir/us/davinci-pdex/STU2.1/) | Patient Access — clinical, prior-auth data; Provider Access; Payer-to-Payer |
| Da Vinci PDex, [`$provider-member-match` profiles](#provider-member-match-profiles) only | STU 2.2.0 | [hl7.org/fhir/us/davinci-pdex/STU2.2](https://hl7.org/fhir/us/davinci-pdex/STU2.2/) | Provider Access — member match request, attestation and result Groups |
| Da Vinci PDex US Drug Formulary | STU 2.1.0 | [hl7.org/fhir/us/davinci-drug-formulary/STU2.1](https://hl7.org/fhir/us/davinci-drug-formulary/STU2.1/) | Patient Access — formulary (MA-PD) |

## Provider Directory

| IG | Version | Spec | Used by |
|---|---|---|---|
| Da Vinci PDex Plan Net | STU 1.2.0 | [hl7.org/fhir/us/davinci-pdex-plan-net/STU1.2](https://hl7.org/fhir/us/davinci-pdex-plan-net/STU1.2/) | Provider Directory |

## Bulk export

| IG | Version | Spec | Used by |
|---|---|---|---|
| HL7 FHIR Bulk Data Access | 2.0.0 | [hl7.org/fhir/uv/bulkdata/STU2](https://hl7.org/fhir/uv/bulkdata/STU2/) | Provider Access, Payer-to-Payer (`Group/$export`) |

## Prior Authorization (ePA)

CMS recommends these IGs but does not mandate them. The regulation requires functional behavior; the IGs are the industry path of least resistance.

| IG | Version | Spec | Used by |
|---|---|---|---|
| Da Vinci Coverage Requirements Discovery (CRD) | STU 2.1.0 | [hl7.org/fhir/us/davinci-crd/STU2.1](https://hl7.org/fhir/us/davinci-crd/STU2.1/) | CRD |
| Da Vinci Documentation Templates and Rules (DTR) | STU 2.1.0 | [hl7.org/fhir/us/davinci-dtr/STU2.1](https://hl7.org/fhir/us/davinci-dtr/STU2.1/) | DTR |
| Da Vinci Prior Authorization Support (PAS) | STU 2.1.0 | [hl7.org/fhir/us/davinci-pas/STU2.1](https://hl7.org/fhir/us/davinci-pas/STU2.1/) | PAS |
| Da Vinci Clinical Data Exchange (CDex) | STU 2.1.0 | [hl7.org/fhir/us/davinci-cdex/STU2](https://hl7.org/fhir/us/davinci-cdex/STU2/) | PAS attachments (`$submit-attachment`) |
| CDS Hooks | 2.0 | [cds-hooks.hl7.org/2.0](https://cds-hooks.hl7.org/2.0/) | CRD (transport) |

## Version pinning policy

Payerbox aligns by default with the versions CMS lists as recommended. The admin Aidbox loads the bundled IG packages through `BOX_BOOTSTRAP_FHIR_PACKAGES`:

```yaml
BOX_BOOTSTRAP_FHIR_PACKAGES: "hl7.fhir.r4.core#4.0.1:hl7.fhir.us.core#6.1.0:hl7.fhir.us.carin-bb#2.1.0:hl7.fhir.us.davinci-pdex#2.1.0:hl7.fhir.us.davinci-drug-formulary#2.1.0:hl7.fhir.us.davinci-pdex-plan-net#1.2.0:hl7.fhir.us.davinci-hrex#1.2.0:hl7.fhir.us.davinci-crd#2.1.0:hl7.fhir.us.davinci-dtr#2.1.0:hl7.fhir.us.davinci-pas#2.1.0:hl7.fhir.us.davinci-cdex#2.1.0"
```

Besides the IGs in the tables above, the list loads Da Vinci Health Record Exchange (HRex) 1.2.0, which PDex and the prior authorization IGs build on. Each package also brings the packages it depends on. Aidbox reads the list only on its first start against an empty database.

Customers who need to support an alternate IG version for a specific use case can change the list at deploy time.

### Provider member match profiles

PDex STU 2.1.0 does not define [`$provider-member-match`](operations/provider-member-match.md): the operation and its profiles first appear in STU 2.2.0. Payerbox stays on PDex 2.1.0 and loads only the 2.2.0 artifacts the operation uses, as a separate package, `pdex-provider-member-match-profiles`. The quickstart and the `payerbox` Helm chart (0.2.0 or newer) install it together with the `hrex-fixes` package. If you deploy with your own init bundle, add both packages to it:

- `https://storage.googleapis.com/payerbox-public/pdex-provider-member-match-profiles-package.tar.gz`
- `https://storage.googleapis.com/payerbox-public/hrex-fixes-package.tar.gz`

| Profile | Used for |
|---|---|
| [`provider-parameters-multi-member-match-bundle-in`](https://hl7.org/fhir/us/davinci-pdex/STU2.2/StructureDefinition-provider-parameters-multi-member-match-bundle-in.html) | Request `Parameters` |
| [`provider-treatment-relationship-consent`](https://hl7.org/fhir/us/davinci-pdex/STU2.2/StructureDefinition-provider-treatment-relationship-consent.html) | Treatment attestation `Consent` |
| [`provider-parameters-multi-member-match-bundle-out`](https://hl7.org/fhir/us/davinci-pdex/STU2.2/StructureDefinition-provider-parameters-multi-member-match-bundle-out.html) | Result `Parameters` |
| [`pdex-provider-member-match`](https://hl7.org/fhir/us/davinci-pdex/STU2.2/StructureDefinition-pdex-provider-member-match.html) | `MatchedMembers` Group |
| [`pdex-provider-member-no-match`](https://hl7.org/fhir/us/davinci-pdex/STU2.2/StructureDefinition-pdex-provider-member-no-match.html) | `NonMatchedMembers` Group |
| [`pdex-member-opt-out`](https://hl7.org/fhir/us/davinci-pdex/STU2.2/StructureDefinition-pdex-member-opt-out.html) | `ConsentConstrainedMembers` Group |

The package also carries the extensions, value sets and code systems these profiles reference. One profile differs from the published one: `pdex-provider-member-match` allows a Group without members (see [Current limitations](operations/provider-member-match.md#current-limitations)).

Aidbox skips a profile it does not know. Without this package the operation still answers, but neither the request nor the result Groups are validated. The interop app checks for the profiles at startup and logs `provider-member-match/profile-not-loaded` for each one that is missing.

