✅ ВСЕГДА используйте операторы обновления:

```js
db.users.updateOne(
  { email: "anna.petrova@example.com" },
  { $set: { firstName: "Анна", lastName: "Новая" } } // ← Оператор $set
)
```

🔧 Часто используемые операторы обновления

 
Оператор | Назначение | Пример
-- | -- | --
```$set``` | Установить/заменить поля | ```{ $set: { status: "inactive" } }```
```$unset``` | Удалить поле | ```{ $unset: { bannedReason: "" } }```
```$inc``` | Инкремент числового поля | ```{ $inc: { ordersCount: 1 } }```
```$mul``` | Умножить значение | ```{ $mul: { balance: 1.1 } }``` // +10%
```$push``` | Добавить в массив | ```{ $push: { interests: "кино" } }```
```$pull``` | Удалить из массива | ```{ $pull: { interests: "мемы" } }```
```$addToSet``` | Добавить в массив, если нет | ```{ $addToSet: { interests: "йога" } }```
```$currentDate``` | Установить текущую дату | ```{ $currentDate: { lastLogin: true } }```
```$rename``` | Переименовать поле | ```{ $rename: { "oldField": "newField" } }```
```$min / $max``` | Обновить, если новое значение меньше/больше | ```{ $max: { highestBalance: 5000 } }```

 
Обновить статус и дату последнего входа

```js
db.users.updateOne(
  { email: "anna.petrova@example.com" },
  {
    $set: {
      status: "inactive",
      lastLogin: ISODate("2026-02-06T10:00:00Z")
    }
  }
)
// Результат: { acknowledged: true, matchedCount: 1, modifiedCount: 1 }
```

Увеличить баланс на 500 и добавить интерес

```js
db.users.updateOne(
  { email: "m.sokolov88@example.com" },
  {
    $inc: { balance: NumberDecimal("500") },
    $push: { interests: "инвестиции" },
    $currentDate: { updatedAt: true }
  }
)
```