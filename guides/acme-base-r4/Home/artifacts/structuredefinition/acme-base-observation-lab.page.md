---
topic: structuredefinition-acme-base-observation-lab
canonical: https://fake-acme.org/fhir/StructureDefinition/ACME-base-observation-lab
parent: http://hl7.org/fhir/StructureDefinition/Observation
resource-status: active
computable-name: ACMEBaseObservationLab
expand: 2
buttons: yes
---

## {{page-title}}

  {{page:profile-meta-table}}
  
  Base profile for a laboratory result in ACME systems: a laboratory Observation about an ACME patient.

  {{page:resource-view-tree}}

### Examples

<fql>
	from Observation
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
