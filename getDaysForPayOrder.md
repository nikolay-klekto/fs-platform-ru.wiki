Запрос на получение количества дней на оплату клиенту заказа. К дате dateCreated из запроса [getOrdersByBasketId](getOrdersByBasketId) прибавляется на frontend части полученное количество дней и отображается эта дата в разделе требующие оплаты:

![изображение11](https://github.com/nikolay-klekto/fs-platform-ru/blob/photo-ins2/photos/AD_4nXfdfdE0LeqT67r8cQO-lVqo1cweaCNj9NxprdfbRiAin8frM8uKOyHlm3ZZwZtuoHpSucVQY5W4XQyQvaeu-jK6XajSgKA8M4F_mDBf7CKLI0nSW_pPeIZGDlRh3Gcbd0GS9xcCVw.png)

***
```
getDaysForPayOrder
query {
	getDaysForPayOrder
}
```