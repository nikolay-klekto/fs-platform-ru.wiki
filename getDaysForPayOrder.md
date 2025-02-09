Запрос на получение количества дней на оплату клиенту заказа. К дате dateCreated из запроса [getOrdersByBasketId](getOrdersByBasketId) прибавляется на frontend части полученное количество дней и отображается эта дата в разделе требующие оплаты:


***
```
getDaysForPayOrder
query {
	getDaysForPayOrder
}
```