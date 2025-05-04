Запрос на получение статусов образования клиента. Необходим для заполнения выпадающего списка “Образование”. Из поля educationForView заполняем список для клиента, при выборе определённой категории отправляем в запрос [updateClient](updateClient) соответствующее значение educationForQuery.

***
```
getEducationOptions
query {
	getEducationOptions {
		educationForView
		educationForQuery
	}
}
```