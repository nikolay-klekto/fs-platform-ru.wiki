Запрос на получение минимальных цен за день стажировки по всем типам стажировки. Для отображения в окне необходимо умножить поле pricePerDay на 5. Вызывается изначально при загрузке страницы. 

Приоритет 1. 

Используется в этих окнах:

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