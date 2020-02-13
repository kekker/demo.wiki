# Сценарий Getting Started

Данный сценарий проводится в кластере Private Ethereum (PrivEth).

Сценарий демонстрирует распространение сделки по узлам и переключение статуса сделки.

Используется предустановленный смарт-контракт с типом сделки FirstDeal (без карты переходов).

Сценарий заключается в последовательном исполнении следующих шагов:
1. На узле PrivEth-1 создается сделка с атрибутами DocNumber=..., DocDate=..., DocSumma=...
2. Убеждаемся в приходе изменения сделки на узлы PrivEth-1, PrivEth-2, PrivEth-3
3. На узле PrivEth-1 переключаем статус сделки в Status-1
4. Убеждаемся в приходе изменения сделки на узлы PrivEth-1, PrivEth-2, PrivEth-3
5. На узле PrivEth-2 переключаем статус сделки в Status-2 и добавляем атрибут PaymentDate=...
6. Убеждаемся в приходе изменения сделки на узлы PrivEth-1, PrivEth-2, PrivEth-3
7. На узле PrivEth-3 переключаем статус сделки в Status-3 и изменяем атрибут DocSumma=...
8. Убеждаемся в приходе изменения сделки на узлы PrivEth-1, PrivEth-2, PrivEth-3
9. На узле PrivEth-1 переключаем статус сделки в Closed
10. Убеждаемся в приходе изменения сделки на узлы PrivEth-1, PrivEth-2, PrivEth-3

## 1. Создание сделки
Создание сделки состоит из следующих шагов:
* Получение идентификатора сделки
* Проверка отсутствия сделки на других узлах (этот шаг носит чисто демонстрационный характер, дабы убедится, что сделки нигде "заранее" нет и ее репликация произойдет только после создания)
* Собственно создание сделки

### Получение идентификатора сделки
Используется вызов GET-метода **/api/uid**. Метод возвращает GUID, который может быть однократно использован для создания сделки

Пример вызова:

`curl -X GET "http://democlient1.kekker.com/api/uid" -H "accept: text/plain" -H "Authorization: Basic S2Vra2VyVXNlcjp6RGZqbTMz"`

Пример ответа:

"4675ae9b-a90b-4d56-bff2-7d2a981edf01"

### Проверка отсутствия сделки
Используется вызов GET-метода **/api/deals/{UID}**. Где {UID} - идентификатор сделки, например, полученный на предыдущем шаге

Пример вызова:

`curl -X GET "http://democlient2.kekker.com/api/deals/4675ae9b-a90b-4d56-bff2-7d2a981edf01" -H "accept: text/plain" -H "Authorization: Basic S2Vra2VyVXNlcjp6RGZqbTMz"`

Пример ответа:

{"ErrorMessage":"Deal not found"}

### Создание сделки
Используется вызов POST-метода **/api/deals/**. В качестве данных запроса указывается json-спецификация сделки, в нашем случае:
{
  "dealUid": "[UID]",
  "kind": "DemoDeal1",
  "parties": [  {  "key": "CLIENT1", "role": "Role1" },
                {  "key": "ClIENT2", "role": "Role2" }
             ],
  "parameters": [  { "key": "DocNumber",  "value": "1"  },
                   { "key": "DocDate",    "value": "11.02.2020"  },
                   { "key": "DocSumma",   "value": "10000"  }
             ],
  "parentDealUid": null
}

Пример вызова:

`curl -X POST "http://democlient1.kekker.com/api/deals" -H "accept: text/plain" -H "Content-Type: application/json-patch+json" -H "Authorization: Basic S2Vra2VyVXNlcjp6RGZqbTMz" -d "{ \"dealUid\": \"4675ae9b-a90b-4d56-bff2-7d2a981edf01\", \"kind\": \"DemoDeal1\", \"parties\": [ { \"key\": \"CLIENT1\", \"role\": \"Role1\" } ,{ \"key\": \"CLIENT2\", \"role\": \"Role2\" } ], \"parameters\": [ { \"key\": \"DocNumber\", \"value\": \"1\" },{ \"key\": \"DocDate\", \"value\": \"11.02.2020\" },{ \"key\": \"DocSumma\", \"value\": \"10000\" } ], \"parentDealUid\": null}"`

Если всё хорошо - ответ пустой.

