Запрос на получение отзывов работников.

***
```
getFeedbackByCompanyId
query  {
	getFeedbackByCompanyId(companyId: 3){
		id
		companyId
		question
		answer
	}
}
```