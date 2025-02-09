Запрос для получения уже оставленных отзывов клиента по конкретным заказам. Вызывается при загрузке любого раздела корзины, приоритет 2.

***
```
getAllReviewByClientId
query {
  getAllReviewByClientId(clientId: "01JDWBCKQEYNKZWYA1PVA1P3M6"
	) {
		id
		orderId
		description
		rate
	}
}
```