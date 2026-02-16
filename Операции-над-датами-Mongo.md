
Все операторы работают с типом ```ISODate``` (BSON date) и требуют синтаксиса выражений агрегации. Операторы работают только с ```ISODate```. Строки/числа → сначала преобразуйте через ```$toDate``` (4.0+) или ```$dateFromString```

1️⃣ Извлечение компонентов даты

 
Оператор | Описание | Диапазон значений | Пример
-- | -- | -- | --
```$year``` | Год | 1–9999 | ```{ $year: "$createdAt" } → 2024```
```$month``` | Месяц | 1–12 | ```{ $month: "$createdAt" } → 2```
```$dayOfMonth``` | День месяца | 1–31 | ```{ $dayOfMonth: "$createdAt" } → 14```
```$dayOfWeek``` | День недели | 1 (вс) – 7 (сб) | ```{ $dayOfWeek: "$createdAt" } → 4 (среда)```
```$dayOfYear``` | День года | 1–366 | ```{ $dayOfYear: "$createdAt" } → 45```
```$hour``` | Час (UTC) | 0–23 | ```{ $hour: "$createdAt" } → 15```
```$minute``` | Минута | 0–59 | ```{ $minute: "$createdAt" } → 30```
```$second``` | Секунда | 0–59 | ```{ $second: "$createdAt" } → 45```
```$millisecond``` | Миллисекунда | 0–999 | ```{ $millisecond: "$createdAt" } → 123```
```$isoDayOfWeek``` | ISO день недели | 1 (пн) – 7 (вс) | ```{ $isoDayOfWeek: "$createdAt" } → 3```
```$isoWeekYear``` | ISO год недели | — | ```{ $isoWeekYear: "$createdAt" }```
```$isoWeek``` | ISO неделя года | 1–53 | ```{ $isoWeek: "$createdAt" } → 7```

 
```js
db.users.aggregate([
  {$project: {
    _id: 0, 
    year: {$year: "$registeredAt"},
    month: {$month: "$registeredAt"},
    dayOfMonth: {$dayOfMonth: "$registeredAt"}, 
    dayOfWeek: {$dayOfWeek: "$registeredAt"},
    dayOfYear: {$dayOfYear: "$registeredAt"},
    hour: {$hour: "$registeredAt"},
    minute: {$minute: "$registeredAt"},
    second: {$second: "$registeredAt"},
    ms: {$millisecond: "$registeredAt"},
    isDayOfWeek: {$isoDayOfWeek: "$registeredAt"}
  }
  }
])
```
```
{
  "year": 2024,
  "month": 1,
  "dayOfMonth": 15,
  "dayOfWeek": 2,
  "dayOfYear": 15,
  "hour": 8,
  "minute": 30,
  "second": 0,
  "ms": 0,
  "isDayOfWeek": 1
}
```



3️⃣ Арифметика с датами

 
Оператор | Описание | Пример
-- | -- | --
```$dateAdd``` | Добавление интервала | ```{ $dateAdd: { startDate: "$createdAt", unit: "hour", amount: 2 } }```
```$dateSubtract``` | Вычитание интервала | ```{ $dateSubtract: { startDate: "$createdAt", unit: "day", amount: 1 } }```
```$dateDiff``` | Разница между датами | ```{ $dateDiff: { startDate: "$start", endDate: "$end", unit: "hour" } }```

**Поддерживаемые единицы (unit):**

```year```, ```quarter```, ```week```, ```day```, ```hour```, ```minute```, ```second```, ```millisecond```

```js
db.users.aggregate([
  {$project: {
    _id: 0, 
    lastName: 1, 

    // Добавление 30 дней к дате начала
    expireDate: {
      $dateAdd: {
				startDate: "$registeredAt",
        unit: "day",
        amount: 30
      }
    }, 

     // Разница в часах между событиями
    durationHours: {
      $dateDiff: {
        startDate: "$registeredAt",
        endDate: "$lastLogin",
        unit: "hour"
      }
    }, 

    
    // Оставшиеся дни до окончания подписки
    daysRemaining: {
      $dateDiff: {
        startDate: "$$NOW", // системное время сервера
        endDate: "$lastLogin",
        unit: "day"
      }
    }, 


		 // Статус подписки
      status: {
        $cond: [
          { $lt: ["$daysRemaining", 0] },
          "expired",
          { $cond: [{ $lt: ["$daysRemaining", 7] }, "expiring", "active"] }
        ]
      }
    
  }
  }
])
```

4️⃣ Сборка дат из компонентов (```$dateFromParts```)

```js
// Создание даты из полей документа
{
  fullDate: {
    $dateFromParts: {
      year: "$year",
      month: "$month",
      day: "$day",
      hour: { $ifNull: ["$hour", 0] },
      minute: { $ifNull: ["$minute", 0] }
    }
  }
}
```