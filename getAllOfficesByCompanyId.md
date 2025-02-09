Запрос на получение всех офисов компании.

***
```
getAllOfficesByCompanyId
query {
	getAllOfficesByCompanyId(id: 3) {
		id
		phoneNumber
		address {
			id
			city{
				name
			}
			house
			street
			officeNumber
		}
	}
}
```