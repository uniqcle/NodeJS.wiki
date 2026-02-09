### Управление индексами

```js
// Показать все индексы
db.users.getIndexes()

// По имени индекса
db.users.dropIndex("email_1")

// Все индексы (кроме _id)
db.users.dropIndexes()

// Перестроить индексы
db.users.reIndex()
```

### Создание индексов

```js
// Базовый синтаксис
db.collection.createIndex(
  { поле1: 1, поле2: -1 },
  {
    name: "my_custom_index", // имя (автогенерируется, если не задано)
    unique: false,
    sparse: false,           // индексировать только документы с этим полем
    background: true,        // не блокировать коллекцию при создании
    expireAfterSeconds: 3600 // TTL-индекс для автоматического удаления (для логов)
  }
)
```

1. Одно-полевой индекс (Single Field)

```js
// Индекс по полю email
db.users.createIndex({ email: 1 }) // 1 = по возрастанию, -1 = по убыванию

// Индекс по дате регистрации (для сортировки)
db.users.createIndex({ registeredAt: -1 })

// Создать частичный индекс
db.users.createIndex(
  { email: 1 },
  { partialFilterExpression: { age: { $gt: 18 } } }
)
```

2. Составной индекс (Compound) 

```js
// Для запросов: { country: "Россия", status: "active" }
db.users.createIndex({ country: 1, status: 1 })

// Правило: порядок полей критичен! 
// Индекс (country, status) ускорит:
//   ✅ { country: "Россия" }
//   ✅ { country: "Россия", status: "active" }
//   ❌ { status: "active" } — не использует индекс!
```

3. Уникальный индекс (Unique)

```js
// Гарантирует уникальность email
db.users.createIndex({ email: 1 }, { unique: true })

// Попытка вставить дубликат → ошибка: E11000 duplicate key
```

4. Текстовый индекс (Text)

```js
// Полноценный поиск по тексту (как в поисковике)
db.users.createIndex({ firstName: "text", lastName: "text", interests: "text" })

// Поиск: пользователи с "путешествия" или "фото"
db.users.find({ $text: { $search: "путешествия фото" } })

// Создать индекс с весами для текстового поиска
db.articles.createIndex(
  { title: "text", content: "text" },
  { weights: { title: 10, content: 1 } }
)
```

5. Геопространственный индекс (2dsphere)

```js
// Для поиска пользователей рядом с координатами
db.users.createIndex({ "location.coordinates": "2dsphere" })

// Пример поля в документе:
// location: { type: "Point", coordinates: [37.6173, 55.7558] } // Москва

// Поиск пользователей в радиусе 5 км
db.users.find({
  location: {
    $near: {
      $geometry: { type: "Point", coordinates: [37.6173, 55.7558] },
      $maxDistance: 5000
    }
  }
})
```

6. Многоключевой индекс (Multikey) — для массивов

```js
// Автоматически создаётся при индексации поля-массива
db.users.createIndex({ interests: 1 })

// Запрос: найти пользователей с интересом "йога"
db.users.find({ interests: "йога" }) // использует индекс
```

TTL индексы Time to Live

Используйте для автоматической очистки логов/сессий: ```db.logs.createIndex({ createdAt: 1 }, { expireAfterSeconds: 86400 })```

```js
// Создать индекс с ограниченным временем жизни (TTL)
db.sessions.createIndex({ createdAt: 1 }, { expireAfterSeconds: 3600 }) // 1 час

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
 
 
### Пример в продакшене (Node.js)

```js
// Создание индексов при старте приложения
async function initIndexes() {
  await db.collection('users').createIndexes([
    { key: { email: 1 }, unique: true, name: 'email_unique' },
    { key: { status: 1, country: 1 }, name: 'status_country' },
    { 
      key: { lastLogin: -1 }, 
      partialFilterExpression: { status: 'active' },
      name: 'active_last_login'
    }
  ]);
  console.log('✅ Индексы созданы');
}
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

### Анализ производительности: ```explain()```

```js
db.users.find().explain("executionStats")  // Анализ всего вывода

db.users.find({balance: {$gt: 1000}}) // вывода по фильтру
db.users.find({balance: {$gt: 1000}}).explain("executionStats") // анализ времени выполнения запроса

// Проверить, использует ли запрос индекс
db.users.find({ email: "anna.petrova@example.com" }).explain("executionStats")

// Ключевые поля в выводе:
// "stage": "IXSCAN" → индекс используется ✅
// "stage": "COLLSCAN" → полное сканирование ❌
// "totalDocsExamined": 1 → проверен 1 документ (идеально)
// "executionTimeMillis": 0 → время выполнения в мс
```

Пример плохого запроса (без индекса)

```js
db.users.find({ phone: "+7 (999) 123-45-67" }).explain("executionStats")
// "stage": "COLLSCAN", "totalDocsExamined": 15 → сканирует все 15 документов
```

После создания индекса

```js
db.users.createIndex({ phone: 1 })
db.users.find({ phone: "+7 (999) 123-45-67" }).explain("executionStats")
// "stage": "IXSCAN", "totalDocsExamined": 1 → идеально!
```
