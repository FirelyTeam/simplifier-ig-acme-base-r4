---
topic: change-log
---

## Change log

### Unreleased

<!-- Add the changes for the next version here. -->

### 5.0.0 (2026-12-08)

Breaking change: the profiles no longer depend on US Core. Canonical URLs are unchanged.

- Profiles are based on FHIR R4 core instead of US Core 6.1.0; the `hl7.fhir.us.core` dependency is removed.
- Removed the race and ethnicity slices (US Core extensions) from ACME Base Patient.
- Renamed the identifier slice `ACMEcorpIdentifier` to `acmeIdentifier`; `identifier.value` is now required.
- Removed the BirthSex ValueSet and the ACME smoking status profile.
- Added NamingSystems for the ACME patient, practitioner and organization identifier systems.
- Added logical models with the requirements behind each profile, ConceptMaps from each model to its profile, and mappings in the profiles back to the models.
- Added CapabilityStatements for an ACME sender (client) and an ACME receiver (server).
- Added the ACME Lab Test Codes CodeSystem and ValueSet (bound to the lab result logical model), the ACME Lab Tests (LOINC) ValueSet (extensible binding on `Observation.code`), and a ConceptMap from the ACME codes to LOINC.
- ACME Base Organization is active again (was retired) and requires a name.
- Consistent names (`ACMEBasePatient`, ...) and titles.
- Jurisdiction is now universal.

### 4.1.7

The last version based on US Core 6.1.0.
