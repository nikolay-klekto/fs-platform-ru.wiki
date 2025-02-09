Запрос на получение всей информации о пользователе, отображающаяся во вкладке “Мой профиль”. Получается также поле basketId, которые необходимо для получения информации в карточках корзины. Вызывается после успешной авторизации клиента.

***
```
getClintById
query {
  getClintById(id: "01JDWBCKQEYNKZWYA1PVA1P3M6"
	) {
		id
		email
		basketId
		city{
			name
		}
		birthday
		educationStatus
		employment
		firstName
		lastName
		phoneNumber
	}
}
```