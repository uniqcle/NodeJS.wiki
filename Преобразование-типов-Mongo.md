### Преобразование числа ↔ строки 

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

### Преобразование даты ↔ строки

 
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