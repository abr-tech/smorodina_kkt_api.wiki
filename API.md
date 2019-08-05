# Методы

Методы – это функции которые можно выполнить отправив POST запрос в систему по адресу https://коннект.смородина.онлайн/kktgate/api/

Запрос должен содержать JSON body и иметь кодировку UTF-8


## Test
> Метод для проверки API запросов.

#### Параметры
> В этот метод можно передать любые параметры, все переданные данные попадут в объект result.requestData в JSON ответ

#### Пример запроса

`POST -> /kktgate/api/Test`
````
{
  "hi": "Привет касса"
}
````

#### Пример ответа
````
{
    "ok": true,
    "code": 0,
    "message": "OK",
    "result": {
        "session": "d87dd67e-a04c-4149-9c14-b67b658d4ffa",
        "requestData": {
            "hi": "Привет касса"
        }
    }
}
````


## Receipt
> Метод для формирование фискального чека (добавляет чек в очередь на обработку). После вызова метода через несколько секунд организация получит [нотификацию](./Нотификации) с данными чека

#### Параметры

| Параметр        | Тип      | Описание                                              |
| --------------- | -------- | ----------------------------------------------------- |
| appId           | string!  | ID приложения (из договора)                           |
| appSecret       | string!  | Пароль приложения (из договора)                       |
| id              | string!  | Уникальный идентификатор заказа                       |
| inn             | string!  | ИНН Организации                                       |
| customerContact | string!  | Почта покупателя                                      |
| taxationSystem  | int!*    | Система налогообложения (см. Системы налогообложения) |
| type            | int!*    | Признак расчета (см. Признаки расчета)                |
| positions       | array!   | Список товаров/услуг                                  |
| payments        | array!   | Список платежей                                       |

#### Position

| Параметр             | Тип      | Описание                                                |
| -------------------- | -------- | ------------------------------------------------------- |
| text                 | string!  | Наименование товара (128 символов ограничение) (1030)   |
| quantity             | float!   | Колличество (1023)                                      |
| price                | float!   | Стоимость товара/услуги (1079)                          |
| tax                  | int!*    | Ставки НДС (1199)                                       |
| paymentMethodType    | int!*    | Признак способа расчета                                 |
| paymentSubjectType   | int!*    | Признак предмета расчета (1212)                         |
| nomenclatureCode     | base64?  | Номекулатура (до 32 байт) (1162)                        |

#### Payment

| Параметр             | Тип      | Описание                                         |
| -------------------- | -------- | ------------------------------------------------ |
| type                 | int!*    | Тип оплаты:                                      |
| amount               | float!   | Сумма платежа в рублях                           |

> * - Параметр не обязателен если в настройках организации заполнено значение по умолчанию

#### Пример запроса

`POST -> /kktgate/api/Receipt`
````
{
  "appId":"28c2126d-0a6e-4b4c-b937-0c08d3e41f51", //Идентификатор приложения
  "appSecret":"00ga0lgf4cft", //Пароль приложения
  "inn":"7725713770", //Инн организации
  "id":"12345", //Уникальный идентификатор заказа
  "customerContact":"a.babyuk@abr-region.ru", //Почта клиента куда будет отправлен чек 
  "taxationSystem": 0, //Система налогообложения
  "type": 1, //Признак расчетов
  "positions": [
    {
      "text": "Билет в кино", //Наименование товара
      "quantity": 1, //Количество
      "price": 700.00, //Сумма в рублях
      "tax": 1, //Ставка НДС
      "paymentMethodType": 4, //Ставка НДС
      "paymentSubjectType": 4, //Метод платежа
      "nomenclatureCode": "MTIzNDU2Nzg5MA==" //Штрихкод
    }
  ],
  "payments": [
    {
      "type": 2, //Тип платежа
      "amount": 700.00 /Сумма платежа
    }
  ]
}
````

#### Пример ответа
````
{
    "ok": true,
    "code": 0,
    "message": "Added in queue",
    "result": {
        "id": "12345"
    }
}
````

## ReceiptSync
> Метод для формирование фискального чека в синхронном режиме. Метод возвращает данные чека после ответа от ОФД

`После вызова метода нотификация не будет отправлена!`

`Время ответа зависит от количества ККТ, если у вас 1 ККТ необходимо отправлять запросы ReceiptSync синхронно! То есть после получения ответа от пред идущего запроса.`

#### Параметры

| Параметр        | Тип      | Описание                                              |
| --------------- | -------- | ----------------------------------------------------- |
| appId           | string!  | ID приложения (из договора)                           |
| appSecret       | string!  | Пароль приложения (из договора)                       |
| id              | string!  | Уникальный идентификатор заказа                       |
| inn             | string!  | ИНН Организации                                       |
| customerContact | string!  | Почта покупателя                                      |
| taxationSystem  | int!*    | Система налогообложения (см. Системы налогообложения) |
| type            | int!*    | Признак расчета (см. Признаки расчета)                |
| positions       | array!   | Список товаров/услуг                                  |
| payments        | array!   | Список платежей                                       |

#### Position

| Параметр             | Тип      | Описание                                         |
| -------------------- | -------- | ------------------------------------------------ |
| text                 | string!  | Наименование товара (128 символов ограничение)   |
| quantity             | float!   | Колличество                                      |
| price                | float!   | Стоимость товара/услуги                          |
| tax                  | int!*    | Ставки НДС                                       |
| paymentMethodType    | int!*    | Признак способа расчета                          |
| paymentSubjectType   | int!*    | Признак предмета расчета                         |
| nomenclatureCode     | base64?  | Номекулатура (до 32 байт)                        |

#### Payment

| Параметр             | Тип      | Описание                                         |
| -------------------- | -------- | ------------------------------------------------ |
| type                 | int!*    | Тип оплаты:                                      |
| amount               | float!   | Сумма платежа в рублях                           |

> * - Параметр не обязателен если в настройках организации заполнено значение по умолчанию

#### Пример запроса

`POST -> /kktgate/api/ReceiptSync`
````
{
  "appId":"28c2126d-0a6e-4b4c-b937-0c08d3e41f51", //Идентификатор приложения
  "appSecret":"00ga0lgf4cft", //Пароль приложения
  "inn":"7725713770", //Инн организации
  "id":"12345", //Уникальный идентификатор заказа
  "customerContact":"a.babyuk@abr-region.ru", //Почта клиента куда будет отправлен чек 
  "taxationSystem": 0, //Система налогообложения
  "type": 1, //Признак расчетов
  "positions": [
    {
      "text": "Билет в кино", //Наименование товара
      "quantity": 1, //Количество
      "price": 700.00, //Сумма в рублях
      "tax": 1, //Ставка НДС
      "paymentMethodType": 4, //Ставка НДС
      "paymentSubjectType": 4, //Метод платежа
      "nomenclatureCode": "MTIzNDU2Nzg5MA==" //Штрихкод
    }
  ],
  "payments": [
    {
      "type": 2, //Тип платежа
      "amount": 700.00 /Сумма платежа
    }
  ]
}
````

#### Пример ответа
````
{
    "ok": true,
    "code": 0,
    "message": "OK",
    "result": {
          "id": "0133ce16b64ee4ae8e766d7b5b9d3f360d3d",
          "deviceSN": "1400000000000052",
          "deviceRN": "0000000400054952",
          "fsNumber": "9999078900001341",
          "ofdName": "ООО \"Ярус\" (\"ОФД-Я\")",
          "ofdWebsite": "www.ofd-ya.ru",
          "ofdinn": "7728699517",
          "fnsWebsite": "www.nalog.ru",
          "companyINN": "7725713770",
          "companyName": "ООО \"Кинопортал\"",
          "documentNumber": 4110,
          "shiftNumber": 2961,
          "documentIndex": 2667,
          "processedAt": "2018-08-17T10:19:00",
          "content": {
            "type": 1,
            "positions": [
              {
                "quantity": 1,
                "price": 700.00,
                "tax": 1,
                "text": "Билет в кино",
                "paymentMethodType": 4,
                "paymentSubjectType": 4
              }
            ],
            "checkClose": {
              "payments": [
                {
                  "type": 2,
                  "amount": 700.00
                }
              ],
              "taxationSystem": 0
            },
            "customerContact": "test12345@mail.ru"
          },
          "change": 0,
          "fp": "364831178"
        },
    }
}
````

## Correction
> Метод для формирование фискального чека коррекции (добавляет чек в очередь на обработку). После вызова метода через несколько секунд организация получит [нотификацию](./Нотификации) с данными чека

#### Параметры

| Параметр        | Тип      | Описание                                              |
| --------------- | -------- | ----------------------------------------------------- |
| appId           | string!  | ID приложения (из договора)                           |
| appSecret       | string!  | Пароль приложения (из договора)                       |
| id              | string!  | Уникальный идентификатор заказа                       |
| inn             | string!  | ИНН Организации                                       |
| content         | object!  | Параметры чека коррекции                              |

#### Content

| Параметр             | Тип      | Описание                                                                |
| -------------------- | -------- | ----------------------------------------------------------------------- |
| type                 | number!  | Признак расчета (только приход либо расхд)                              |
| correctionType       | number!  | Тип коррекции                                                           |
| description          | string!  | Описание коррекции                                                      |
| causeDocumentDate    | string!  | Дата совершения корректируемого расчета                                 |
| causeDocumentNumber  | string!  | Номер корректируемого документа                                         |
| taxationSystem       | number!  | Системы налогооблажения                                                 |
| totalSum             | number!  | Сумма расчета, указанного в чеке (БСО)                                  |
| cashSum              | number?  | Сумма по чеку наличными                                                 |
| eCashSum             | number?  | Сумма по чеку электронными                                              |
| prepaymentSum        | number?  | Сумма по чеку предоплатой (зачет аванса и (или) предыдущих платежей)    |
| postpaymentSum       | number?  | Сумма по чеку постоплатой (кредит)                                      |
| otherPaymentTypeSum  | number?  | Сумма по чеку встречным предоставлением                                 |
| tax1Sum              | number?  | Сумма НДС чека по ставке 18%                                            |
| tax2Sum              | number?  | Сумма НДС чека по ставке 10%                                            |
| tax3Sum              | number?  | Сумма расчета по чеку с НДС по ставке 0%                                |
| tax4Sum              | number?  | Сумма расчета по чеку без НДС                                           |
| tax5Sum              | number?  | Сумма НДС чека по расч. ставке 18/118                                   |
| tax6Sum              | number?  | Сумма НДС чека по расч. ставке 10/110                                   |
| settlementAddress    | string?  | Адрес расчетов                                                          |
| settlementPlace      | string?  | Место расчетов                                                          |

#### Пример запроса

`POST -> /kktgate/api/Correction`
````
{
  "appId": "ca53738c-c443-466e-9ff3-329ffb46bc65",
  "appSecret": "0ktnzfeerwi",
  "id": "12345",
  "inn": "7725713770",
  "content": {
    "correctionType": 1,
    "type": 1,
    "description": "Не хочу но надо",
    "causeDocumentDate": "2017-08-10T00:00:00",
    "causeDocumentNumber": "ФЗ-54",
    "totalSum": 17.25,
    "cashSum": 1.23,
    "eCashSum": 2.34,
    "prepaymentSum": 5.67,
    "postpaymentSum": 4.56,
    "otherPaymentTypeSum": 3.45,
    "tax1Sum": 1.34,
    "tax2Sum": 2.34,
    "tax3Sum": 3.34,
    "tax4Sum": 4.34,
    "tax5Sum": 5.34,
    "tax6Sum": 6.34,
    "taxationSystem": 1
  }
}
````

#### Пример ответа
````
{
    "ok": true,
    "code": 0,
    "message": "Added in queue",
    "result": {
        "session: "d87dd67e-a04c-4149-9c14-b67b658d4ffa",
        "receipt_id": "cjkxnyco601lc0800uzmzt57n"
    }
}
````

## CorrectionSync
> Метод для формирование фискального чека коррекции в синхронном режиме. Метод возвращает данные чека после ответа от ОФД

#### Параметры

| Параметр        | Тип      | Описание                                              |
| --------------- | -------- | ----------------------------------------------------- |
| appId           | string!  | ID приложения (из договора)                           |
| appSecret       | string!  | Пароль приложения (из договора)                       |
| id              | string!  | Уникальный идентификатор заказа                       |
| inn             | string!  | ИНН Организации                                       |
| content         | object!  | Параметры чека коррекции                              |

#### Content

| Параметр             | Тип      | Описание                                                                |
| -------------------- | -------- | ----------------------------------------------------------------------- |
| type                 | number!  | Признак расчета (только приход либо расхд)                              |
| correctionType       | number!  | Тип коррекции                                                           |
| description          | string!  | Описание коррекции                                                      |
| causeDocumentDate    | string!  | Дата совершения корректируемого расчета                                 |
| causeDocumentNumber  | string!  | Номер корректируемого документа                                         |
| taxationSystem       | number!  | Системы налогооблажения                                                 |
| totalSum             | number!  | Сумма расчета, указанного в чеке (БСО)                                  |
| cashSum              | number?  | Сумма по чеку наличными                                                 |
| eCashSum             | number?  | Сумма по чеку электронными                                              |
| prepaymentSum        | number?  | Сумма по чеку предоплатой (зачет аванса и (или) предыдущих платежей)    |
| postpaymentSum       | number?  | Сумма по чеку постоплатой (кредит)                                      |
| otherPaymentTypeSum  | number?  | Сумма по чеку встречным предоставлением                                 |
| tax1Sum              | number?  | Сумма НДС чека по ставке 20%                                            |
| tax2Sum              | number?  | Сумма НДС чека по ставке 10%                                            |
| tax3Sum              | number?  | Сумма расчета по чеку с НДС по ставке 0%                                |
| tax4Sum              | number?  | Сумма расчета по чеку без НДС                                           |
| tax5Sum              | number?  | Сумма НДС чека по расч. ставке 18/118                                   |
| tax6Sum              | number?  | Сумма НДС чека по расч. ставке 10/110                                   |
| settlementAddress    | string?  | Адрес расчетов                                                          |
| settlementPlace      | string?  | Место расчетов                                                          |

#### Пример запроса

`POST -> /kktgate/api/CorrectionSync`
````
{
  "appId": "ca53738c-c443-466e-9ff3-329ffb46bc65",
  "appSecret": "0ktnzfeerwi",
  "id": "12345",
  "inn": "7725713770",
  "content": {
    "correctionType": 1,
    "type": 1,
    "description": "Не хочу но надо",
    "causeDocumentDate": "2017-08-10T00:00:00",
    "causeDocumentNumber": "ФЗ-54",
    "totalSum": 17.25,
    "cashSum": 1.23,
    "eCashSum": 2.34,
    "prepaymentSum": 5.67,
    "postpaymentSum": 4.56,
    "otherPaymentTypeSum": 3.45,
    "tax1Sum": 1.34,
    "tax2Sum": 2.34,
    "tax3Sum": 3.34,
    "tax4Sum": 4.34,
    "tax5Sum": 5.34,
    "tax6Sum": 6.34,
    "taxationSystem": 1
  }
}
````

#### Пример ответа
````
{
  "ok": true,
  "code": 0,
  "message": "OK",
  "result": {
    "id": "12345",
    "deviceSN": "1400000000000052",
    "deviceRN": "0000000400054952",
    "fsNumber": "9999078900001341",
    "ofdName": "ООО "Ярус" ("ОФД-Я")",
    "ofdWebsite": "www.ofd-ya.ru",
    "ofdinn": "7728699517",
    "fnsWebsite": "www.nalog.ru",
    "companyINN": "7725713770",
    "companyName": "ООО "Кинопортал"",
    "documentNumber": 166,
    "shiftNumber": 8893,
    "documentIndex": 9606,
    "processedAt": "2018-12-21T13:52:00",
    "content": {
      "correctionType": 1,
      "type": 1,
      "description": "Не хочу но надо",
      "causeDocumentDate": "2017-08-10T00:00:00",
      "causeDocumentNumber": "ФЗ-54",
      "totalSum": 17.25,
      "cashSum": 1.23,
      "eCashSum": 2.34,
      "prepaymentSum": 5.67,
      "postpaymentSum": 4.56,
      "otherPaymentTypeSum": 3.45,
      "tax1Sum": 1.34,
      "tax2Sum": 2.34,
      "tax3Sum": 3.34,
      "tax4Sum": 4.34,
      "tax5Sum": 5.34,
      "tax6Sum": 6.34,
      "taxationSystem": 1
    },
    "change": 0,
    "fp": "998143741"
  }
}
````

## ReceiptInfo
> Метод возвращает чек по его идентификатору и инн организации, если чек еще не создан receipt будет null

#### Пример запроса

`POST -> /kktgate/api/ReceiptInfo`
````
{
  "appId":"28c2126d-0a6e-4b4c-b937-0c08d3e41f51", //Идентификатор приложения
  "appSecret":"00ga0lgf4cft", //Пароль приложения
  "receiptId":"12345", //Уникальный идентификатор заказа
  "inn":"7725713770", //ИНН организции
}
````

#### Пример ответа
````
{
    "ok": true,
    "code": 0,
    "message": "OK",
    "result": {
        "dt_create": "2018-08-17T13:10:18.410Z",
        "receipt": {
            "id": "0133ce16b64ee4ae8e766d7b5b9d3f360d3d",
            "deviceSN": "1400000000000052",
            "deviceRN": "0000000400054952",
            "fsNumber": "9999078900001341",
            "ofdName": "ООО \"Ярус\" (\"ОФД-Я\")",
            "ofdWebsite": "www.ofd-ya.ru",
            "ofdinn": "7728699517",
            "fnsWebsite": "www.nalog.ru",
            "companyINN": "7725713770",
            "companyName": "ООО \"Кинопортал\"",
            "documentNumber": 4110,
            "shiftNumber": 2961,
            "documentIndex": 2667,
            "processedAt": "2018-08-17T10:19:00",
            "content": {
                "type": 1,
                "positions": [
                    {
                        "quantity": 1,
                        "price": 700.00,
                        "tax": 1,
                        "text": "Билет в кино",
                        "paymentMethodType": 4,
                        "paymentSubjectType": 4
                    }
                ],
                "checkClose": {
                    "payments": [
                        {
                            "type": 2,
                            "amount": 700.00
                        }
                    ],
                    "taxationSystem": 0
                },
                "customerContact": "test12345@mail.ru"
            },
            "change": 0,
            "fp": "364831178"
        },
    }
}
````

## GetNotifications
> Метод для получение архивных нотификаций.

`POST -> /kktgate/api/GetNotifications`
````
{
  "appId":"28c2126d-0a6e-4b4c-b937-0c08d3e41f51", //Идентификатор приложения
  "appSecret":"00ga0lgf4cft", //Пароль приложения
}
````

#### Пример ответа
````
{
    "ok": true,
    "code": 0,
    "message": "OK",
    "result": 10 //Количество неотправленных уведомлений, которые будут отправлены
}
````


# Нотификации

Нотификации – это уведомления приложения о успешной обработке чека. В уведомлении передается номер чека и сам чек.

#### Нотификации по http(s)

Система может уведомлять организацию об успешной обработке чека.
Для этого в настройках приложения необходимо указать **URL для уведомлений**, на который будет отправляться **POST**-запросы с чеком

[Как использовать? 📔](./Нотификации)