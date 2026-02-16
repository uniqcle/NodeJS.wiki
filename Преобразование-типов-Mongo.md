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


5️⃣ Преобразование типов

 
Направление | Оператор | Версия | Пример
-- | -- | -- | --
Строка → Дата | ```$dateFromString``` | 3.6+ | ```{ $dateFromString: { dateString: "$dateStr", format: "%Y-%m-%d" } }```
Число (мс) → Дата | ```$toDate``` | 4.0+ | ```{ $toDate: "$timestampMs" }```
Дата → Строка | ```$dateToString``` | 3.6+ | ```{ $dateToString: { date: "$date", format: "%Y-%m-%d" } }```
Дата → Число (мс) | ```$toLong``` | 4.0+ | ```{ $toLong: "$date" }```

 
 ⚠️ Критические нюансы и ловушки</span></h2> 
Проблема | Решение
-- | --
Часовые пояса при хранении | Даты всегда хранятся в UTC. Локальное время — только при отображении через ```$dateToString``` с timezone
Летнее время | ```$dateToString``` с именованным часовым поясом (```"Europe/Moscow"```) автоматически учитывает DST
Некорректные даты | ```$dateFromString``` с onError: null предотвращает падение конвейера при ошибке парсинга
Производительность | Операторы ```$dateToString```, ```$dateFromParts``` требуют CPU. Фильтруйте через $match до преобразования
Границы диапазона | Год должен быть в диапазоне 1–9999. $year: 0 → ошибка
```$dayOfWeek``` vs ```$isoDayOfWeek``` | ```$dayOfWeek```: вс=1, пн=2... сб=7; ```$isoDayOfWeek```: пн=1, вт=2... вс=7
Дата без времени | Для хранения только даты используйте ```$dateFromParts``` с hour:0, minute:0... или строку в формате "2024-02-14"
 
