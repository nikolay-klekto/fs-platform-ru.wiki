Запрос на отправку предложенной клиентом профессии. Вызывается при вводе не пустой строки в форме: 

![изображение5](https://github.com/nikolay-klekto/fs-platform-ru/blob/photo-ins/photos/AD_4nXdYZ_iQXl_nXvannqU0Bnc0Z5umUrsTufhDNqlHn-8uQF8_ikyNM6-bvL2713rjs0XQXHOSEqBHtEVDxWdVo02OOiDeCiwT-YWAV_B9LfH0fZiUCLDKLPrX70QSKMy1eoaBe01hfQ.png)

На экране при нажатии на кнопку “отправить” появляется модальное окно:

![изображение6](https://github.com/nikolay-klekto/fs-platform-ru/blob/photo-ins/photos/AD_4nXeL5d6naVtAbPQTlXHaNWxQOZTofFL5xI0h1BgS57OFdE-npDun0qFPga90-Jo6BtSaBJq82EV4orkLOUSZiei-DfioT46gQkHzv1RJdccKwrLDKFNSw3v_08njA551uVpn4_iayA.png)

Если здесь он не вводит email, то отправляем запрос только с полем professionName, если пользователь вводит ещё и email, добавляем к запросу поле email. Поле companyName на этой странице не используется.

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