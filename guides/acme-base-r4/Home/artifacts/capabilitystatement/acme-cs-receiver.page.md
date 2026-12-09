---
topic: capabilitystatement-acme-cs-receiver
canonical: https://fake-acme.org/fhir/CapabilityStatement/ACME-cs-receiver
resource-status: active
computable-name: ACMEReceiver
expand: 2
---

## {{page-title}}

  {{page:Resource-Meta-Table}}

  Expected capabilities of a system that receives ACME patients, practitioners, organizations and laboratory results.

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
