Запрос, вызывающийся при нажатии клиента на кнопку  “Оформить заказ” в разделе личного кабинета Корзина. 

***
```
placeOrder
mutation {
	placeOrder(orderId:18){
		data
		errorMessage
	}
}
```