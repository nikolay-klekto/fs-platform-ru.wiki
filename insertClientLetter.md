Запрос для вставки информации с формы: “Напишите нам”

***
```
insertClientLetter
mutation {
	insertClientLetter(
		clientLetter:{
			username: "Vasya"
			phoneNumber:"+375295882430"
			email:"someEmail@gmail.com"
			clientType:"клиент"
			comment:"По щучьему велению"
		}
	)
	{
		id
		username
		phoneNumber
		email
		clientType
		comment
		dateCreated
	}
}
```