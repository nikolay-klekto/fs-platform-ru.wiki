Запрос на получение информации по карточкам профессий по видам стажировок. Используется для отображения карточек на странице профессий при нажатии клиента на главной странице кнопок: “Стажировка наблюдателя для любой профессии” или “Стажировка с участием в рабочих процессах”. В параметр передаётся id вида стажировки.

Картинки карточек профессий лежат в файловой структуре сервера. Путь к папке: /home/Nikolay/funScrut/photos/professions

***
```
getAllProfessionsByInternshipType
query {
  getAllProfessionsByInternshipType(internshipTypeId:2){
		id
		description
		name
		clientsNumber
		professionIndustry
		pricePerWeek
		}
}
```