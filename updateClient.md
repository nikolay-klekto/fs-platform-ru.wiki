Запрос на обновление информации по данным клиента. Необходим для страницы “Мой профиль”. В запросе заполняются только те поля, которые нужно обновить.

***
```
updateClient
mutation {
  updateClient(
		client:{
			id: "01JDWBCKQEYNKZWYA1PVA1P3M6",
			birthday: "1999-02-11",
			city: "Гомель"
			educationStatus: INCOMPLETE_HIGHER
			employment: EMPLOYER
			firstName: "Kivi",
			lastName: "Stivi",
			phoneNumber: "345345345",
			telegramUsername: "someusername2",
		}
		
	)
}
```