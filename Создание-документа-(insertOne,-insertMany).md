
### ```insertOne``` — вставка одного документа

```js
db.коллекция.insertOne(
  { /* документ */ },
  { /* опции (необязательно) */ }
)
```

Пример в ```mongosh```

```js
use shop_db
db.products.insertOne({
  name: "Беспроводные наушники",
  price: 7990,
  category: "audio",
  stock: 42,
  specs: {
    bluetooth: "5.2",
    battery: "20h"
  },
  tags: ["wireless", "premium"],
  createdAt: new Date()
})

// результат
{
  acknowledged: true,
  insertedId: ObjectId("67a1b2c3d4e5f6a7b8c9d0e1")
}
```