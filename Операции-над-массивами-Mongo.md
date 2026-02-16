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