Запрос на получение всех актуальных мероприятий (присылаются все мероприятия, кроме тех что уже прошли на текущий момент времени). Вызывается изначально при загрузке страницы. 

Приоритет 1. 

Забираем все поля вместе с категорией, городом и временем для последующей необходимой фильтрацией. Используется также для заполнения данных по карточкам.

Пояснения к полям: 

* date – дата в стандартном формате. Будет круто, если получится на frontend части прописывать день недели после даты, как это сейчас сделано в дизайне.

* publicPlaceName – пишется в каждой карточке в той же строке где и город, через запятую.

* time – пишется в той же строке что и дата 

* organizer – организатор ![изображение1](https://github.com/nikolay-klekto/fs-platform-ru/blob/photo-ins/photos/AD_4nXepnt-tRLCsWj6fGWP1f8-Sppq_OuXy8kOPoUDRGKoexmNUSKuqk4EKB9ghfQ82W5uLgJNfPtKIwi3X6M_ezDEKEb17o1rMU-nWHANJFK7u3mpH3j7D4ujRtaHBK_tephwTEMMt3g.png)

Картинки мероприятий лежат в файловой структуре сервера. Путь к папке: /home/Nikolay/funScrut/photos/events

***
```
getAllActualEvents
query {
	getAllActualEvents {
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