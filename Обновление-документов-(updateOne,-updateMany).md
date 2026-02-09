✅ ВСЕГДА используйте операторы обновления:

```js
db.users.updateOne(
  { email: "anna.petrova@example.com" },
  { $set: { firstName: "Анна", lastName: "Новая" } } // ← Оператор $set
)
```