URL: https://academy.lamoda.ru/articles/api/working-with-orders/notifikatsii/primery-notifikatsiy-b2b-fbs-b2b-ff-fbs-fbo/
Заголовок: Примеры нотификаций FBS, FBO
==================================================

Главная
/
…
/
API-интеграция
/
Работа с заказами
/
Нотификации
/
Примеры нотификаций FBS, FBO
Работа с заказами
Примеры нотификаций FBS, FBO
API Интеграция
FBS
Нотификации
Обновлено
27.11.2025
Содержание статьи
Изменение статуса заказа (тип нотификации statusChange)
Пример нотификации для заказа с курьерской доставкой
{
  "type": "statusChanged",
  "trackingId": "117391950",
  "data": {
    "id": "CZ117391950",
    "status": "Delivered",
    "paymentMethod": "COD",
    "fullSum": "12000",
    "deliveryPrice": "250.00",
    "createdAt": "2019-05-25",
    "updatedAt": "2019-05-29 18:00:15",
    "dates": {
      "delivered": "2019-05-29 17:48:00",
      "shipped": "2019-05-27 23:26:15"
    },
    "confirmationFailedReason": null,
    "currency": "rub",
    "items": [
      {
        "status": "Delivered",
        "finalERPStatus": "sold",
        "id": 7598,
        "datamatrix": null,
        "description": "Ice berg",
        "paidPrice": 12000,
        "totalDiscount": "0.00",
        "sku": "SELLERSKU104",
        "size": null,
        "statusChangeReason": null
      }
    ],
    "shippingAddress": {
      "zipcode": "115114",
      "region": "Москва",
      "city": "Москва",
      "street": "Летниковская",
      "houseNum": "д.2 с1",
      "apartment": "909",
      "cityId": "7700000000000",
      "streetId": "77000000000170700",
      "buildingId": "770000000001707000001",
      "pickupPointId": null
    },
    "deliveryMethod": {
      "deliveryPrice": "250.00",
      "deliveryDate": "2019-05-29",
      "deliveryIntervalFrom": "15:00",
      "deliveryIntervalTo": "18:00",
      "deliveryIntervalId": 514877540,
      "deliveryDateMin": null,
      "deliveryDateMax": null,
      "hasIntervals": true,
      "shippingMethodName": "Курьерская доставка Lamoda Express",
      "shippingMethodCode": "lamoda",
      "serviceLevelTypeCode": "economy_b2b",
      "serviceLevelTypeName": "Без примерки",
      "storageDays": null,
      "cutOff": "2019-06-04 03:00:00",
      "shippingMethodTypeCode": "delivery_service"
    },
    "customer": {
      "firstName": "Иван",
      "lastName": "Каминский",
      "middleName": null,
      "phone": "+79016666667",
      "email": "ivankam1324@mail.ru"
    },
    "tracking": {
      "id": "CZ117391950",
      "url": "http://lmexpress.ru/tracking/CZ117391950"
    },
    "rejectPrice": 150,
    "comment": null,
    "itemQuantity": 1,
    "confirmationFailedCode": null,
    "shippingType": "crossdocking",
    "externalTrackingNumber": {
      "PACK53443745": "PACK53443745"
    },
    "date": "2019-05-29 18:00:15",
    "sequenceNumber": 5
  }
Пример нотификации для заказа с доставкой в ПВЗ
{
    "type": "statusChanged",
    "trackingId": "20018856",
    "data": {
        "id": "CZ20018856",
        "status": "Confirmed",
        "paymentMethod": "COD",
        "fullSum": "24000",
        "deliveryPrice": "0.00",
        "createdAt": "2018-02-14",
        "updatedAt": "2018-02-14 18:50:38",     
        "dates":
        {
          "delivered": null,
          "shipped": null
        },
        "confirmationFailedReason":null,
        "currency": "rub",
        "items": [
            {
                "status": "Confirmed",
                "finalERPStatus":null,
                "id": 7602,
                "datamatrix": null,
                "description": "Ice berg",
                "paidPrice": 12000,
                "totalDiscount": "0.00",
                "sku": "SELLERSK082",
                "size":null,
                "statusChangeReason":null
            },
            {
                "status": "Confirmed",
                "finalERPStatus":null,
                "id": 7601,
                "datamatrix": null,
                "description": "Ice berg",
                "paidPrice": 12000,
                "totalDiscount": "0.00",
                "sku": "SELLERSK081",
                "size":null,
                "statusChangeReason":null
            }
        ],
        "shippingAddress": {
            "zipcode": "125047",
            "region": "Москва",
            "city": "Москва",
            "street": "1-я Тверская",
            "houseNum": "д.13 с1",
            "apartment": null,
            "cityId": "7700000000000",
            "streetId": null,
            "buildingId": null,
            "pickupPointId": "1068467"
        },
        "deliveryMethod": {
            "deliveryPrice": "0.00",
            "deliveryDate": null,
            "deliveryIntervalFrom": null,
            "deliveryIntervalTo": null,
            "deliveryIntervalId": 512111123,
            "deliveryDateMin": "2020-02-16",
            "deliveryDateMax": "2020-02-19",
            "hasIntervals": false,
            "shippingMethodName": "СДЭК ПВЗ с примеркой",
            "shippingMethodCode": "cdek_branch_tryon",
            "serviceLevelTypeCode": "economy",
            "serviceLevelTypeName": "С примеркой",
            "storageDays": 2,
            "cutOff":"2020-02-04 03:00:00",
            "shippingMethodTypeCode": "pickup"
        },
        "customer": {
            "firstName": "Ольга",
            "lastName": "Щербинская",
            "middleName": "Викторовна",
            "phone": "+79666666667",
            "email": "olala@mail.ru"
        },
        "tracking": {
            "id": "CZ20018856",
            "url": "http://lmexpress.ru/tracking/CZ20018856"
        },
        "rejectPrice": 150,
        "comment": "+79666666667",
        "itemQuantity": 2,
        "confirmationFailedCode":null,
        "shippingType": "crossdocking",
        "externalTrackingNumber": {
            "PACK85773844":"PACK85773844",
            "PACK85773845":"PACK85773845"
        },
        "date": "2018-02-14 18:50:38",
        "sequenceNumber": 3
    }
Изменение статуса товара (тип нотификации itemStatusChange)
{
  "type": "itemStatusChanged",
  "trackingId": "20018856",
  "data": {
    "id": "CZ20018856",
    "status": "Delivered",
    "paymentMethod": "COD",
    "fullSum": "3116",
    "rejectPrice": 150,
    "deliveryPrice": "0.00",
    "paymentDate": null,
    "comment": "",
    "itemQuantity": 4,
    "shippingType": "crossdocking",
    "externalTrackingNumber": {
      "PACK53443745":"PACK53443745"
    },
    "confirmationFailedCode": null,
    "confirmationFailedReason": null,
    "createdAt": "2019-12-09",
    "updatedAt": "2019-12-12 16:11:30",
    "currency": "rub",
    "dates": {
      "delivered": "2019-12-11 19:05:44",
      "shipped": "2019-12-09 23:40:27"
    },
    "items": [
      {
        "id": 12337352,
        "datamatrix": null,
        "sku": "84475493-103-XXS",
        "description": "Джинсы c принтом",
        "paidPrice": 779,
        "statusChangeReason": null,
        "totalDiscount": "0.00",
        "size": null,
        "status": "Returned",
        "finalERPStatus": "reject"
      },
      {
        "id": 12337353,
        "datamatrix": "010467003301005321gJk6o54AQBJfX2406401",
        "sku": "84394863-103-XS",
        "description": "Джинсы с принтом",
        "paidPrice": 779,
        "statusChangeReason": null,
        "totalDiscount": "0.00",
        "size": null,
        "status": "Returned",
        "finalERPStatus": "reject"
      },
      {
        "id": 12337354,
        "datamatrix": null,
        "sku": "476347654-094-XS",
        "description": "Футболка",
        "paidPrice": 779,
        "statusChangeReason": null,
        "totalDiscount": "0.00",
        "size": null,
        "status": "Delivered",
        "finalERPStatus": "sold"
      },
      {
        "id": 12337355,
        "datamatrix": null,
        "sku": "1911006705-463-XS",
        "description": "Джинсовая куртка",
        "paidPrice": 779,
        "statusChangeReason": null,
        "totalDiscount": "0.00",
        "size": null,
        "status": "Returned",
        "finalERPStatus": "reject"
      }
    ],
    "deliveryMethod": {
      "deliveryPrice": "0.00",
      "deliveryDate": "2019-12-10",
      "deliveryIntervalFrom": "10:00",
      "deliveryIntervalTo": "21:00",
      "deliveryIntervalId": 1131006195,
      "deliveryDateMin": null,
      "deliveryDateMax": null,
      "hasIntervals": true,
      "shippingMethodName": "Курьерская доставка Lamoda Express",
      "shippingMethodCode": "lamoda",
      "serviceLevelTypeCode": "plus",
      "serviceLevelTypeName": "C примеркой",
      "storageDays": null,
      "cutOff": null,
      "shippingMethodTypeCode": "delivery_service"
    },
    "tracking": {
      "id": "CZ20018856",
      "url": "http://lmexpress.ru/tracking/CZ20018856"
    },
    "customer": {
      "firstName": "Елена",
      "lastName": "Рос",
      "middleName": "Викторовна",
      "phone": "+79016666667",
      "email": "roselenatest@mail.ru"
    },
    "shippingAddress": {
      "zipcode": "115114",
      "region": "Москва",
      "city": "Москва",
      "street": "Летниковская",
      "houseNum": "д.4 с1",
      "apartment": "909",
      "cityId": "7700000000000",
      "streetId": "77000000000170700",
      "buildingId": "770000000001707000089",
      "pickupPointId": null
    },
    "date": "2019-12-12 16:11:30",
    "sequenceNumber": 5
  }
Изменение статуса поставки (тип нотификации ShipmentStatusChanged)
{
    "type": "fulfilmentShipmentStatusChanged",
    "trackingId": "TM_0729-2018",
    "data": {
        "id": "MPG20017",
        "shipmentId": "TM_0729-2018",
        "date": "2019-03-07",
        "status": "confirmed",
        "itemQuantity": 13, 
        "priceSum": 43600,
        "receipt": 0,
        "accepted": 0,
        "surplus": 0,   
        "missing": 0,
        "damaged": 0,
        "unknownSurplus": 0,
        "updatedAt": "2019-03-06 14:05:38",
        "items": [
            {
                "sku": "SELLERSK082",
                "ean": "4615211329251",
                "quantity": 3,
                "price": 1200,
                "receipt": 0,
                "accepted": 0,
                "surplus": 0,   
                "missing": 0,
                "damaged": 0,
                "datamatrixes":[
                  "010463007001487221ojilxutZBczMt2406403",
                  "010467003201035328fkt6o59MBLJzA2406401",
                  "010467003301005321gJk6o54AQBJfX2406483"
                ]
            },
            {
                "sku": "SELLERSK107",
                "ean": "5615211529384",
                "quantity": 10,
                "price": 4000,
                "receipt": 0,
                "accepted": 0,
                "surplus": 0,   
                "missing": 0,
                "damaged": 0
            }
          ]
    }
Помогла эта информация?
Да
Нет
Спасибо за отзыв
0/1000
Отправить
Статусы заказов и товаров
Переотправка нотификаций