### Управление индексами

```js
// Показать все индексы
db.users.getIndexes()

// Удалить индекс по имени
db.users.dropIndex("name_1")

// Удалить все индексы (кроме _id)
db.users.dropIndexes()

// Перестроить индексы
db.users.reIndex()
```

### Создание индексов

```js
// Создать простой индекс
db.users.createIndex({ name: 1 }) // 1 - по возрастанию, -1 - по убыванию

// Создать составной индекс
db.users.createIndex({ name: 1, age: -1 })

// Создать уникальный индекс
db.users.createIndex({ email: 1 }, { unique: true })

// Создать индекс с ограниченным временем жизни (TTL)
db.sessions.createIndex({ createdAt: 1 }, { expireAfterSeconds: 3600 }) // 1 час

// Создать текстовый индекс
db.articles.createIndex({ title: "text", content: "text" })

// Создать геопространственный индекс
db.places.createIndex({ location: "2dsphere" })

// Создать частичный индекс
db.users.createIndex(
  { email: 1 },
  { partialFilterExpression: { age: { $gt: 18 } } }
)

// Создать индекс с весами для текстового поиска
db.articles.createIndex(
  { title: "text", content: "text" },
  { weights: { title: 10, content: 1 } }
)

db.users.find().explain("executionStats")

db.users.createIndex({createdAt: 1}, {expireAfterSeconds: 300})

db.users.find({balance: {$gt: 1000}}) // пользуемся
db.users.find({balance: {$gt: 1000}}).explain("executionStats") // время выполнения запроса
``` 



### TTL индексы Time to Live

```js
app> db.users.createIndex({createdAt: 1}, {expireAfterSeconds: 300})
createdAt_1
app> db.users.getIndexes()
[
  { v: 2, key: { _id: 1 }, name: '_id_' },
  {
    v: 2,
    key: { createdAt: 1 },
    name: 'createdAt_1',
    expireAfterSeconds: 300
  }
]
```

Создавайте индексы один раз при развёртывании приложения или миграции схемы:

```js
// Пример скрипта миграции (Node.js)
async function createIndexes() {
  await db.collection('users').createIndex({ email: 1 }, { unique: true });
  await db.collection('users').createIndex({ status: 1, country: 1 });
  console.log('✅ Индексы созданы');
}
```

Никогда не создавайте индекс в цикле — это критическая ошибка:

```js
// ❌ АБСОЛЮТНО НЕЛЬЗЯ!
users.forEach(user => {
  db.users.createIndex({ email: 1 }); // ← Создаст 1000 одинаковых индексов!
  db.users.insertOne(user);
});
```

