---
topic: home
---

# ACME Base Profiles R4 {{variable:guide-version}}

## Introduction

ACME Base Profiles R4 holds the profiles that all ACME projects and products build upon. They capture the rules that hold across ACME, whatever the use case. The main rule is that every patient, practitioner and organization carries its ACME identifier. Project guides, such as the ACME Hypertension Remote Patient Monitoring IG, derive their own profiles from these.

The profiles are based on FHIR R4 core only, so they can be used in any jurisdiction.

## Scope

In scope: the identity of patients, practitioners and organizations in ACME systems, and the minimum every ACME laboratory result carries.

Out of scope: use-case rules such as Must Support, required terminology and search behaviour. Those belong in the project guides that build on this one.

## Profiles

| Profile | Based on | What it adds |
|---|---|---|
| {{pagelink:structuredefinition-acme-base-patient, text:ACME Base Patient}} | Patient | An ACME patient identifier is required. Date of death only as a dateTime, no photo. References to ACME practitioners and organizations. |
| {{pagelink:structuredefinition-acme-base-practitioner, text:ACME Base Practitioner}} | Practitioner | An ACME practitioner identifier is required. |
| {{pagelink:structuredefinition-acme-base-organization, text:ACME Base Organization}} | Organization | An ACME organization identifier and a name are required. |
| {{pagelink:structuredefinition-acme-base-observation-lab, text:ACME Base Laboratory Observation}} | Observation | Category *laboratory*, an ACME patient as subject and an effective time are required. |

## How this guide is organised

- **{{pagelink:guidance, text:Guidance}}**: conformance rules, {{pagelink:identifiers, text:ACME identifiers}} and {{pagelink:security, text:security}}.
- **Artifacts**: every profile, logical model, ConceptMap, CapabilityStatement, CodeSystem, ValueSet, NamingSystem and example, with its structure and JSON.
- **{{pagelink:downloads, text:Downloads}}**: the package and how to depend on it.
- **{{pagelink:change-log, text:Change log}}**: what changed in each version. Version 5.0.0 is a breaking change from 4.x.
