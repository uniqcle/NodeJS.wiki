
Метод | Назначение | Возвращает | Безопасность
-- | -- | -- | --
```deleteOne(filter)``` | Удаляет первый найденный документ | ```{ acknowledged, deletedCount }``` | ✅ Рекомендуется для точечного удаления
```deleteMany(filter)``` | Удаляет все подходящие документы | ```{ acknowledged, deletedCount }``` | ⚠️ Осторожно: массовое удаление
```findOneAndDelete(filter, options)``` | Удаляет + возвращает удалённый документ | ```{ value: документ \| null, ok: 1 }``` | ✅ Для аудита / отмены операции

Удалить одного пользователя по email

```js
db.users.deleteOne({ email: "pavel.f@example.com" })
// Результат: { acknowledged: true, deletedCount: 1 }
```

Удаление по _id (частый кейс)

```js
// В mongosh
db.users.deleteOne({ _id: ObjectId("67a1b2c3d4e5f6a7b8c9d0e1") })

// В Node.js
await users.deleteOne({ _id: new ObjectId("67a1b2c3d4e5f6a7b8c9d0e1") })
```

Удаление с использованием регулярного выражения

```js
// Удалить всех пользователей с тестовыми email
db.users.deleteMany({ email: /test|temp|demo/i })
```


Удалить всех забаненных пользователей

```js
db.users.deleteMany({ status: "banned" })
// Результат: { acknowledged: true, deletedCount: 1 } // (София из примера)
```

Удалить с возвратом документа (аудит!)

```js
const deleted = db.users.findOneAndDelete(
  { email: "sofia.ivanova@example.com" },
  { projection: { firstName: 1, lastName: 1, bannedReason: 1, _id: 0 } }
)
printjson(deleted.value)
// Вывод: { "firstName": "София", "lastName": "Иванова", "bannedReason": "спам в комментариях" }
```

Удалить всех неактивных пользователей, зарегистрированных до 2024

```js
db.users.deleteMany({
  status: "inactive",
  registeredAt: { $lt: ISODate("2024-01-01") }
})
// Результат: { deletedCount: 2 } // (Екатерина + возможно другие)
```

Удалить пользователей без подтверждённого email И с нулевым балансом

```js
db.users.deleteMany({
  verified: false,
  balance: NumberDecimal("0.00"),
  ordersCount: 0
})
```


Удаление в транзакции (для критичных операций)

```js
const session = client.startSession();
try {
  await session.withTransaction(async () => {
    await users.deleteOne({ _id: userId }, { session });
    await logs.insertOne({ action: "user_deleted", userId }, { session });
  });
} finally {
  await session.endSession();
}
```

### Soft Delete вместо физического удаления (рекомендуется!)

```js
// Логическое удаление с пометкой
db.users.updateOne(
  { email: "test@example.com" },
  {
    $set: {
      status: "deleted",
      deletedAt: new Date(),
      deletedBy: "admin_script",
      deletionReason: "user request"
    }
  }
)

// Восстановление возможно!
db.users.updateOne(
  { email: "test@example.com" },
  { $set: { status: "active" }, $unset: { deletedAt: "", deletedBy: "" } }
)
```


### Пример в Node.js (драйвер 6.x)

```js
const { MongoClient, ObjectId } = require('mongodb');

async function cleanupInactiveUsers() {
  const client = new MongoClient('mongodb://localhost:27017');
  await client.connect();
  const users = client.db('shop_db').collection('users');

  // 1. Проверка количества
  const count = await users.countDocuments({
    status: "inactive",
    lastLogin: { $lt: new Date(Date.now() - 365 * 24 * 60 * 60 * 1000) } // не входил > года
  });
  console.log(`Найдено неактивных пользователей: ${count}`);

  if (count === 0) {
    console.log("✅ Удалять нечего");
    await client.close();
    return;
  }

  // 2. Безопасное удаление с логированием
  const result = await users.deleteMany({
    status: "inactive",
    lastLogin: { $lt: new Date(Date.now() - 365 * 24 * 60 * 60 * 1000) }
  });

  console.log(`✅ Удалено пользователей: ${result.deletedCount}`);
  
  // 3. Запись в лог аудита
  await client.db('audit').collection('deletions').insertOne({
    operation: "cleanup_inactive_users",
    deletedCount: result.deletedCount,
    timestamp: new Date(),
    operator: "system_scheduler"
  });

  await client.close();
}
```

🌟 Главное правило 2026 года:

Физическое удаление — крайняя мера.
В 90% случаев предпочтительнее использовать логическое удаление (поле ```status: "deleted"```) или анонимизацию данных. Это сохраняет целостность системы, упрощает аудит и соответствует современным требованиям к защите данных. 🛡️

