При нажатии клиента на кнопку “Оплатить” в разделе личного кабинета “Требующие оплату”, мы его редиректим на страницу оплаты в банке (пока отсутствует) и в случае успешной оплаты отправляем этот запрос с параметром isPaySuccess - true, в противном случае - false.

***
```
changeOrderStatusAfterPay
mutation {
	changeOrderStatusAfterPay(orderId:14, isPaySuccess: true)
}
```