URL: https://academy.lamoda.ru/articles/api/19-podderzhka/19_3_changelog/
Заголовок: История изменений API
==================================================

Главная
/
…
/
API-интеграция
/
Версии и совместимость
/
История изменений API
API-интеграция
История изменений API
Обновлено
02.03.2026
Содержание статьи
История изменений API
Здесь собраны все значимые обновления API Lamoda: новые методы, изменения контрактов, deprecation-уведомления. Актуальные анонсы также публикуются в
Telegram-канале Lamoda API
— рекомендуем не мьютить канал, чтобы узнавать о предстоящих изменениях первыми.
OpenAPI-спецификации (всегда актуальные):
Lamoda B2B Platform Partner API
Lamoda Seller Partner API
Lamoda B2B Platform Partner API
Сводная таблица изменений
Дата
API
Изменение
Затронутые методы
Действие
03.03.2026
Lamoda B2B Platform Partner API v1
Breaking change: возвратные статусы перестают передаваться через POST /jsonrpc/v1/
По заказам и товарам перестанут передаваться статусы возвратного товародвижения (FBS). Для работы с возвратами необходимо перейти на REST API v2 (
/api/v2/fbs/return-*
).
GET /api/v1/orders
GET /api/v1/orders/{orderNr}
GET /api/v1/orders/count-by-statuses
GET /api/v1/orders/{orderNr}/statuses
GET /api/v1/shipments
GET /api/v1/shipments/{shipmentId}
GET /api/v1/container/{barcode}
GET /api/v1/goods
Обязательно
Перейти на v2
Февраль 2026
Все
Полное обновление документации API в Lamoda Academy.
Старые ссылки на статьи перестают работать. Новая документация доступна в разделе «API-интеграция». Единая структура по FBS и FBO, актуальные примеры, чек-листы.
Функционал API
не изменился
. OpenAPI-спецификации доступны по прежним адресам.
—
Информация
Обновить закладки
05.02.2026
Lamoda B2B Platform Partner API v2
Вопросы покупателей — приведение к REST-стандарту.
Методы переименованы для консистентности с v2:
POST /v2/feedback/questions/list
→
GET /v2/feedback/questions
(метод изменён с POST на GET, параметры — в query)
POST /v2/feedback/questions/answer
→
POST /v2/feedback/questions/{questionId}/answer
(questionId в path)
Enum-значения в ответе — в UPPER_CASE. Поле
dateCreate
→
createdAt
. Убрано поле с изображениями товаров.
GET /v2/feedback/questions
POST /v2/feedback/questions/{questionId}/answer
Обязательно
Обновить контракты
01.01.2026
Lamoda Seller Partner API
Изменение ставки НДС: vat20 → vat22.
В связи с ФЗ № 425-ФЗ ставка НДС повышена с 20% до 22%. Значение
vat20
считается устаревшим и будет прекращено без уведомления. Переходного периода нет.
/v1/nomenclatures.store
/v1/attributes.sku.list
/v1/attribute-dictionaries.list
Обязательно
Заменить vat20→vat22
26.12.2025
Lamoda B2B Platform Partner API v2
Запуск REST API v2 — возвраты FBS.
Первый функционал нового единого REST API v2: 8 методов
/api/v2/fbs/return-*
.
Получение возвратных коробов, товаров, статусов, истории, аномалий, статистики.
REST API v2 — единый API, который объединит Seller Partner API и Lamoda B2B Platform Partner API.
GET /api/v2/fbs/return-boxes
GET /api/v2/fbs/return-boxes/{id}
GET /api/v2/fbs/return-boxes/{id}/status-history
GET /api/v2/fbs/return-boxes-summary
GET /api/v2/fbs/return-boxes-anomalies
GET /api/v2/fbs/return-items
GET /api/v2/fbs/return-items/{itemId}/status-history
GET /api/v2/fbs/return-items-summary
Новое
Интеграция по необх.
24.12.2025
Lamoda Seller Partner API
Вопросы покупателей — новые методы.
Управление вопросами и ответами покупателей через API: выгрузка вопросов с фильтрацией, запись ответов, редактирование ответов на модерации.
Также доступны в REST-версии:
GET /v2/feedback/questions
,
POST /v2/feedback/questions/{questionId}/answer
.
/v1/questions.list
/v1/questions.answer
Новое
16.12.2025
Lamoda Seller Partner API
Карантин цен.
При снижении цены >70% товар попадает в карантин — цена не публикуется до ручного подтверждения в ЛК. В ответах появился объект
price_status
с полями
code
(QUARANTINE/OK) и
details
.
Добавлен фильтр
priceQuarantineByCountry
в
nomenclatures.list
.
Числовые поля (
drop_pct
,
threshold_pct
, цены) — тип float64.
/v1/nomenclature.update-price
/v1/nomenclatures.store
/v1/nomenclatures.list
Рекомендуется
Обработать QUARANTINE
01.11.2025
Lamoda B2B Platform Partner API v1
Генерация этикеток через API.
Три новых метода для создания товарных, паковых и паллетных этикеток. Возвращают ссылку на PDF. Лимит: 100 элементов в запросе. Размеры:
s
,
m
,
l
.
GET /api/v1/label/items
GET /api/v1/label/packs
GET /api/v1/label/pallets
Новое
30.10.2025
Lamoda B2B Platform Partner API v1
Обновление статусов поставки FBO.
Уточнены промежуточные значения атрибута
status
. Терминальные статусы без изменений.
Новые значения:
draft
,
validation
,
ready_for_shipment
,
unloading_needed
,
unloading
,
unloaded
,
processing
,
closed
,
validation_error
,
rejected
.
GET /api/v1/shipments/fulfilment/{code}
GET /api/v1/shipments/fulfilment
GET /api/v1/shipments/fulfilment/{code}/statuses
Рекомендуется
Проверить обработку
Условные обозначения
Обязательно
Требуются изменения в интеграции, иначе функционал перестанет работать
Рекомендуется
Рекомендуется обновить интеграцию для корректной работы
Новое
Добавлен новый функционал, интеграция по необходимости
Информация
Информационное изменение, действий не требуется
См. также
Lamoda Seller Partner API vs Lamoda Seller Partner API — сравнение
Точки входа (endpoints)
OpenAPI-спецификация Lamoda B2B Platform Partner API v2
Помогла эта информация?
Да
Нет
Спасибо за отзыв
0/1000
Отправить
Поддержка в API
Политика обратной совместимости в API