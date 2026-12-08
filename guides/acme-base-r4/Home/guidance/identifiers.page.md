---
topic: identifiers
---

## ACME identifiers

Every ACME patient, practitioner and organization carries the identifier ACME issues for it. The profiles require it in the `acmeIdentifier` slice of `identifier`, with both `system` and `value` filled.

| Identifies | System | NamingSystem |
|---|---|---|
| Patients | `https://fake-acme.org/fhir/NamingSystem/Patient-Identifier` | {{pagelink:namingsystem-acme-patient-identifier, text:ACME Patient Identifier}} |
| Practitioners | `https://fake-acme.org/fhir/NamingSystem/Practitioner-Identifier` | {{pagelink:namingsystem-acme-practitioner-identifier, text:ACME Practitioner Identifier}} |
| Organizations | `https://fake-acme.org/fhir/NamingSystem/Organization-Identifier` | {{pagelink:namingsystem-acme-organization-identifier, text:ACME Organization Identifier}} |

A resource may carry other identifiers next to the ACME one, such as a national patient number.

### Example

```json
"identifier": [
  {
    "use": "usual",
    "system": "https://fake-acme.org/fhir/NamingSystem/Patient-Identifier",
    "value": "1032702"
  }
]
```
