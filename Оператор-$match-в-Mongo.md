```js
// Активные пользователи из России
db.users.aggregate([
  { $match: { status: "active", country: "Россия" } }
])
```

```js
db.orders.aggregate([
  // Фильтрация за последний месяц
  { $match: { 
      createdAt: { 
        $gte: new Date(Date.now() - 30 * 24 * 60 * 60 * 1000) 
      } 
  }}
])
```
