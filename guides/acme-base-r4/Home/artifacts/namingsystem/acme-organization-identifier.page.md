---
topic: namingsystem-acme-organization-identifier
subject: NamingSystem/acme-organization-identifier
expand: yes
---

## {{page-title}}

<fql>
	from NamingSystem
	where id = 'acme-organization-identifier'
	select Name: name, Status: status, Kind: kind, Description: description
</fql>

<fql>
	from NamingSystem
	where id = 'acme-organization-identifier'
	select join uniqueId { Type: type, Identifier: value, Preferred: preferred }
</fql>

{{page:Resource-View-Example}}
