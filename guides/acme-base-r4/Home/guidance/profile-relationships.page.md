---
topic: profile-relationships
---

## {{page-title}}

This diagram shows the ACME base profiles and how the examples in this guide connect them.

- Each box is a profile. It lists the elements in the profile's differential, with the cardinality that results.
- Each arrow is a reference made in an example, labelled with the element and its cardinality.
- A grey box is a base FHIR R4 resource, for a reference to something that is not an example of this guide.

See {{pagelink:structuredefinition-index, text:Profiles}} for the full definitions. The requirements behind the constraints are in the {{pagelink:logical-index, text:logical models}}, and the {{pagelink:conceptmap-index, text:ConceptMaps}} map them to the profiles.

<!-- PROFILE-DIAGRAM:START -->
<mermaid>
%%{init: { "theme": "base", "themeVariables": { "fontFamily": "Roboto, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EAF5FA", "primaryBorderColor": "#205069", "primaryTextColor": "#205069", "lineColor": "#205069", "edgeLabelBackground": "#FFFFFF" } } }%%
classDiagram
direction LR
class acme_base_observation_lab["ACME Base Laboratory Observation"] {
  category 1..*
  category:laboratory 1..1
  code 1..1
  subject 1..1 Reference
  effective[x] 1..1
  performer 0..* Reference
}
class acme_base_organization["ACME Base Organization"] {
  identifier 1..*
  identifier:acmeIdentifier 1..1
  identifier:acmeIdentifier.system 1..1
  identifier:acmeIdentifier.value 1..1
  name 1..1
}
class acme_base_patient["ACME Base Patient"] {
  identifier 1..*
  identifier:acmeIdentifier 1..1
  identifier:acmeIdentifier.system 1..1
  identifier:acmeIdentifier.value 1..1
  deceased[x] 0..1 dateTime
  photo 0..0
  generalPractitioner 0..* Reference
  managingOrganization 0..1 Reference
}
class acme_base_practitioner["ACME Base Practitioner"] {
  identifier 1..*
  identifier:acmeIdentifier 1..1
  identifier:acmeIdentifier.system 1..1
  identifier:acmeIdentifier.value 1..1
}
acme_base_observation_lab --> "1..1" acme_base_patient : subject
acme_base_observation_lab --> "0..*" acme_base_organization : performer
acme_base_patient --> "0..*" acme_base_practitioner : generalPractitioner
acme_base_patient --> "0..1" acme_base_organization : managingOrganization
</mermaid>
<!-- PROFILE-DIAGRAM:END -->
