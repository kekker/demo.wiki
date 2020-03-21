# Purchase Order issue, adjustment and order.

This scenario is conducted in a **Private Ethereum (PrivEth)**.
The scenario demonstrates the distribution of a transaction among nodes and switching the status of a transaction.
It uses a predefined smart contract with FirstDeal transaction type.

Buyer issues a Purchase Order to the outside Seller, initiating the sales transaction. 
Buyer provides the Purchase Order optional information:
* Number of the Purchase Order
* Items being purchased 
* Delivery date 
* Quantity
and other the payment terms, ship-to address, invoicing instructions and the name of the purchasing office. 
Seller makes adjustments (if allowed to) and accepts the purchase order (it becomes a binding contract on both the buyer and seller).

### Transaction parties
Buyer: node PrivEth-1
Seller: node PrivEth-2

### Status transition map (non-controlled)
* Created
* Issued
* Adjusted
* Ordered

### Steps
* Buyer на свое узле PrivEth-1 создает заказ на поставку товара Purchase Requisition со следующими свободными атрибутами: DocNumber=123, Item=Pepper, DeliveryDate=2020-08-08, Quantity=10, 
* Убеждаемся в приходе сделки на узлы Buyer PrivEth-1, Seller PrivEth-2
* Buyer на своем узле PrivEth-1 переключает статус сделки в Issued
* Убеждаемся в приходе изменения статуса сделки на узлы Buyer PrivEth-1, Seller PrivEth-2
* Seller на свое узле PrivEth-2 переключает статус сделки в Adjusted, добавляет новый атрибут PaymentDate=2020-01-02 и изменяем атрибут DeliveryDate=2020-08-09 (доставка возможна в эту дату)
* Убеждаемся в приходе изменения сделки на узлы Buyer PrivEth-1, Seller PrivEth-2
* Buyer на свое узле PrivEth-1 переключает статус сделки в Ordered
* Убеждаемся в приходе изменения сделки на узлы Buyer PrivEth-1, Seller PrivEth-2.


Данный сценарий проводится в кластере **Private Ethereum (PrivEth)**.

Используется предустановленный смарт-контракт с типом сделки `FirstDeal` (без карты переходов).

### Сценарий заключается в последовательном исполнении следующих шагов:
1. На узле `PrivEth-1` создается сделка с атрибутами `DocNumber, DocDate, DocSumma`
2. На узле `PrivEth-1` переключаем статус сделки в `Status1`
3. Убеждаемся в приходе сделки на узлы `PrivEth-1, PrivEth-2`, а также в отсутствии сделки на узле `PrivEth-3`
4. На узле `PrivEth-2` переключаем статус сделки в `Status2`, добавляем атрибут `PaymentDate` и изменяем атрибут `DocSumma`
5. Убеждаемся в приходе изменения сделки на узлы `PrivEth-1, PrivEth-2`
6. На узле `PrivEth-1` переключаем статус сделки в `Closed`
7. Убеждаемся в приходе изменения сделки на узлы `PrivEth-1, PrivEth-2`, а также в том, что на узле `PrivEth-3` сделки по-прежнему нет

> **ВНИМАНИЕ!** В примерах вызовов подставлен идентификатор пробной сделки (UID) - Вам надо подставлять вместо него идентификатор, полученный при создании сделки на шаге 1.

> **ВНИМАНИЕ!** В запросах в заголовке **CHANNEL**, **AUHORIZATION** необходимо использовать полученный Вами при регистрации персональный идентификатор. Это позволит не мешать одновременной работе нескольких пользователей, а также облегчит работу службы Технической поддержки при возникновении у Вас каких-либо вопросов. В примерах запросов используется персональный идентификатор Demo.

## 1. Создание сделки
### Создание сделки состоит из следующих шагов:
* Получение идентификатора сделки
* Проверка отсутствия сделки на других узлах (этот шаг носит чисто демонстрационный характер, дабы убедится, что сделки нигде "заранее" нет и ее репликация произойдет только после создания)
* Собственно создание сделки

### Получение идентификатора сделки
Используется вызов `GET`-метода `/api/uid`. Метод возвращает `GUID`, который может быть однократно использован для создания сделки

<table>
  <tr>
    <th>Пример вызова</th>
    <th>Пример ответа</th>
  </tr>
  <tr>
    <td>
         curl -X GET "http://democlient1.kekker.com/api/uid" -H "accept: text/plain" -H "Authorization: Basic S2Vra2VyVXNlcjp6RGZXXXXX" -H "channel: Demo"
    </td>
    <td>"840a0671-4afa-4f87-9f3f-12c252bXXXXX"</td>
  </tr>
</table>

### Проверка отсутствия сделки
Используется вызов `GET`-метода `/api/deals/{UID}`. Где `{UID}` - идентификатор сделки, например, полученный на предыдущем шаге

<table>
  <tr>
    <th>Пример вызовов (отличие в URL узла) </th>
    <th>Пример ответа</th>
  </tr>
  <tr>
    <td>
         curl -X GET "http://democlient1.kekker.com/api/deals/840a0671-4afa-4f87-9f3f-12c252bXXXXX" -H "accept: text/plain" -H "Authorization: Basic S2Vra2VyVXNlcjp6RGZXXXXX" -H "channel: Demo"
    </td>
    <td> { "ErrorMessage": "Deal not found" }</td>
  </tr>
  <tr>
    <td>
         curl -X GET "http://democlient2.kekker.com/api/deals/840a0671-4afa-4f87-9f3f-12c252bXXXXX" -H "accept: text/plain" -H "Authorization: Basic S2Vra2VyVXNlcjp6RGZXXXXX" -H "channel: Demo"
    </td>
    <td> </td>
  </tr>
  <tr>
    <td>
         curl -X GET "http://democlient3.kekker.com/api/deals/840a0671-4afa-4f87-9f3f-12c252bXXXXX" -H "accept: text/plain" -H "Authorization: Basic S2Vra2VyVXNlcjp6RGZXXXXX" -H "channel: Demo"
    </td>
    <td> </td>
  </tr>
</table>

### Создание сделки
Используется вызов `POST`-метода `/api/deals/`. В качестве данных запроса указывается json-спецификация сделки, в нашем случае:
```
{
  "dealUid": "[UID]",
  "kind": "FirstDeal",
  "parties": [  {  "key": "CLIENT1", "role": "Role1" },
                {  "key": "ClIENT2", "role": "Role2" }
             ],
  "parameters": [  { "key": "DocNumber",  "value": "1"          },
                   { "key": "DocDate",    "value": "11.02.2020" },
                   { "key": "DocSumma",   "value": "10000"      }
                ],
  "parentDealUid": null
}
```
<table>
  <tr>
    <th>Пример вызова</th>
    <th>Пример ответа</th>
  </tr>
  <tr>
    <td>
         curl -X POST "http://democlient1.kekker.com/api/deals" -H "accept: text/plain" -H "Content-Type: application/json-patch+json" -H "Authorization: Basic S2Vra2VyVXNlcjp6RGZXXXXX" -H "channel: Demo" -d "{ \"dealUid\": \"840a0671-4afa-4f87-9f3f-12c252bXXXXX\", \"kind\": \"FirstDeal\", \"parties\": [ { \"key\": \"CLIENT1\", \"role\": \"Role1\" } ,{ \"key\": \"CLIENT2\", \"role\": \"Role2\" } ], \"parameters\": [ { \"key\": \"DocNumber\", \"value\": \"1\" },{ \"key\": \"DocDate\", \"value\": \"11.02.2020\" },{ \"key\": \"DocSumma\", \"value\": \"10000\" } ], \"parentDealUid\": null}"
    </td>
    <td>Если всё хорошо - ответ пустой.</td>
  </tr>
</table>

## 2. На узле `PrivEth-1` переключаем статус сделки в `Status1`
Используется вызов `POST`-метода `/api/deals/setstatus`. В качестве данных запроса указывается json-спецификация нового состояния сделки, в нашем случае:
```
{
  "dealUid": "[UID]",
  "status": "Status1__",
  "remark": "Status changed to Status1 by CLIENT1",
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
         curl -X POST "http://democlient1.kekker.com/api/deals/setstatus" -H "accept: text/plain" -H "Authorization: Basic S2Vra2VyVXNlcjp6RGZXXXXX" -H "Content-Type: application/json-patch+json" -H "channel: Demo" -d "{ \"dealUid\":\"840a0671-4afa-4f87-9f3f-12c252bXXXXX\", \"status\":\"Status1__\", \"remark\":\"Status changed to Status1 by CLIENT1\", \"parameters\": []}"
    </td>
    <td>Если всё хорошо - ответ пустой.</td>
  </tr>
</table>

## 3. Убеждаемся в приходе сделки на узлы `PrivEth-1`, `PrivEth-2`, а также в отсутствии сделки на узле `PrivEth-3`
Используется вызов `GET`-метода `/api/deals/{UID}`. Где `{UID}` - идентификатор нашей сделки

> Перед выполнением запросов лучше выдержать паузу в 2-3 минуты после шага [2]

<table>
  <tr>
    <th>Пример вызовов (отличие в URL узла) </th>
    <th>Пример ответа (в данном случае нас интересуют поля "kind", "status" и коллекция "parameters")</th>
  </tr>
  <tr>
    <td>
         curl -X GET "http://democlient1.kekker.com/api/deals/840a0671-4afa-4f87-9f3f-12c252bXXXXX" -H "accept: text/plain" -H "Authorization: Basic S2Vra2VyVXNlcjp6RGZXXXXX" -H "channel: Demo"
    </td>
      <td> На узлах <strong>PrivEth-1</strong>, <strong>PrivEth-2</strong> ответ:  
      <pre>
{
  "uid": "840a0671-4afa-4f87-9f3f-12c252bXXXXX",
  "kind": "FirstDeal",
  "status": "Status1__",
  "remark": "Status changed to Status1 by CLIENT1",
  "parameters": [{ "key": "DocNumber", "value": "1" },
                 { "key": "DocDate", "value": "11.02.2020" },
                 { "key": "DocSumma", "value": "10000" }],
  "parties": [{ "key": "CLIENT1", "role": "Role1" },
              { "key": "CLIENT2", "role": "Role2" }],
  "files": [],
  "history": [{"status": "Status1__",
               "party": { "key": "CLIENT1", "role": "Role1" },
               "remark": "Status changed to Status1 by CLIENT1",
               "version": 2 }],
  "statusMap": []
}
    </pre>
    </td>
  </tr>
  <tr>
    <td>
         curl -X GET "http://democlient2.kekker.com/api/deals/840a0671-4afa-4f87-9f3f-12c252bXXXXX" -H "accept: text/plain" -H "Authorization: Basic S2Vra2VyVXNlcjp6RGZXXXXX" -H "channel: Demo"
    </td>
    <td> </td>
   </tr>
  <tr>
    <td>
      curl -X GET "http://democlient3.kekker.com/api/deals/840a0671-4afa-4f87-9f3f-12c252bXXXXX" -H "accept: text/plain" -H "Authorization: Basic S2Vra2VyVXNlcjp6RGZXXXXX" -H "channel: Demo"
    </td>
    <td> На узле <strong>PrivEth-3</strong> ответ должен быть: {"ErrorMessage":"Deal not found"} </td>
  </tr>
</table>

## 4. На узле `PrivEth-2` переключаем статус сделки в `Status2`, добавляем атрибут `PaymentDate` и изменяем атрибут `DocSumma`

Используется вызов `POST`-метода `/api/deals/setstatus`. В качестве данных запроса указывается json-спецификация нового состояния сделки, в нашем случае:
```
{
  "dealUid": "[UID]",
  "status": "Status2__",
  "remark": "Status changed to Status2 by CLIENT2",
  "parameters": [  { "key": "DocSumma",    "value": "20022"       },
                   { "key": "PaymentDate", "value": "15.03.2020"  }
                ],
}
```
<table>
  <tr>
    <th>Пример вызова</th>
    <th>Пример ответа</th>
  </tr>
  <tr>
    <td>
         curl -X POST "http://democlient2.kekker.com/api/deals/setstatus" -H "accept: text/plain"  -H "Authorization: Basic S2Vra2VyVXNlcjp6RGZXXXXX" -H "Content-Type: application/json-patch+json" -H "channel: Demo" -d "{ \"dealUid\":\"840a0671-4afa-4f87-9f3f-12c252bXXXXX\", \"status\":\"Status2__\", \"remark\":\"Status changed to Status2 by CLIENT2\", \"parameters\": [{\"key\":\"DocSumma\",\"value\":"20022"}, {\"key\":\"PaymentDate\",\"value\":\"15.03.2020\"}]}"
    </td>
    <td>Если всё хорошо - ответ пустой.</td>
  </tr>
</table>

## 5. Убеждаемся в приходе изменения сделки на узлы `PrivEth-1`, `PrivEth-2`
Используется вызов `GET`-метода `/api/deals/{UID}`. Где `{UID}` - идентификатор нашей сделки

> Перед выполнением запросов лучше выдержать паузу 1-2 минуты после шага [4]

<table>
  <tr>
    <th>Пример вызовов (отличие в URL узла) </th>
    <th>Пример ответа (обращаем внимание на изменение поля "status" и коллекции "parameters" и "history"): </th>
  </tr>
  <tr>
    <td>
         curl -X GET "http://democlient1.kekker.com/api/deals/840a0671-4afa-4f87-9f3f-12c252bXXXXX" -H "accept: text/plain" -H "Authorization: Basic S2Vra2VyVXNlcjp6RGZXXXXX" -H "channel: Demo"
    </td>
    <td><pre>
{
  "uid": "840a0671-4afa-4f87-9f3f-12c252bXXXXX",
  "kind": "FirstDeal",
  "status": "Status2__",
  "remark": "Status changed to Status2 by CLIENT2",
  "parameters": [{ "key": "DocNumber", "value": "1" },
                 { "key": "DocDate", "value": "11.02.2020" },
                 { "key": "DocSumma", "value": "20022" },
                 { "key": "PaymentDate", "value": "15.03.2020" }],
  "parties": [{ "key": "CLIENT1", "role": "Role1" },
              { "key": "CLIENT2", "role": "Role2" }],
  "files": [],
  "history": [{ "status": "Status1__",
                "party": { "key": "CLIENT1", "role": "Role1" },
                "remark": "Status changed to Status1 by CLIENT1",
                "version": 2 },
              { "status": "Status2__",
                "party": { "key": "CLIENT2", "role": "Role2" },
                "remark": "Status changed to Status2 by CLIENT2",
                "version": 3 }],
  "statusMap": []
}
    </pre></td>
  </tr>
  <tr>
    <td>
         curl -X GET "http://democlient2.kekker.com/api/deals/840a0671-4afa-4f87-9f3f-12c252bXXXXX" -H "accept: text/plain" -H "Authorization: Basic S2Vra2VyVXNlcjp6RGZXXXXX" -H "channel: Demo"
    </td>
    <td> </td>
  </tr>
</table>

## 6. На узле `PrivEth-1` переключаем статус сделки в `Closed`
Используется вызов `POST`-метода `/api/deals/setstatus`. В качестве данных запроса указывается json-спецификация нового состояния сделки, в нашем случае:
```
{
  "dealUid": "[UID]",
  "status": "Closed___",
  "remark": "Deal closed by CLIENT1",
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
         curl -X POST "http://democlient1.kekker.com/api/deals/setstatus" -H "accept: text/plain"  -H "Authorization: Basic S2Vra2VyVXNlcjp6RGZXXXXX" -H "Content-Type: application/json-patch+json" -H "channel: Demo" -d "{ \"dealUid\":\"840a0671-4afa-4f87-9f3f-12c252bXXXXX\", \"status\":\"Closed___\", \"remark\":\"Deal closed by CLIENT1\", \"parameters\": []}"
    </td>
    <td>Если всё хорошо - ответ пустой.</td>
  </tr>
</table>

## 7. Убеждаемся в приходе изменения сделки на узлы `PrivEth-1, PrivEth-2`, а также в том, что на узле `PrivEth-3` сделки по-прежнему нет
Используется вызов `GET`-метода `/api/deals/{UID}`. Где `{UID}` - идентификатор нашей сделки

> Перед выполнением запросов лучше выдержать паузу 1-2 минуты после шага [6]

<table>
  <tr>
    <th>Пример вызовов (отличие в URL узла): </th>
    <th>Пример ответа (обращаем внимание на изменение поля **status** и коллекцию **history**) </th>
  </tr>
  <tr>
    <td>
         curl -X GET "http://democlient1.kekker.com/api/deals/840a0671-4afa-4f87-9f3f-12c252bXXXXX" -H "accept: text/plain" -H "Authorization: Basic S2Vra2VyVXNlcjp6RGZXXXXX" -H "channel: Demo"
    </td>
    <td> На узлах <strong>PrivEth-1, PrivEth-2</strong> ответ:
<pre>
{
  "uid": "840a0671-4afa-4f87-9f3f-12c252XXXXX",
  "kind": "FirstDeal",
  "status": "Closed___",
  "remark": "Deal closed by CLIENT1",
  "parameters": [{ "key": "DocNumber", "value": "1" },
                 { "key": "DocDate", "value": "11.02.2020" },
                 { "key": "DocSumma", "value": "20022" },
                 { "key": "PaymentDate", "value": "15.03.2020" }],
  "parties": [{ "key": "CLIENT1", "role": "Role1" },
              { "key": "CLIENT2", "role": "Role2" }],
  "files": [],
  "history": [{ "status": "Status1__",
                "party": { "key": "CLIENT1", "role": "Role1" },
                "remark": "Status changed to Status1 by CLIENT1",
                "version": 2  },
              { "status": "Status2__", 
                "party": { "key": "CLIENT2", "role": "Role2" },
                "remark": "Status changed to Status2 by CLIENT2",
                "version": 3 },
              { "status": "Closed___",
                "party": { "key": "CLIENT1", "role": "Role1" },
                "remark": "Deal closed by CLIENT1",
                "version": 4 }],
  "statusMap": []
}
    </pre></td>
  </tr>
  <tr>
    <td>
         curl -X GET "http://democlient2.kekker.com/api/deals/840a0671-4afa-4f87-9f3f-12c252bXXXXX" -H "accept: text/plain" -H "Authorization: Basic S2Vra2VyVXNlcjp6RGZXXXXX" -H "channel: Demo"
    </td>
    <td> </td>
  </tr>
  <tr>
    <td>
         curl -X GET "http://democlient3.kekker.com/api/deals/840a0671-4afa-4f87-9f3f-12c252bXXXXX" -H "accept: text/plain" -H "Authorization: Basic S2Vra2VyVXNlcjp6RGZXXXXX" -H "channel: Demo"
    </td>
    <td> На узле <strong>PrivEth-3</strong> ответ должен быть: {"ErrorMessage":"Deal not found"} </td>
  </tr>
</table>
