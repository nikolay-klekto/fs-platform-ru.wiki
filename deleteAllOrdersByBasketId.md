Запрос на удаление всех заказов из конкретного раздела (кнопка “Очистить всё”). Вызывается либо из корзины (поле orderStatus: BASKET), либо из требующие оплаты (поле orderStatus: PRE_ORDERED)

***
```
deleteAllOrdersByBasketId
mutation {
	deleteAllOrdersByBasketId(basketId: 17, orderStatus: BASKET)
}
```