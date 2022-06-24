- [RESTful]()
- [Route Parameters]()

### RESTful 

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

### Route Parameters

```js
///api/posts/2022/7/
app.get('/api/posts/:year/:month', (req, res) => {
    res.send(req.params) //{"year":"2022","month":"7"}
})

///api/posts/2022/7?sortBy=name
app.get('/api/posts/:year/:month', (req, res) => {
    res.send(req.query) //{"sortBy":"name"}
})

app.get('/api/courses/:id', (req, res) => {
    const course = courses.find(c => c.id === parseInt(req.params.id))
    if (!course) res.status(404).send('The course is not found')
    res.send(course)
})
```