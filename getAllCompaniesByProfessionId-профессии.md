Запрос на получение всех компаний и минимальных цен на стажировки по конкретной профессии. 

Картинки карточек профессий лежат в файловой структуре сервера. Путь к папке: /home/Nikolay/funScrut/photos/companies/facade.

***
```
getAllCompaniesByProfessionId
query {
  getAllCompaniesByProfessionId(id: 6
	) {
		id
		companyIndustry
		legalCapacityStatus
		name
		site
		shortDescription
		pricePerWeek
		}
	}
```