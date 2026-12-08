---
topic: downloads
---

## Downloads

### Package

The profiles, NamingSystems and examples are published as the FHIR package [`acme.base.r4`](https://simplifier.net/packages/acme.base.r4) on Simplifier.

| Package | Version | FHIR version |
|---|---|---|
| `acme.base.r4` | {{variable:guide-version}} | R4 (4.0.1) |

### Using the package

Add the package to the `dependencies` in your project's `package.json`:

```json
"dependencies": {
  "hl7.fhir.r4.core": "4.0.1",
  "acme.base.r4": "5.0.0"
}
```

Or install it with Firely Terminal:

```
fhir install acme.base.r4 5.0.0
```

Then set the `baseDefinition` of your profile to the canonical URL of the ACME base profile, for example `https://fake-acme.org/fhir/StructureDefinition/ACME-base-patient`.

### Validating

Validate your resources against the profiles with Firely Terminal. A resource is checked against the profiles it claims in `meta.profile`:

```
fhir install acme.base.r4 5.0.0
fhir validate my-patient.json
```
