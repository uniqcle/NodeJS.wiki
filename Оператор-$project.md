#### 3 ```$project``` — выборка и трансформация полей

Оператор ```$project``` — это этап конвейера агрегации, который формирует структуру выходных документов: включает/исключает поля, вычисляет новые значения, переименовывает поля и преобразует данные. Аналог ```SELECT``` в SQL, но с мощными возможностями трансформации.


```js
db.orders.aggregate([
  // Фильтрация за последний месяц
  { $match: { 
      createdAt: { 
        $gte: new Date(Date.now() - 30 * 24 * 60 * 60 * 1000) 
      } 
  }},
  
 
  //  Трансформация результата
  { $project: {
      _id: 0,
      userId: "$_id",
      totalSpent: 1,
      avgOrder: { $divide: ["$totalSpent", "$orderCount"] },
      status: {
        $cond: [
          { $gte: ["$totalSpent", 10000] },
          "VIP",
          { $cond: [{ $gte: ["$totalSpent", 1000] }, "Regular", "New"] }
        ]
      },
      lastOrderDate: { 
        $dateToString: { 
          format: "%Y-%m-%d", 
          date: "$lastOrder" 
        } 
      }
  }},
  
])
```
 