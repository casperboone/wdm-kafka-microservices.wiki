First items are added to the stock.
```
POST /stock
{
  "stock": ..,
  "name": ..,
  "price": ..,
}
```

New users are created.
```
POST /users
{
  "firstName": ..,
  "lastName": ..,
}
```

Users are given credit
```
POST /users/{user_id}/credit/add
{
  "amount": ..
}
```

A new order is created.
```
POST /orders/{user_id}
{
}
```
Items are added to the order. At this point it might be possible to check if the items are in stock. Not sure if this is what we want, this might prevent problems down the line.
```
POST /orders/{order_id}/items
{
  "itemId": .. // From stock
}
```
The order is checked out.
```
POST /orders/{order_id}/checkout
{
}
```

Checkout does the following (these are not actual post 
```
emit event: PaymentCreate { user_id, order_id }
emit event: StockSubtract { item_id, amount } // For every item
```
If a `StockSubtractFailure` is encountered the following is sent.
```
emit event: PaymentDelete { payment_id }
emit event: StockAdd { item_id, amount } // For every item that did not fail.
```
