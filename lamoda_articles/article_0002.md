URL: https://academy.lamoda.ru/articles/api/15-markirovka/15_2_cis_codes/
Заголовок: CIS-коды в API
==================================================

Главная
/
…
/
API-интеграция
/
Маркировка
/
CIS-коды в API
API-интеграция
CIS-коды в API
Обновлено
20.03.2026
Содержание статьи
CIS-коды
CIS (Code of Individual Serialization) — уникальный код идентификации единицы товара в системе "Честный ЗНАК". В контексте Lamoda API используется формат UIT (Unique Identification Token).
Формат UIT для API
При работе с Lamoda API используется нормализованный формат UIT:
Тип
Длина
Формат
Пример
UIT без ТН ВЭД
31 символ
01{GTIN}21{SerialNumber}
010467003301005321gJk6o54AQBJfX
UIT с ТН ВЭД
38 символов
01{GTIN}21{SerialNumber}240{TNVED}
010467003301005321gJk6o54AQBJfX2406401
Полный DataMatrix-код автоматически нормализуется до UIT при получении через API. Подробнее о структуре DataMatrix и нормализации:
Работа с DataMatrix
.
Разбор структуры UIT
Рассмотрим код:
010467003301005321gJk6o54AQBJfX2406401
Часть
Значение
Описание
01
Application Identifier
Идентификатор GTIN
04670033010053
GTIN
Глобальный идентификатор товара (14 цифр, включая лидирующий 0)
21
Application Identifier
Идентификатор серийного номера
gJk6o54AQBJfX
Serial Number
Уникальный серийный номер (13 символов из набора GS1 AI-21)
240
Application Identifier
Идентификатор кода ТН ВЭД (опционально)
6401
ТН ВЭД
Код товарной номенклатуры (4 цифры)
⚠ Примечание о серийном номере:
Серийный номер (AI
21
) может содержать не только буквы и цифры, но и спецсимволы из набора GS1 (ASCII 33–122:
!
,
"
,
%
,
&
,
/
и др.). Lamoda ожидает серийный номер длиной ровно 13 символов.
Передача в API
Поставка FBO с маркировкой
Поле
datamatrixes
(множественное число) — массив строк. Количество элементов должно совпадать с
quantity
.
curl -X POST "https://api-b2b.lamoda.ru/api/v1/shipments/fulfilment" \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "id": "SHIP-2025-001",
    "items": [
      {
        "sku": "SELLER-SHOES-001",
        "ean": "4670033010053",
        "quantity": 2,
        "price": 5000.00,
        "datamatrixes": [
          "010467003301005321gJk6o54AQBJfX2406401",
          "010467003301005321hKl7p65BRCKgY2406401"
        ]
      }
    ]
  }'
На стороне Lamoda каждый DataMatrix хранится с типом: RECEIVED (переданный продавцом) или ACCEPTED (подтверждённый WMS).
Отгрузка FBS с маркировкой
Поле
datamatrix
(единственное число) — строка, один код на item.
curl -X POST "https://api-b2b.lamoda.ru/api/v1/shipments/out" \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "id": "OUT-2025-001",
    "containers": [
      {
        "barcode": "FBS123456",
        "type": "pack",
        "items": [
          {
            "orderNr": "CZ117391950",
            "sku": "XD001XW03JMM",
            "unitload": "RU250909-123456-001",
            "datamatrix": "010467003301005321gJk6o54AQBJfX2406401"
          }
        ]
      }
    ]
  }'
Получение UIT из нотификаций
Lamoda возвращает UIT в webhook-нотификациях. Коды маркировки
не возвращаются
в ответах на GET-запросы к API.
Нотификация о статусе товара (FBS)
{
  "type": "itemStatusChanged",
  "data": {
    "id": "CZ117391950",
    "items": [
      {
        "id": 7598,
        "sku": "SELLERSKU104",
        "status": "Delivered",
        "datamatrix": "010467003301005321gJk6o54AQBJfX"
      }
    ]
  }
}
Нотификация о поставке (FBO)
{
  "type": "fulfilmentShipmentStatusChanged",
  "data": {
    "shipmentId": "SHIP-2025-001",
    "status": "received",
    "items": [
      {
        "sku": "SELLER-SHOES-001",
        "quantity": 3,
        "receipt": 3,
        "datamatrixes": [
          "010467003301005321gJk6o54AQBJfX2406401",
          "010467003301005321hKl7p65BRCKgY2406401",
          "010467003301005321iMm8q76CSELhZ2406401"
        ]
      }
    ]
  }
}
Обратите внимание
на разницу в именах полей:
datamatrixes
(массив) для FBO-поставок и
datamatrix
(строка) для FBS-заказов.
Ошибки при передаче кодов
Ошибка
Описание
Решение
Invalid UIT format
Неверный формат UIT (длина ≠ 31 или 38)
Нормализуйте DataMatrix до UIT (
как нормализовать
)
Duplicate datamatrix
Код уже использовался в другой поставке/отгрузке
Каждый UIT уникален, используйте новый код
Datamatrix count mismatch
Количество кодов не соответствует quantity
Передайте ровно столько кодов, сколько единиц товара
Missing datamatrix for marked goods
Не переданы коды для маркированного товара
Проверьте
dataMatrixNecessity
(
подробнее
)
См. также
Обзор маркировки — категории, статусы, обязательность
DataMatrix — структура, валидация, нормализация
Создание поставки FBO
Создание отгрузки FBS
Помогла эта информация?
Да
Нет
Спасибо за отзыв
0/1000
Отправить
DataMatrix в API
Обзор маркировки в API