Запрос, вызываемый при вводе пользователем email и нажатии кнопке “Далее” на модальном окне:

![изображение10](https://github.com/nikolay-klekto/fs-platform-ru/blob/photo-ins2/photos/AD_4nXce4FzuU4OLXDxIU7FVvP8s-SJO-R5UHQeAUwsTcsRCUXe7inAiA1yuOT3W6Ysuih8H02g0DEDVUNn_ppt35MeOPGeN073L5UnJciJX6mAk3oGuwYxbIUzlXhqDshbI7sRMLQJL.png)

Также вызывается в модальном окне: “Восстановление пароля” по кнопке: “отправить код заново”. В ответ приходит либо сообщение об ошибки, которое необходимо отобразить пользователю, либо true, тогда отправляем его на следующее окно.

***
```
resetClientPassword
	mutation {
		resetClientPassword(email: "briedis230314@gmail.com") {
			data
			errorMessage
	}
	}
```