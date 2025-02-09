Запрос на добавление заказа зарегистрированного пользователя при нажатии клиентом кнопки “Добавить в корзину”. Обязательно заполнение поля basketId. Время для поля startWorkDate в текущей реализации равно 8:00.

***
```
addOrder
mutation {
	addOrder(
		order: {
			basketId: 17
			companyOfficeId:3
			startWorkDate: "2025-12-31T11:08:14"
			totalWorkDays: 8
			companyProfessionId: 2
			orderDatesId: 2
		}) {
		id
	}
}
```
