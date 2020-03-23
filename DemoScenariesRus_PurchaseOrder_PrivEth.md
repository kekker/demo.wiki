# Сценарий Purchase order

Сценарий демонстрирует распространение сделки по узлам и переключение статуса сделки.

Данный сценарий проводится в кластере **Private Ethereum (PrivEth)**.

Используется предустановленный смарт-контракт с типом сделки `FirstDeal` (без карты переходов).

### Сценарий заключается в последовательном исполнении следующих шагов:
1. На узле `PrivEth-1` создается сделка с атрибутами `DocNumber=123, Item=Pepper, DeliveryDate=2020-08-08, Quantity=10`
2. Убеждаемся в приходе сделки на узлы `PrivEth-1, PrivEth-2`
3. На узле `PrivEth-1` переключаем статус сделки в `"Issued"`
4. Убеждаемся в переключении статуса сделки на узлах `PrivEth-1, PrivEth-2` в `"Issued"` 
5. На узле `PrivEth-2` переключаем статус сделки в `"Adjusted"`, добавляем атрибут `PaymentDate=2020-01-02` и изменяем атрибут `DeliveryDate=2020-08-09`
6. Убеждаемся в переключении статуса сделки на узлах `PrivEth-1, PrivEth-2` в `"Adjusted"`
7. На узле `PrivEth-1` переключаем статус сделки в `Ordered`
8. Убеждаемся в переключении статуса сделки на узлах `PrivEth-1, PrivEth-2` в `"Adjusted"`

> **ВНИМАНИЕ!** В примерах вызовов подставлен идентификатор пробной сделки (UID) - Вам надо подставлять вместо него идентификатор, полученный при создании сделки на шаге 1.

> **ВНИМАНИЕ!** В запросах в заголовке **CHANNEL**, **AUHORIZATION** необходимо использовать полученный Вами при регистрации персональный идентификатор. Это позволит не мешать одновременной работе нескольких пользователей, а также облегчит работу службы Технической поддержки при возникновении у Вас каких-либо вопросов. В примерах запросов используется персональный идентификатор Demo.

## 1. Создание сделки

Используется вызов `POST`-метода `/api/deals/`. В качестве данных запроса указывается json-спецификация сделки, в нашем случае:
```
{
  "dealUid": null,
  "kind": "FirstDeal",
  "parties": [
    {
      "key": "CLIENT2",
      "role": "Seller"
    },
    {
      "key": "CLIENT1",
      "role": "Buyer"
    }
  ],
  "parameters": [
    {
      "key": "DocNumber",
      "value": "123"
    },
    {
      "key": "Item",
      "value": "Pepper"
    },
    {
      "key": "DeliveryDate",
      "value": "2020-08-08"
    },
    {
      "key": "Quantity",
      "value": "10"
    }
  ]
}
```
<table>
  <tr>
    <th>Пример вызова</th>
    <th>Пример ответа</th>
  </tr>
  <tr>
    <td>
<pre>
  curl --request POST 'http://democlient1.kekker.com/api/deals' 
--header 'Content-Type: application/json' 
--header 'Channel: Demo' 
--header 'Authorization: Basic S2Vra2VyVXNlcjp6RGZqbTMz' 
--data-raw '{
  "dealUid": null,
  "kind": "FirstDeal",
  "parties": [
    {
      "key": "CLIENT2",
      "role": "Seller"
    },
    {
      "key": "CLIENT1",
      "role": "Buyer"
    }
  ],
  "parameters": [
    {
      "key": "DocNumber",
      "value": "123"
    },
    {
      "key": "Item",
      "value": "Pepper"
    },
    {
      "key": "DeliveryDate",
      "value": "2020-08-08"
    },
    {
      "key": "Quantity",
      "value": "10"
    }
  ]
}'
</pre>
    </td>
    <td>Если всё хорошо - код ответа 200. В теле ответа прийдет идентификатор сделки [UID]</td>
  </tr>
</table>

## 2. Убеждаемся в приходе сделки на узлы `PrivEth-1`, `PrivEth-2`
Используется вызов `GET`-метода `/api/deals/{UID}`. Где `{UID}` - идентификатор нашей сделки

> Перед выполнением запросов лучше выдержать паузу в 5-6 минут после шага [1]

## 3. На узле `PrivEth-1` переключаем статус сделки в `Issued`

Используется вызов `POST`-метода `/api/deals/setstatus`. В качестве данных запроса указывается json-спецификация нового состояния сделки, в нашем случае:

```
{
  "dealUid": "{UID}",
  "status": "Issued___",
  "remark": null,
  "parameters": []
}
```
<table>
  <tr>
    <th>Пример вызова</th>
    <th>Пример ответа</th>
  </tr>
  <tr>
    <td>
      <pre>
curl --request POST 'http://democlient1.kekker.com/api/deals/setstatus' 
--header 'Content-Type: application/json' 
--header 'Channel: Demo' 
--header 'Accept: application/json' 
--data-raw '{
  "dealUid": "{UID}",
  "status": "Issued___",
  "remark": null,
  "parameters": []
}'
      </pre>
    </td>
    <td>Если всё хорошо - код ответа 200. Тело ответа пустое.</td>
  </tr>
</table>

## 5. На узле `PrivEth-2` переключаем статус сделки в `Adjusted`, добавляем атрибут `PaymentDate` и изменяем атрибут `DeliveryDate`

Используется вызов `POST`-метода `/api/deals/setstatus`. В качестве данных запроса указывается json-спецификация нового состояния сделки, в нашем случае:

```
{
  "dealUid": "{UID}",
  "status": "Adjusted_",
  "remark": "2",
  "parameters": [
  	{
      "key": "PaymentDate",
      "value": "2020-01-02"
    },
    {
      "key": "DeliveryDate",
      "value": "2020-08-09"
    }
  	]
}
```
<table>
  <tr>
    <th>Пример вызова</th>
    <th>Пример ответа</th>
  </tr>
  <tr>
    <td>
      <pre>
curl --request POST 'http://democlient2.kekker.com/api/deals/setstatus' 
--header 'Content-Type: application/json' 
--header 'Channel: Demo' 
--header 'Accept: application/json' 
--data-raw '{
  "dealUid": {UID},
  "status": "Adjusted_",
  "remark": null,
  "parameters": [
  	{
      "key": "PaymentDate",
      "value": "2020-01-02"
    },
    {
      "key": "DeliveryDate",
      "value": "2020-08-09"
    }
  	]
}'
      </pre>
    </td>
    <td>Если всё хорошо - код ответа 200. Тело ответа пустое.</td>
  </tr>
</table>

## 7. На узле `PrivEth-1` переключаем статус сделки в `Ordered`

Используется вызов `POST`-метода `/api/deals/setstatus`. В качестве данных запроса указывается json-спецификация нового состояния сделки, в нашем случае:

```
{
  "dealUid": {UID},
  "status": "Ordered__",
  "remark": null,
  "parameters": []
}
```

<table>
  <tr>
    <th>Пример вызова</th>
    <th>Пример ответа</th>
  </tr>
  <tr>
    <td>
      <pre>
curl --request POST 'http://democlient1.kekker.com/api/deals/setstatus' 
--header 'Content-Type: application/json' 
--header 'Channel: Demo' 
--header 'Accept: application/json' 
--data-raw '{
  "dealUid": "856b6bb4-3a72-4e81-b34d-33966e46b268",
  "status": "Ordered__",
  "remark": null,
  "parameters": []
}'
      </pre>
    </td>
    <td>Если всё хорошо - код ответа 200. Тело ответа пустое.</td>
  </tr>
</table>