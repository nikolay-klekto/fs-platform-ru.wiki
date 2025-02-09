Запрос на получение всех профессий, доступных по конкретной компании. 

Картинки карточек профессий лежат в файловой структуре сервера. Путь к папке: /home/Nikolay/funScrut/photos/professions

***
```
getAllProfessionsByCompanyId
query {
  getAllProfessionsByCompanyId(id: 3
	) {
		id
		description
		name
		}
}
```