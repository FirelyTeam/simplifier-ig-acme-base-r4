---
topic: capabilitystatement-acme-cs-sender
canonical: https://fake-acme.org/fhir/CapabilityStatement/ACME-cs-sender
resource-status: active
computable-name: ACMESender
expand: 2
---

## {{page-title}}

  {{page:Resource-Meta-Table}}

  Expected capabilities of a system that sends ACME patients, practitioners, organizations and laboratory results to an ACME receiver.

### Supported profiles

<fql>
	from CapabilityStatement
	where url = %canonical
	select join rest.resource { Resource: type, Profile: supportedProfile }
</fql>

### Capabilities

{{render}}

### Formal views

{{page:Resource-View-Example}}
