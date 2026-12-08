---
topic: namingsystem-acme-patient-identifier
subject: NamingSystem/acme-patient-identifier
expand: yes
---

## {{page-title}}

<fql>
	from NamingSystem
	where id = 'acme-patient-identifier'
	select Name: name, Status: status, Kind: kind, Description: description
</fql>

<fql>
	from NamingSystem
	where id = 'acme-patient-identifier'
	select join uniqueId { Type: type, Identifier: value, Preferred: preferred }
</fql>

{{page:Resource-View-Example}}
