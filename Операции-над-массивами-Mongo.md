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
