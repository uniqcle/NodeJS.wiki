#### 3 ```$project``` — выборка и трансформация полей

Оператор ```$project``` — это этап конвейера агрегации, который формирует структуру выходных документов: включает/исключает поля, вычисляет новые значения, переименовывает поля и преобразует данные. Аналог ```SELECT``` в SQL, но с мощными возможностями трансформации.

* [Преобразование чисел](https://github.com/uniqcle/NodeJS/wiki/Оператор-$project#-операции-преобразования-для-чисел)  
* [Преобразование строк](https://github.com/uniqcle/NodeJS/wiki/Оператор-$project#-операции-преобразования-для-строк)
* [Преобразование дат](https://github.com/uniqcle/NodeJS/wiki/Оператор-$project#-операции-преобразования-для-дат)
* Преобразование булевых
* Преобразование массивов
* Преобразование множеств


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

### 🔠 Операции преобразования для строк

* Операторы работают только со строками (string). Для чисел/дат — сначала преобразуйте через ```$toString```.  

* По умолчанию все операции чувствительны к регистру (```"А" ≠ "а"```). Для игнорирования регистра используйте ```$toLower/$toUpper``` перед сравнением.

* Если поле ```null``` или отсутствует — результат оператора будет ```null```. Используйте ```$ifNull``` для защиты.


1️⃣ Базовые манипуляции

Оператор | Описание | Синтаксис | Пример
-- | -- | -- | --
```$concat``` | Склеивание строк | ```{ $concat: [str1, str2, ...] }``` | ```{ fullName: { $concat: ["$firstName", " ", "$lastName"] } }```
```$substr``` / ```$substrBytes``` / ```$substrCP``` | Извлечение подстроки | ```{ $substr: [строка, старт, длина] }``` | ```{ initials: { $substr: ["$name", 0, 1] } } → "И"```
```$strLenBytes``` | Длина в байтах | ```{ $strLenBytes: "$field" }``` | Для "Привет" → 12 байт (UTF-8)
```$strLenCP``` | Длина в символах (code points) | ```{ $strLenCP: "$field" }``` | Для "Привет" → 6 символов
```$indexOfBytes``` / ```$indexOfCP``` | Позиция подстроки | ```{ $indexOfCP: ["$text", "искомое"] }``` | ```{ $indexOfCP: ["MongoDB", "DB"] } → 4```

 
```js
[
  {$match: {status: "active"} },
  {$project: {
    _id: 0,
    email: 1,
    // Извлечение логина до @
    username: {
      $substrCP: ["$email", 0, {$indexOfCP: ["$email", "@"]}]
    }, 
    // Домен после @
    domain: {
       $substrCP: [
          "$email",
          { $add: [{ $indexOfCP: ["$email", "@"] }, 1] },
          { $subtract: [{ $strLenCP: "$email" }, { $indexOfCP: ["$email", "@"] }] }
        ]
    }
  }   
  }]
```

2️⃣ Работа с регистром

 
Оператор | Описание | Пример
-- | -- | --
```$toLower``` | Приведение к нижнему регистру | ```{ $toLower: "$name" } → "иван"```
```$toUpper``` | Приведение к верхнему регистру | ```{ $toUpper: "$code" } → "ABC123"```

 
```js
// Поиск пользователей по имени без учёта регистра
db.users.aggregate([
  { $project: {
      _id: 0,
      name: 1,
      normalized: { $toLower: "$name" } // "Иван" → "иван"
  }},
  { $match: { normalized: "иван" } }
])
```


 

3️⃣ Поиск и замена

Оператор |  Описание | Пример
-- |  -- | --
```$replaceOne``` | Замена первого вхождения | ```{ $replaceOne: { input: "$text", find: "old", replacement: "new" } }```
```$replaceAll``` |  Замена всех вхождений | ```{ $replaceAll: { input: "$text", find: " ", replacement: "_" } }```
```$regexFind``` | Поиск по регулярному выражению | ```{ $regexFind: { input: "$email", regex: "@[a-z]+\\.com$" } }```
```$regexFindAll``` |  Все совпадения по регулярке | ```{ matches: { $regexFindAll: { input: "$text", regex: "\\d+" } } }```
```$regexMatch``` |  Проверка соответствия регулярке | ```{ isValidEmail: { $regexMatch: { input: "$email", regex: "^[^@]+@[^@]+\\.[^@]+$" } } }```

```js
// Замена первого вхождения
[
  {$match: {status: "active"} },
  {$project: {
    _id: 0, 
    lastName: 1, 
    email: "$email",
    modified: {
      $replaceOne: {
        input: "$email", // поле по которому ищется
        find: "@",       // что заменяем
        replacement: "[]"  // на что заменяем
      }
    }
  }} 
]
```

```
{
  "lastName": "Соколов",
  "email": "m.sokolov88@example.com",
  "modified": "m.sokolov88[]example.com"
}
```

### 📅 Операции преобразования для дат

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
 