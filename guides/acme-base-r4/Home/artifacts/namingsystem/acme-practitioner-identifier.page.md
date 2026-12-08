---
topic: namingsystem-acme-practitioner-identifier
subject: NamingSystem/acme-practitioner-identifier
expand: yes
---

## {{page-title}}

<fql>
	from NamingSystem
	where id = 'acme-practitioner-identifier'
	select Name: name, Status: status, Kind: kind, Description: description
</fql>

<fql>
	from NamingSystem
	where id = 'acme-practitioner-identifier'
	select join uniqueId { Type: type, Identifier: value, Preferred: preferred }
</fql>

{{page:Resource-View-Example}}
