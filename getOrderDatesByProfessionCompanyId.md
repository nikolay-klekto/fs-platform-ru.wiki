Запрос на получение доступных временных промежутков для стажировки. Поле companyProfessionId берётся из запроса [getInternshipTypesAndPricesByCompanyProfessionId](getInternshipTypesAndPricesByCompanyProfessionId).

***
```
getOrderDatesByProfessionCompanyId
query  {
	getOrderDatesByProfessionCompanyId(
		companyProfessionId: 2
	){
		dates
		freePlaces
	}
}
```