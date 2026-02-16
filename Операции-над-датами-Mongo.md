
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

2️⃣ Форматирование дат в строки (```$dateToString```)

```js
{
  $dateToString: {
    date: <expression>,
    format: <format string>,
    timezone: < Olson timezone identifier | UTC offset >,
    onNull: <fallback value> // MongoDB 4.0+
  }
}
```

 
Спецификатор | Описание | Пример
-- | -- | --
```%Y``` | Год (4 цифры) | 2024
```%m``` | Месяц (01-12) | 02
```%d``` | День (01-31) | 14
```%H``` | Час 24ч (00-23) | 15
```%M``` | Минуты (00-59) | 30
```%S``` | Секунды (00-59) | 45
```%L``` | Миллисекунды (000-999) | 123
```%j``` | День года (001-366) | 045
```%w``` | День недели (0-6, вс=0) | 3
```%%``` | Символ % | %

```js
db.users.aggregate([
  {$project: {
    _id: 0, 
    lastName: 1, 

    // Стандартный формат
    isoString: {
      $dateToString: {
        date: "$registeredAt",
        format: "%Y-%m-%dT%H:%M:%S.%LZ"
      }
    }, 


     // Человекочитаемый формат (Москва)
    moscowTime: {
      $dateToString: {
        date: "$registeredAt", 
        format: "%d.%m.%Y %H:%M",
        timezone: "Europe/Moscow"
      }
    }, 


    // Только дата без времени
    dateOnly: {
      $dateToString: {
        date: "$registeredAt", 
        format: "%d.%m.%Y"
      }
    }
    
  }
  }
]); 
```
```
{
  "lastName": "Петрова",
  "isoString": "2024-01-15T08:30:00.000Z",
  "moscowTime": "15.01.2024 11:30",
  "dateOnly": "15.01.2024"
}
```

**Поддерживаемые часовые пояса:**

Именованные (Olson): ```"Europe/Moscow"```, ```"America/New_York"```, ```"Asia/Tokyo"```

Смещения UTC: ```"+03:00"```, ```"-05:00"```, ```"UTC"```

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