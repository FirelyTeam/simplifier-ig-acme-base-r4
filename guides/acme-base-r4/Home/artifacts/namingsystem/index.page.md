---
topic: namingsystem-index
---

## {{page-title}}

<fql>
	from 
		NamingSystem
	select 
		Name: '{{pagelink:namingsystem-' + id + '}}',
		Description: description,
		Canonical: url
	order by 
		Name
</fql>
