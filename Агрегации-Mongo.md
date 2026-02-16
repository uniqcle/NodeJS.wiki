- [Агрегация]()
- Основные этапы (stages) с примерами на коллекции ```users```
  * [```match```](https://github.com/uniqcle/NodeJS/wiki/Агрегации-Mongo#1-match--фильтрация-как-where-в-sql)
  * [```group```]()
  * [```project```](https://github.com/uniqcle/NodeJS/wiki/Агрегации-Mongo#3-project--выборка-и-трансформация-полей)

**Агрегация** — это мощный механизм обработки данных через конвейер (pipeline), где документы проходят через последовательность этапов (stages), трансформируясь на каждом шаге. Это аналог ```GROUP BY``` + подзапросов + оконных функций в SQL, но с гораздо большей гибкостью для работы с документами и вложенными структурами.

> 💡 Простая аналогия:
> Представьте конвейер по сборке автомобилей:

> 1 Этап: отобрать только красные кузова ($match)

> 2 Этап: установить двигатель ($addFields)

> 3 Этап: сгруппировать по модели ($group)

> 4 Этап: упаковать в коробку ($project)

> На выходе — готовые автомобили, собранные из исходных деталей.


⚙️ Конвейер агрегации: как это работает

```js
db.collection.aggregate([
  { $stage1: { ... } }, // Этап 1: фильтрация
  { $stage2: { ... } }, // Этап 2: трансформация
  { $stage3: { ... } }, // Этап 3: группировка
  // ... до 100+ этапов
])
```

Пример комплексного конвейера

```js
// Базовый пример агрегации
db.orders.aggregate([
  { $match: { status: "completed" } },
  { $group: { _id: "$customer", totalAmount: { $sum: "$amount" } } },
  { $sort: { totalAmount: -1 } }
])

// $match - фильтрация документов (как find)
db.users.aggregate([
  { $match: { age: { $gt: 25 } } }
])

// $project - выбор полей (как проекция в find)
db.users.aggregate([
  { $project: { name: 1, email: 1, _id: 0 } }
])

// $group - группировка документов
db.orders.aggregate([
  { $group: { 
      _id: "$customer", 
      count: { $sum: 1 },
      totalAmount: { $sum: "$amount" },
      avgAmount: { $avg: "$amount" },
      minAmount: { $min: "$amount" },
      maxAmount: { $max: "$amount" }
    } 
  }
])

// $sort - сортировка
db.users.aggregate([
  { $sort: { age: -1, name: 1 } }
])

// $limit - ограничение количества
db.users.aggregate([
  { $limit: 10 }
])

// $skip - пропуск документов
db.users.aggregate([
  { $skip: 10 }
])

// $unwind - развертывание массива
db.users.aggregate([
  { $unwind: "$hobbies" }
])

// $lookup - объединение коллекций (JOIN)
db.orders.aggregate([
  { $lookup: {
      from: "users",
      localField: "userId",
      foreignField: "_id",
      as: "userDetails"
    }
  }
])

// $addFields - добавление новых полей
db.users.aggregate([
  { $addFields: { 
      fullName: { $concat: ["$firstName", " ", "$lastName"] },
      isAdult: { $gte: ["$age", 18] }
    } 
  }
])

// $count - подсчет документов
db.users.aggregate([
  { $match: { age: { $gt: 30 } } },
  { $count: "adultsCount" }
])

// $facet - параллельные агрегации
db.users.aggregate([
  { $facet: {
      "byAge": [
        { $group: { _id: "$age", count: { $sum: 1 } } }
      ],
      "byCity": [
        { $group: { _id: "$city", count: { $sum: 1 } } }
      ]
    }
  }
])

// $out - сохранение результата в новую коллекцию
db.orders.aggregate([
  { $group: { _id: "$customer", total: { $sum: "$amount" } } },
  { $out: "customerTotals" }
])

// $merge - слияние результата с существующей коллекцией
db.orders.aggregate([
  { $group: { _id: "$customer", total: { $sum: "$amount" } } },
  { $merge: {
      into: "customerStats",
      on: "_id",
      whenMatched: "merge",
      whenNotMatched: "insert"
    }
  }
])
```

