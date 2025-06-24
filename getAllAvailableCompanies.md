Запрос на получение всех компаний. Вызывается изначально при загрузке страницы. 

Приоритет 1. 

Забираем все поля кроме legalCapacityStatus. Используется также для заполнения данных по карточкам. 

URL: [http://45.135.234.61:8183/graphql](http://45.135.234.61:8186/graphql) 

Картинки карточек профессий лежат в файловой структуре сервера. Путь к папке: /home/Nikolay/funScrut/photos/companies/facade

***
```
getAllAvailableCompanies
query {
  getAllAvailableCompanies{
		id
		companyIndustry
		name
		site
		shortDescription
		workTime
		pricePerWeek
		}
	}
```