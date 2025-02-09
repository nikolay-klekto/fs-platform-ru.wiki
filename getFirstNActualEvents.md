Запрос на получение ограниченного количества мероприятий. Вызывается изначально при загрузке страницы.  

Приоритет 1. 

В параметр передаётся количество мероприятий для отображения. 

Картинки мероприятий лежат в файловой структуре сервера. Путь к папке: /home/Nikolay/funScrut/photos/events

***
```
getFirstNActualEvents
query {
	getFirstNActualEvents(eventQuantity:7) {
		id
		date
		description
		name
		publicPlaceName
		site
		price
		city{
			id
			name
		}
		time
		organizer
		eventCategory{
			id
			category
		}
	}
}
```