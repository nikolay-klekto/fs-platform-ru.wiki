Запрос на создание клиенту напоминания в google календаре. В ответ приходит ссылка - аутентификация пользователя в google. Нужно открыть эту ссылку за пользователя и отобразить ему окно google аутентификации

***
```
createGoogleCalendarEvent
mutation service {
	createGoogleCalendarEvent(
		clientEmail: "briedis230314@gmail.com",
		eventId: 4
	)
}
```