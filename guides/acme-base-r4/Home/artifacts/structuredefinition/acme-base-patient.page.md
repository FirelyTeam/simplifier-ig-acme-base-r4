---
topic: structuredefinition-acme-base-patient
canonical: https://fake-acme.org/fhir/StructureDefinition/ACME-base-patient
parent: http://hl7.org/fhir/StructureDefinition/Patient
resource-status: active
computable-name: ACMEBasePatient
expand: 2
buttons: yes
---

## {{page-title}}

  {{page:profile-meta-table}}
  
  Base profile for a patient in ACME systems: every patient has an ACME patient identifier.

  {{page:resource-view-tree}}

### Examples

<fql>
	from Patient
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
