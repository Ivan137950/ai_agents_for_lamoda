URL: https://academy.lamoda.ru/articles/api/7-zakazy/7_1_fbs_vs_fbo/
Заголовок: FBS vs FBO: сравнение моделей в API
==================================================

Главная
/
…
/
API-интеграция
/
Заказы
/
FBS vs FBO: сравнение моделей в API
API-интеграция
FBS vs FBO: сравнение моделей в API
Обновлено
20.03.2026
Содержание статьи
FBS vs FBO: сравнение моделей
Lamoda поддерживает две модели фулфилмента. Выбор модели определяет, кто хранит товар, собирает заказ и какие методы API вам нужны.
Сравнение моделей
Параметр
FBS (Fulfillment by Seller)
FBO (Fulfillment by Operator)
Хранение товара
На вашем складе
На складе Lamoda (Софьино, Быково)
Сборка заказа
Вы собираете
Lamoda собирает
Упаковка
Вы упаковываете
Lamoda упаковывает
Этикетки
Вы печатаете через API
Lamoda печатает
Доставка
Lamoda (LM Express)
Lamoda (LM Express)
Возвраты
Возвращаются вам
Возвращаются на склад Lamoda
Управление остатками
Вы обновляете через API
Lamoda управляет автоматически
FBS — Fulfillment by Seller
Вы храните и собираете
Товар хранится на вашем складе. Когда клиент оформляет заказ на Lamoda, вы получаете его через API, собираете, упаковываете, печатаете этикетки и передаёте в службу доставки Lamoda.
Процесс FBS
Методы API для FBS
Задача
Метод
API
Получить заказы
GET /api/v1/orders
Lamoda B2B Platform Partner API
Сгенерировать pack numbers
GET /api/v1/orders/{orderNr}/pack-numbers
Lamoda B2B Platform Partner API
Получить этикетки
GET /api/v1/label/packs
Lamoda B2B Platform Partner API
Создать отгрузку
GET /api/v1/shipments/out
Lamoda B2B Platform Partner API
Обновить остатки
POST /api/v1/stock/goods
Lamoda B2B Platform Partner API
Установить цену
POST /jsonrpc/v1/nomenclature.set-price
Lamoda Seller Partner API
FBO — Fulfillment by Operator
Lamoda хранит и собирает
Вы отправляете товар на склад Lamoda. Когда клиент оформляет заказ, Lamoda сама собирает, упаковывает и доставляет. Вам остаётся только следить за остатками и пополнять склад.
Процесс FBO
Методы API для FBO
Задача
Метод
API
Создать поставку на склад
GET /api/v1/shipments/fulfilment
Lamoda B2B Platform Partner API
Получить статус поставки
GET /api/v1/shipments/fulfilment/{code}
Lamoda B2B Platform Partner API
Посмотреть остатки на складе
GET /api/v1/stock/goods
Lamoda B2B Platform Partner API
Обновить цену
POST /jsonrpc/v1/nomenclature.update-price
Lamoda Seller Partner API
Важно: разные методы для цен!
FBS →
POST /jsonrpc/v1/nomenclature.set-price
FBO →
POST /jsonrpc/v1/nomenclature.update-price
Если используете неправильный метод — получите ошибку "Партнер не найден".
Какую модель выбрать?
Критерий
FBS
FBO
Контроль над товаром
Полный
Ограниченный
Скорость запуска
Нужна интеграция
Быстрее (меньше методов)
Затраты на хранение
Ваши
Lamoda (комиссия)
Операционная нагрузка
Высокая (сборка, упаковка)
Низкая
Гибкость ассортимента
Можете продавать где угодно
Товар "заморожен" на складе
Можно использовать обе модели
Многие партнёры используют FBO для ходовых позиций (быстрая доставка от Lamoda) и FBS для длинного хвоста ассортимента.
Типы интеграции
Basic (минимальная)
Минимальный набор методов для старта. Требуется подключение колл-центра для подтверждения заказов.
Full Checkout (полная)
Полное управление жизненным циклом заказа через API: подтверждение, сборка, отгрузка, нотификации.
См. также
Получение списка заказов
Статусы заказов
Создание отгрузки FBS
Поставки FBO
Помогла эта информация?
Да
Нет
Спасибо за отзыв
0/1000
Отправить
Получение списка заказов через API
Генерация этикеток через API