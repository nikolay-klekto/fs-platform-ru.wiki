Запрос для вставки информации из модального окна:”Хотите работать у нас?”

***
```
insertJobRequest
mutation {
	insertJobRequest(
		jobRequests:{
			username: "Vasya"
			phoneNumber:"+375295882430"
			profession:"rubak"
		}
	)
	{
		id
		username
		phoneNumber
		profession
		dateCreated
	}
}
```