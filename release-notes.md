# Release notes

## 5.0.0

- Profiles are based on FHIR R4 core instead of US Core 6.1.0; the `hl7.fhir.us.core` dependency is removed.
- Removed the race and ethnicity slices (US Core extensions) from ACME Base Patient.
- Renamed the identifier slice `ACMEcorpIdentifier` to `acmeIdentifier`; `identifier.value` is now required.
- Removed the BirthSex ValueSet and the ACME smoking status profile.
- Added NamingSystems for the ACME patient, practitioner and organization identifier systems.
- ACME Base Organization is active again (was retired) and requires a name.
- Consistent names (`ACMEBasePatient`, ...) and titles; canonical URLs are unchanged.
- Jurisdiction is now universal.
