Запрос на получение всех категорий мероприятий. Вызывается при начальной загрузке страницы. 

Приоритет 2. 

Необходим для отображения в фильтре “Мероприятия”. 

Пояснения к полям:
* description – текст, отображающийся при наведении на подсказку ![изображение2](https://github.com/nikolay-klekto/fs-platform-ru/blob/photo-ins/photos/AD_4nXex-w7mgj36T0Jq-TXPBzq3DTzkYO9wu4dsdRos8RcwoR496avivFScyM7P7A0KtkmPeCCvvv87uF86HZoS6HU81kt7XdScA5IK-CXEs5qXslMv3jSalFoqJnqInARvE_3BA9JwRQ.png)


***
```
getAllEventCategories
query {
	getAllEventCategories{
		id
		category
		description
	}
}
```