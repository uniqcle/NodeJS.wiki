> ```GET```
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

> ```GET``` 

```js
//request          
GET /api/customers/1 

//response
{id: 1, name: ''}
```

> ```PUT``` _updating item_

```js
//request       
PUT /api/customers/1  
{name: ''}   

//response
{id: 1, name: ''}
```

> ```DELETE``` 

```js
//request
DELETE /api/customers/1
```

> ```POST``` _creating_

```js
//request   
POST /api/customers
{name: ''}

//response
{id: 1, name: ''}     
```