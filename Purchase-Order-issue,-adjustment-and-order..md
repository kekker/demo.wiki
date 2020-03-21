# Purchase Order issue, adjustment and order.

This scenario is conducted in a Private Ethereum cluster (PrivEth).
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
