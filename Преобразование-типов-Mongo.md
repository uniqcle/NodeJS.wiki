 4️⃣ Преобразование типов (числа ↔ строки) 

Оператор | Описание | Пример
-- | -- | --
```$toDouble``` | Строка/целое → double | ```{ $toDouble: "$priceString" }```
```$toInt``` | Число/строка → 32-bit int | ```{ $toInt: "$quantity" }```
```$toLong``` | Число/строка → 64-bit long | ```{ $toLong: "$bigNumber" }```
```$toDecimal``` | Точное десятичное число | ```{ $toDecimal: "$amount" }```
```$toString``` | Число → строка | ```{ $toString: "$userId" }```
 
```js
[
  {$match: {status: "active"} },
  {$project: 
  	{
      balance: { $ceil: { $add: ["$balance", 2]}}, 
      age: { $multiply: [1, 234234]}, 
      orders_1: { $divide: [ "$ordersCount", 2]  }
      }
  }, 
  {
    $project: {
      orders: {$round: ["$orders_1", 1]}
    }
  }, 
  {
    $project: {
      orders: {$toString: "$orders"}
    }
  }
]
```
