---
topic: home
---

# ACME Base Profiles R4 {{variable:guide-version}}

## Introduction

ACME Base Profiles R4 holds the profiles that all ACME projects and products build upon. They capture the rules that hold across ACME, whatever the use case. The main rule is that every patient, practitioner and organization carries its ACME identifier. Project guides, such as the ACME Hypertension Remote Patient Monitoring IG, derive their own profiles from these.

The profiles are based on FHIR R4 core only, so they can be used in any jurisdiction.

## Profiles

| Profile | Based on | What it adds |
|---|---|---|
| {{pagelink:structuredefinition-acme-base-patient, text:ACME Base Patient}} | Patient | An ACME patient identifier is required. Date of death only as a dateTime, no photo. References to ACME practitioners and organizations. |
| {{pagelink:structuredefinition-acme-base-practitioner, text:ACME Base Practitioner}} | Practitioner | An ACME practitioner identifier is required. |
| {{pagelink:structuredefinition-acme-base-organization, text:ACME Base Organization}} | Organization | An ACME organization identifier and a name are required. |
| {{pagelink:structuredefinition-acme-base-observation-lab, text:ACME Base Laboratory Observation}} | Observation | Category *laboratory*, an ACME patient as subject and an effective time are required. |

## Identifier systems

ACME identifiers use these systems, each defined by a NamingSystem in this guide:

| Identifies | System |
|---|---|
| Patients | `https://fake-acme.org/fhir/NamingSystem/Patient-Identifier` |
| Practitioners | `https://fake-acme.org/fhir/NamingSystem/Practitioner-Identifier` |
| Organizations | `https://fake-acme.org/fhir/NamingSystem/Organization-Identifier` |

## Using this package

Add the package to the `dependencies` in your project's `package.json`:

```json
"dependencies": {
  "hl7.fhir.r4.core": "4.0.1",
  "acme.base.r4": "5.0.0"
}
```

Then set the `baseDefinition` of your profile to the canonical URL of the ACME base profile, for example `https://fake-acme.org/fhir/StructureDefinition/ACME-base-patient`.

## Changes in version 5.0.0

Version 5.0.0 is a breaking change from 4.x:

- The profiles are based on FHIR R4 core instead of US Core. The package no longer depends on `hl7.fhir.us.core`.
- The race and ethnicity slices are gone, because those extensions are defined by US Core.
- The identifier slice is renamed from `ACMEcorpIdentifier` to `acmeIdentifier`, and its `value` is now required.
- The BirthSex ValueSet and the smoking status profile are removed.
- NamingSystems for the three ACME identifier systems are added.
- The canonical URLs of the profiles are unchanged.
