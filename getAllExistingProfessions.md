Запрос на получение всех стажировок. Забираем все поля. Используется также для заполнения данных по карточкам. Вызывается изначально при загрузке страницы. 

Приоритет 1.

Пояснение к полям:
* clientsNumber – число пользователей, прошедших стажировку. Чем оно больше, тем выше рейтинг стажировки. Соответственно, сортируем на странице по этому полю.

URL: [http://45.135.234.61:8183/graphql](http://45.135.234.61:8186/graphql)

***
```
getAllExistingProfessions
query {
  getAllExistingProfessions{
		id
		description
		name
		clientsNumber
		professionIndustry
		pricePerWeek
		}
}
```