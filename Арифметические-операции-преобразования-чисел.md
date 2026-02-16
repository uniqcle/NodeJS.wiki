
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

3️⃣ Математические функции

Оператор | Описание | Пример
-- | -- | --
```$abs``` | Модуль числа | ```{ $abs: [-5] } → 5```
```$sqrt``` | Квадратный корень | ```{ $sqrt: [16] } → 4```
```$exp``` | Экспонента (e^x) | ```{ $exp: [1] } → 2.718...```
```$ln``` | Натуральный логарифм | ```{ $ln: [2.718] } → ~1```
```$log``` | Логарифм по основанию | ```{ $log: [100, 10] } → 2```
```$log10``` | Десятичный логарифм | ```{ $log10: [1000] } → 3```
```$sin, $cos, $tan``` | Тригонометрические функции (в радианах) | ```{ $sin: [{ $divide: [Math.PI, 2] }] } → 1```



<details>
<summary> Финансовые расчёты (с точностью до копеек) </summary> 

```js
db.transactions.aggregate([
  { $project: {
      _id: 0,
      amount: 1,
      // Точное умножение с округлением до 2 знаков
      fee: {
        $round: [
          { $multiply: ["$amount", 0.025] }, // 2.5% комиссия
          2
        ]
      },
      // Итог с комиссией
      total: {
        $round: [
          { $add: ["$amount", { $multiply: ["$amount", 0.025] }] },
          2
        ]
      },
      // Форматирование для отображения: 1234.56 → "1 234.56 ₽"
      displayAmount: {
        $concat: [
          { $toString: { $floor: { $divide: ["$amount", 1000] } } },
          " ",
          { $toString: { $mod: ["$amount", 1000"] } },
          ".",
          { $toString: { $mod: [{ $multiply: ["$amount", 100] }, 100] } },
          " ₽"
        ]
      }
  }}
])
```

</details>

