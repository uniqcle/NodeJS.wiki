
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

const res = db.orders.insertOne(order);
if (!res.acknowledged) {
  throw new Error("Запись не подтверждена сервером!");
}
```

### ```insertMany``` — массовая вставка


```js
db.коллекция.insertMany(
  [ {док1}, {док2}, ... ],
  {
    ordered: true,      // остановить при первой ошибке? (по умолчанию: true)
    bypassDocumentValidation: false // игнорировать валидатор? (осторожно!)
  }
)
```

```js
db.products.insertMany([
  { name: "Чехол", price: 1490, category: "accessories", stock: 200 },
  { name: "Зарядка", price: 2990, category: "accessories", stock: 150 },
  { 
    _id: "custom_id_001", // свой _id
    name: "Подарочная упаковка", 
    price: 490, 
    stock: 500 
  }
])

{
  acknowledged: true,
  insertedIds: {
    '0': ObjectId("67a1b2c3d4e5f6a7b8c9d0e2"),
    '1': ObjectId("67a1b2c3d4e5f6a7b8c9d0e3"),
    '2': "custom_id_001"
  }
}
```

### Пример через Node.js (драйвер 6.x)

```js
const { MongoClient, ObjectId, Decimal128 } = require('mongodb');

async function addProducts() {
  const client = new MongoClient('mongodb://localhost:27017');
  await client.connect();
  const db = client.db('shop_db');
  
  // insertOne
  await db.collection('products').insertOne({
    _id: new ObjectId(),
    name: "Умная лампа",
    price: Decimal128.fromString("2499.90"),
    createdAt: new Date()
  });

  // insertMany с обработкой ошибок
  try {
    const result = await db.collection('products').insertMany([
      { name: "Розетка", price: 890 },
      { name: "Удлинитель", price: 1290 }
    ], { ordered: false });
    console.log(`✅ Вставлено: ${Object.keys(result.insertedIds).length}`);
  } catch (error) {
    console.error("❌ Ошибки вставки:", error.writeErrors);
  }

  await client.close();
}
```
