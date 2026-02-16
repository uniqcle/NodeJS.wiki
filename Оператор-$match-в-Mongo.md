```js
// Активные пользователи из России
db.users.aggregate([
  { $match: { status: "active", country: "Россия" } }
])
```