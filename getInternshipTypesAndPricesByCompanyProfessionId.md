Запрос на получение типов стажировок, их описаний, а также цен за день стажировки по конкретной профессии и компании. Итоговая цена за стажировку рассчитывается как pricePerDay умноженное на выбранное клиентом количество дней в запросе [getOrderDatesByProfessionCompanyId](getOrderDatesByProfessionCompanyId).

***
```
getInternshipTypesAndPricesByCompanyProfessionId
query {
  getInternshipTypesAndPricesByCompanyProfessionId(
		companyId: 4, professionId: 6
	)
	{
		internshipType{
			id
			name
			description
		}
		pricePerDay
		companyProfessionId
	}
}
```