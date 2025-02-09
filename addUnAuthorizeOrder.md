Запрос на добавление заказа незарегистрированного пользователя при нажатии клиентом кнопки “Добавить в корзину”. Если у клиента есть заказы в корзине, то передать id корзины в поле basketId. Время для поля startWorkDate в текущей реализации равно 8:00. 

***
```
addUnAuthorizeOrder
mutation {
	addUnAuthorizeOrder(
		order: {
			companyOfficeId:3
			startWorkDate: "2025-12-31T11:08:14"
			totalWorkDays: 80
			companyProfessionId:2
			orderDatesId:2
		}) {
		id
		basketId
	}
}
```