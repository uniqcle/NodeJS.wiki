#### 3 ```$project``` — выборка и трансформация полей

Оператор ```$project``` — это этап конвейера агрегации, который формирует структуру выходных документов: включает/исключает поля, вычисляет новые значения, переименовывает поля и преобразует данные. Аналог ```SELECT``` в SQL, но с мощными возможностями трансформации.

### 📐 Операции преобразования для чисел 

1️⃣ Арифметические операции

Оператор | Описание | Синтаксис | Пример
-- | -- | -- | --
```$add``` | Сложение | ```{ $add: [a, b, ...] }``` | ```{ total: { $add: ["$price", "$tax", "$shipping"] } }```
```$subtract``` | Вычитание | ```{ $subtract: [a, b]``` } | ```{ discount: { $subtract: ["$originalPrice", "$salePrice"] } }```
```$multiply``` | Умножение | ```{ $multiply: [a, b, ...] }``` | ```{ totalPrice: { $multiply: ["$quantity", "$unitPrice"] } }```
```$divide``` | Деление | ```{ $divide: [a, b] }``` | ```{ avg: { $divide: ["$total", "$count"] } }```
```$mod``` | Остаток от деления | ```{ $mod: [a, b] }``` | ```{ remainder: { $mod: ["$amount", 100] } }```
```$pow``` | Возведение в степень | ```{ $pow: [base, exponent] }``` | ```{ square: { $pow: ["$value", 2] } }```

 ```js
db.users.aggregate([
  {$match: {status: "active"} },
  {$project: 
  	{
      lastName: 1, 
      firstName: 1, 
      email: 1, 
      age: 1,
      balance: { $add: ["$balance", 2]}, 
      age: {$multiply: [1, 234234]}, 
      orders: {$divide: [1000, "$ordersCount"]}
    } 
  }
])
```

2️⃣ Округление и работа с дробной частью

Оператор | Описание | Пример
-- | -- | --
```$round``` | Округление до N знаков | ```{ $round: ["$value", 2] } → 3.14159 → 3.14```
```$ceil``` | Округление вверх | ```{ $ceil: [3.14] } → 4```
```$floor``` | Округление вниз | ```{ $floor: [3.99] } → 3```
```$trunc``` | Отбрасывание дробной части | ```{ $trunc: [3.99] } → 3```


```js
db.users.aggregate([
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
      orders: {$round: ["$orders_1", 2]}
    }
  }
])
```

