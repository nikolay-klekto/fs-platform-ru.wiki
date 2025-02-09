Запрос на отправку предложенной клиентом профессии. Вызывается при вводе не пустой строки в форме: 

На экране при нажатии на кнопку “отправить” появляется модальное окно:


Если здесь он не вводит email, то отправляем запрос только с полем professionName, если пользователь вводит ещё и email, добавляем к запросу поле email. Поле companyName на этой странице не используется.

URL: [http://45.135.234.61:8184/graphql](http://45.135.234.61:8186/graphql)

***
```
addSuggestion
mutation {
	addSuggestion(
		suggestion: {
			professionName: "someProfession"
			companyName: "someCompany"
			email: "someEmail"
		}
	)
	{
		id
		professionName
		suggesterName
		companyName
		email
		isActive
	}
}
```