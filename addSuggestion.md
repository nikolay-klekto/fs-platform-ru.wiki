Запрос на отправку предложенной клиентом компании. Вызывается при вводе не пустой строки в форме:

![изображение3](https://github.com/nikolay-klekto/fs-platform-ru/blob/photo-ins/photos/AD_4nXdsNQStdCOc83U1nljOgDLHkN9Aq-MtGeLbvuFYDn7wjm1FrUr6oXOtIFb8FeOTe5ymyGbMGj3vP2uF2NHYw75f3hno8h6y18nSO6PuvPAOqyxBEbIX1FPIcRhwosUXa86KjEKe4w.png)
 
На экране при нажатии на кнопку “отправить” появляется модальное окно:

![изображение4](https://github.com/nikolay-klekto/fs-platform-ru/blob/photo-ins/photos/AD_4nXduXSbFjMPFmvPtpEJSxlROjcQXYr5aIfXD75U8R1zVn_u5Palz44MrfmbkcWFmiW5oxVii75amBRFAVehmHrswji3KK_wbIGCiF2dmmcECTfk_PxgxCe50HJSzDL39o0GYKT9D5A.png)

Если здесь он не вводит email, то отправляем запрос только с полем companyName, если пользователь вводит ещё и email, добавляем к запросу поле email. Поле professionName на этой странице не используется.

URL: [http://45.135.234.61:8184/graphql](http://45.135.234.61:8186/graphql)

***
```
addSuggestion
mutation {
	addSuggestion(
		suggestion: {
			professionName: "someProfession"
			companyName: "someCompany"
			email: "someEmail"
		}
	)
	{
		id
		professionName
		suggesterName
		companyName
		email
		isActive
	}
}
```