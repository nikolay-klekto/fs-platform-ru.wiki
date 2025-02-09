Запрос на получение всех заказов и их описаний для разделов:
* Корзина – orderStatus: BASKET
* Требующие оплаты – orderStatus: PRE_ORDERED, PRE_ORDERED_DECLINED
* Предстоящие стажировки – orderStatus: ACTUAL
* Архив – orderStatus: EXPIRED.
 
Вызывается изначально при загрузке страницы. 

Приоритет 1.

Получается информация сразу для 4-ёх разделов. 

Дополнительная информация для карточек архива получается по запросу: [getAllReviewByClientId](getAllReviewByClientId)

***
