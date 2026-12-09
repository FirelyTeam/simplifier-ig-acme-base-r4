---
topic: structuredefinition-acme-base-practitioner
canonical: https://fake-acme.org/fhir/StructureDefinition/ACME-base-practitioner
parent: http://hl7.org/fhir/StructureDefinition/Practitioner
resource-status: active
computable-name: ACMEBasePractitioner
expand: 2
buttons: yes
---

## {{page-title}}

  {{page:profile-meta-table}}
  
  Base profile for a practitioner in ACME systems: every practitioner has an ACME practitioner identifier.

  {{page:resource-view-tree}}

### Examples

<fql>
	from Practitioner
	where meta.profile contains %canonical
	select
		Example: '{{pagelink:example-' + id + '}}'
	order by Example
</fql>

### Referenced by

<fql>
	from StructureDefinition
	where exists(differential.element.type.targetProfile)
		and differential.element.type.targetProfile contains %canonical
	select
		Profile: '{{pagelink:structuredefinition-' + id + '}}',
		Description: description
	order by Profile
</fql>

### Terminology Bindings

  {{page:fql-profile-bindings}}

### Constraints

  {{page:fql-profile-constraints}}
