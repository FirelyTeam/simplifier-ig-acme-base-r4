---
topic: structuredefinition-acme-base-organization
canonical: https://fake-acme.org/fhir/StructureDefinition/ACME-base-organization
parent: http://hl7.org/fhir/StructureDefinition/Organization
resource-status: active
computable-name: ACMEBaseOrganization
expand: 2
buttons: yes
---

## {{page-title}}

  {{page:profile-meta-table}}
  
  Base profile for an organization in ACME systems: every organization has a name and an ACME organization identifier.

  {{page:resource-view-tree}}

### Examples

<fql>
	from Organization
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
