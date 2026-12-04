---
topic: structuredefinition-index
---

## {{page-title}}

<fql>
	from 
		StructureDefinition
	where 
		type != 'Extension' and kind != 'logical' and kind !='complex-type'
	select 
		Profile: '{{pagelink:StructureDefinition-'+id+'}}', 
		Resource: type.toString(),
		Description: description
	order by Profile
</fql>

### Profile relationships

<!-- PROFILE-DIAGRAM:START -->
<plantuml>
@startuml
!theme plain
skinparam backgroundColor transparent
skinparam classAttributeIconSize 0
hide empty members
hide circle

class "ACME Base Laboratory Observation" as acme_base_observation_lab <<Observation>>
class "ACME Base Organization" as acme_base_organization <<Organization>>
class "ACME Base Patient" as acme_base_patient <<Patient>>
class "ACME Base Practitioner" as acme_base_practitioner <<Practitioner>>

acme_base_observation_lab --> acme_base_patient : subject
acme_base_observation_lab --> acme_base_practitioner : performer
acme_base_observation_lab --> acme_base_organization : performer
acme_base_patient --> acme_base_practitioner : generalPractitioner
acme_base_patient --> acme_base_organization : generalPractitioner\nmanagingOrganization
@enduml
</plantuml>
<!-- PROFILE-DIAGRAM:END -->
