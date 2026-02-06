
### ```find()```  

Все документы возвращает курсор (требует ```.toArray()```, ```.forEach()``` или итерации)

```js
// Все пользователи (осторожно: может быть много!)
db.users.find()

// Только 3 первых документа
db.users.find().limit(3)

// Для получения количества документов в коллекции
db.users.countDocuments({ age: { $gt: 30 } })  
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

// пользователей, у которых присутствует поле email
db.users.find({email: {$exists: true}}) 
```

### Диапазоны и сравнения

```js
// Возраст от 25 до 35 лет
db.users.find({ age: { $gte: 25, $lte: 35 } })

db.users.find({age: {$lt: 31}}) // с возрастом меньше 30 лет

// users, у которых значение поля age может быть одним из переданных значений 19, 25, 29:
db.users.find({age: {$in: [19, 25, 29]}})   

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

### Регулярные выражения (регистронезависимый поиск)

```js
// Email содержит "petrova" (без учёта регистра)
db.users.find({ email: { $regex: /petrova/i } })

// Имя начинается на "А" (кириллица!)
db.users.find({ firstName: { $regex: /^А/i } })

// Телефон с кодом 999
db.users.find({ phone: /999/ })
```

### Логические операторы

```js
// Активные пользователи из России ИЛИ Казахстана
db.users.find({
  status: "active",
  $or: [
    { country: "Россия" },
    { country: "Казахстан" }
  ]
})

// Не забаненные и не удалённые
db.users.find({
  $nor: [
    { status: "banned" },
    { status: "deleted" }
  ]
})

// Возраст НЕ в диапазоне 20-30
db.users.find({ age: { $not: { $gte: 20, $lte: 30 } } })

db.users.find({ $and: [{ age: {$gt: 20} }, { email: {$exists: false} }] })
db.users.find({ $or: [{ age: {$gt: 20} }, { email: {$exists: false} }] })
```

### Проекция полей (выборка только нужного)

Правила проекции:
1 = включить поле, 0 = исключить
Нельзя смешивать 1 и 0 (кроме _id)

```js
// Только имя, email и статус (скрыть _id)
db.users.find(
  { status: "active" },
  { firstName: 1, lastName: 1, email: 1, _id: 0 }
)

// Все поля КРОМЕ чувствительных (пароль, баланс)
db.users.find(
  {},
  { balance: 0, "address.postalCode": 0 }
)

// Только пользователи с полем "premiumExpires"
db.users.find(
  { premiumExpires: { $exists: true } },
  { firstName: 1, email: 1, premiumExpires: 1 }
)
```

### Сортировка, лимит, пропуск

****Важно:****
```.sort()``` должен идти до ```.limit()``` для оптимизации
Для пагинации всегда используйте ```.sort()``` + ```.skip()``` + ```.limit()```

```js
// Топ-5 самых богатых пользователей
db.users.find(
  { status: "active" },
  { firstName: 1, lastName: 1, balance: 1, _id: 0 }
).sort({ balance: -1 }).limit(5)

// Страница 2 (по 10 записей на страницу)
db.users.find().sort({ registeredAt: -1 }).skip(10).limit(10)

// Модераторы, отсортированные по количеству одобренных
db.users.find(
  { role: "moderator" },
  { firstName: 1, "moderationStats.approved": 1 }
).sort({ "moderationStats.approved": -1 })

db.users.find().sort({age: 1}) // Получить пользователей отсортированных по полю age
db.users.find().sort({age: -1}) // Если необходимо сортировать по убыванию

```

### Поиск по датам (последние 7 дней)

```js
const sevenDaysAgo = new Date();
sevenDaysAgo.setDate(sevenDaysAgo.getDate() - 7);

db.users.find({
  lastLogin: { $gte: sevenDaysAgo }
})
```

### Пример в Node.js (драйвер 6.x)

```js
const { MongoClient } = require('mongodb');
const client = new MongoClient('mongodb://localhost:27017');

async function getUsers() {
  await client.connect();
  const db = client.db('shop_db');
  
  // Найти активных пользователей из России
  const users = await db.collection('users')
    .find(
      { status: 'active', country: 'Россия' },
      { 
        projection: { 
          firstName: 1, 
          lastName: 1, 
          email: 1,
          _id: 0 
        },
        sort: { registeredAt: -1 },
        limit: 10
      }
    )
    .toArray();
  
  console.log(`Найдено ${users.length} пользователей:`);
  users.forEach(u => console.log(`${u.firstName} ${u.lastName} - ${u.email}`));
  
  await client.close();
}
```


### Чек-лист для эффективного поиска

✅ Всегда проверяйте результат через ```.explain("executionStats")``` для анализа скорости

✅ Используйте проекцию, чтобы не тянуть лишние данные

✅ Для пагинации — только с ```.sort()```

✅ Для сложных условий — применяйте ```$expr``` или агрегацию

✅ Для текстового поиска — создайте текстовый индекс:

```db.users.createIndex({ firstName: "text", lastName: "text" })```

Запрос: ```db.users.find({ $text: { $search: "Анна" } })```

