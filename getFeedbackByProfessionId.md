Запрос на получение отзывов о профессии.

***
```
getFeedbackByProfessionId
query  {
	getFeedbackByProfessionId(professionId: 3){
		id
		professionId
		question
		answer
	}
}
```