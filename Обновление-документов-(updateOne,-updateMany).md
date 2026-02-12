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

// Обновить один документ
db.users.updateOne(
  { name: "Иван" },
  { $set: { age: 31, status: "активен" } }
)

// Обновить несколько документов
db.users.updateMany(
  { age: { $lt: 30 } },
  { $set: { status: "молодой" } }
)

// Заменить весь документ
db.users.replaceOne(
  { name: "Иван" },
  { name: "Иван Петров", age: 31, email: "ivan@example.com" }
)

// Инкремент числового поля
db.users.updateOne(
  { name: "Иван" },
  { $inc: { age: 1 } }
)

// Добавить элемент в массив
db.users.updateOne(
  { name: "Иван" },
  { $push: { hobbies: "футбол" } }
)

// Удалить элемент из массива
db.users.updateOne(
  { name: "Иван" },
  { $pull: { hobbies: "футбол" } }
)

// Upsert (создать если не существует)
db.users.updateOne(
  { name: "Новый пользователь" },
  { $set: { age: 25 } },
  { upsert: true }
)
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

Обновить всех пользователей из Казахстана (валюта → тенге)

```js
db.users.updateMany(
  { country: "Казахстан" },
  {
    $set: { currency: "KZT" },
    $mul: { balance: 500 } // условно: конвертация в тенге
  }
)
// Результат: { matchedCount: 2, modifiedCount: 2 }
```

Добавить премиум-статус пользователям с балансом > 5000

```js
db.users.updateMany(
  { 
    balance: { $gt: NumberDecimal("5000") },
    role: { $ne: "admin" }
  },
  {
    $set: { 
      role: "premium",
      premiumExpires: new Date(Date.now() + 365 * 24 * 60 * 60 * 1000) // +1 год
    },
    $addToSet: { interests: "премиум-контент" }
  }
)
```

Удалить поле bannedReason у всех разбаненных

```js
db.users.updateMany(
  { status: { $ne: "banned" } },
  { $unset: { bannedReason: "" } }
)
```

Заменить ВЕСЬ документ (осторожно!)

```js
db.users.replaceOne(
  { email: "test@example.com" },
  {
    _id: ObjectId("..."), // ← _id должен совпадать или быть новым
    firstName: "Новый",
    lastName: "Пользователь",
    email: "new@example.com",
    status: "active",
    registeredAt: new Date()
    // ⚠️ Все остальные поля УДАЛЯТСЯ!
  }
)
```

Опция ```upsert: true``` — вставить, если не найден

💡 ```upsert``` + ```$setOnInsert``` — идеальный паттерн для "создать или обновить".

```js
// Если пользователь не существует — создаст новый документ
db.users.updateOne(
  { email: "newuser@example.com" },
  {
    $setOnInsert: { // ← применяется ТОЛЬКО при вставке
      registeredAt: new Date(),
      status: "active",
      role: "user"
    },
    $set: { // ← применяется всегда
      lastLogin: new Date(),
      verified: true
    }
  },
  { upsert: true }
)
```

Пример в Node.js (драйвер 6.x)

```js
const { MongoClient, ObjectId, Decimal128 } = require('mongodb');

async function updateUserData() {
  const client = new MongoClient('mongodb://localhost:27017');
  await client.connect();
  const users = client.db('shop_db').collection('users');

  // Начислить 10% к балансу активным пользователям из России
  const result = await users.updateMany(
    { 
      status: 'active', 
      country: 'Россия',
      balance: { $exists: true }
    },
    [
      { 
        $set: { 
          balance: { 
            $multiply: [ "$balance", Decimal128.fromString("1.1") ] 
          },
          updatedAt: new Date()
        } 
      }
    ] // ← Использование агрегационного пайплайна для обновления (MongoDB 4.2+)
  );

  console.log(`✅ Обновлено ${result.modifiedCount} пользователей`);
  await client.close();
}
```

Диагностика результата

```js
const res = db.users.updateOne(
  { email: "nonexistent@example.com" },
  { $set: { status: "test" } }
);

// Анализ ответа:
if (res.matchedCount === 0) {
  print("⚠️ Документ не найден!");
} else if (res.modifiedCount === 0) {
  print("ℹ️ Документ найден, но изменения не требовались");
} else {
  print(`✅ Успешно обновлено: ${res.modifiedCount}`);
}
```
