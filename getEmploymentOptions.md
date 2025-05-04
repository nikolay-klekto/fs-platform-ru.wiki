Запрос на получение статусов образования клиента. Необходим для заполнения выпадающего списка “Занятость”. Из поля employmentForView заполняем список для клиента, при выборе определённой категории отправляем в запрос [updateClient](updateClient) соответствующее значение employmentForQuery.

***
```
getEmploymentOptions
query {
	getEmploymentOptions {
		employmentForView
		employmentForQuery
	}
}
```