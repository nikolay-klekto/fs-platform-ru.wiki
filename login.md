Запрос для логина пользователя после всех проверок на фронтенд части. В ответ, при успешной регистрации приходит jwt токен, refresh токен, и clientId. При возникновении ошибок необходимо продублировать их из поля errorMessage клиенту. Если у клиента была корзина с заказами во временном хранилище, к запросу добавляется поле basketId с указанием идентификатора

***
```
login
	mutation {
		login(
			client: {
				email: "briedis230314@gmail.com"
				password: "somePassword123"
			}) {
			data{
			accessToken
			refreshToken
			clientId
			},
			errorMessage
	}
	}
```