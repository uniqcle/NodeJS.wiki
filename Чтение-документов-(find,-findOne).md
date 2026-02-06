
### ```find()```  

Все документы возвращает курсор (требует ```.toArray()```, ```.forEach()``` или итерации)

```js
// Все пользователи (осторожно: может быть много!)
db.users.find()

// Только 3 первых документа
db.users.find().limit(3)
```

### ```findOne()``` 

Первый подходящий документ (возвращает объект) или ```null```

```js
// Первый пользователь в коллекции
db.users.findOne()

// Конкретный пользователь по email
db.users.findOne({ email: "anna.petrova@example.com" })
```

### Поиск по условиям

### Равенство и простые фильтры

```js
// Все активные пользователи
db.users.find({ status: "active" })

// Пользователи из России
db.users.find({ country: "Россия" })

// Администраторы
db.users.find({ role: "admin" })

// Подтверждённые пользователи (булево)
db.users.find({ verified: true })
```

### Диапазоны и сравнения

```js
// Возраст от 25 до 35 лет
db.users.find({ age: { $gte: 25, $lte: 35 } })

// Баланс больше 5000
db.users.find({ balance: { $gt: NumberDecimal("5000") } })

// Зарегистрированы в 2025 году
db.users.find({
  registeredAt: {
    $gte: ISODate("2025-01-01"),
    $lt: ISODate("2026-01-01")
  }
})
```

### Поиск по вложенным полям

```js
// Пользователи из Москвы
db.users.find({ "address.city": "Москва" }) // ❗ кавычки обязательны!

// Почтовый индекс 125009
db.users.find({ "address.postalCode": "125009" })
```

### Поиск по массивам