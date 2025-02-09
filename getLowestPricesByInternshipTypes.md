Запрос на получение минимальных цен за день стажировки по всем типам стажировки. Для отображения в окне необходимо умножить поле pricePerDay на 5. Вызывается изначально при загрузке страницы. 

Приоритет 1. 

Используется в этих окнах:

![изображение7](https://github.com/nikolay-klekto/fs-platform-ru/blob/photo-ins/photos/AD_4nXf3wAT3jYu-QpMtif7d810ft-f5IUkxsWfVONLVjtBR1n9EErIU4em6ITvUKUddF0SxG5ZIvsmQEF69C__kky5TmasAp2e7jqNtlkw_hahEeiGNNk-1vuvqq8aw9m89jC-XsoZH.png)

Для заполнения необходимо взять поле pricePerWeek для соответствующего типа стажировки.

***
```
getLowestPricesByInternshipTypes
query {
		getLowestPricesByInternshipTypes{
		internshipType{
			id
			name
			description
		}
		pricePerDay
	}
}
```