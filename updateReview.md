Запрос на обновление уже оставленного отзыва. Изменяемые поля: description, rate. Клиент может изменить как одно, так и 2 поля. Передающееся поле id – идентификатор отзыва.

***
```
updateReview
mutation {
	updateReview(
		review: {
			id: 4
			description: "changed description"
			rate: 2
		}
	)
}
```