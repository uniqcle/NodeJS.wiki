### Поиск по массивам c ```find```

```js
// Интересуется "путешествиями"
db.users.find({ interests: "путешествия" })

// Все интересы строго ["фотография", "путешествия", "кулинария"]
db.users.find({ interests: ["фотография", "путешествия", "кулинария"] })

// Любой из указанных интересов
db.users.find({ interests: { $in: ["гейминг", "киберспорт"] } })

// Все указанные интересы (порядок не важен)
db.users.find({ interests: { $all: ["программирование", "велосипед"] } })
```


🔍 1. Информация о массиве

 
Оператор |  Описание | Пример
-- |  -- | --
```$size``` | Количество элементов | ```{ count: { $size: "$tags" } } → 3```
```$isArray``` | Проверка типа | ```{ isArr: { $isArray: "$items" } } → true```
```$indexOfArray``` |  Индекс элемента | ```{ idx: { $indexOfArray: ["$tags", "science"] } } → 1```


```js
[
  {$project: {
    count: {
      $size: "$interests"
    }
  }}
]
```
```
{
  "_id": {
    "$oid": "69898b983f072899226b140c"
  },
  "count": 3
}
```

 🧹 2. Фильтрация и извлечение

Оператор |  Описание | Пример
-- |  -- | --
```$filter``` |  Фильтрация по условию | ```{ $filter: { input: "$items", as: "i", cond: { $gt: ["$$i.price", 100] } } }```
```$arrayElemAt``` |  Элемент по индексу | ```{ first: { $arrayElemAt: ["$items", 0] } }```
```$slice``` | Срез массива | ```{ $slice: ["$logs", -5] } — последние 5 элементов```
```$first``` / ```$last``` |  Первый/последний элемент | ```{ latest: { $last: "$events" } }```

 
```js
{
  activeItems: {
    $filter: {
      input: "$orders.items",
      as: "item",
      cond: {
        $and: [
          { $eq: ["$$item.status", "active"] },
          { $gte: ["$$item.quantity", 1] }
        ]
      }
    }
  }
}
```

```js
// Операторы для массивов
db.users.aggregate([
  { $project: {
      name: 1,
      hobbies: 1,
      hobbyCount: { $size: "$hobbies" },
      firstHobby: { $arrayElemAt: ["$hobbies", 0] },
      lastHobby: { $arrayElemAt: ["$hobbies", -1] },
      hasReading: { $in: ["чтение", "$hobbies"] },
      allHobbies: { $reduce: {
        input: "$hobbies",
        initialValue: "",
        in: { $concat: ["$$value", { $cond: [{ $eq: ["$$value", ""] }, "", ", "] }, "$$this"] }
      }}
    }
  }
])
```
