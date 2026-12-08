---
topic: security
---

## Security and privacy

The profiles say what the data looks like, not who may see it. Systems that exchange ACME data:

- SHALL use TLS 1.2 or higher for every exchange.
- SHALL authenticate users and systems, and authorize each request. ACME recommends [SMART App Launch](https://hl7.org/fhir/smart-app-launch/) for apps.
- SHALL keep an audit trail of who read or changed which patient's data.
- SHOULD send only the data the receiver needs.

See the [FHIR security and privacy module](https://hl7.org/fhir/R4/secpriv-module.html) for the wider picture.
