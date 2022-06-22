> getting all
```js
//request
GET /api/customers

//response
[
  {id: 1, name: ''},
  {id: 1, name: ''},
  ...
]
```

> getting item

```js
//request          
GET /api/customers/1 

//response
{id: 1, name: ''}
```

```       
PUT /api/customers/1      // updating item
DELETE /api/customers/1  //deleting
POST /api/customers     //creating
```