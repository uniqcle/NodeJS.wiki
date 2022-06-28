- [RESTful](https://github.com/uniqcle/NodeJS/wiki/Building-RESTful-API's#restful)
- [Route Parameters](https://github.com/uniqcle/NodeJS/wiki/Building-RESTful-API's#route-parameters)
- [Handling ```GET```, ```POST```, ```PUT```, ```DELETE``` requests](https://github.com/uniqcle/NodeJS/wiki/Building-RESTful-API's#handling-get-post-put-delete-requests)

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

### Handling ```GET```, ```POST```, ```PUT```, ```DELETE``` requests

```js
const express = require('express')
const Joi = require('joi')
const app = express();

app.use(express.json())

const courses = [
    { id: 1, name: 'course1' },
    { id: 2, name: 'course2' },
    { id: 3, name: 'course3' }
]

app.get('/', (req, res) => {
    res.send('Main page')
});

app.get('/api/courses', (req, res) => {
    res.send(courses)
})

//POST 
app.post('/api/courses', (req, res) => {

    const { error } = validateCourse(req.body)

    if (error) {
        //400 bad request
        res.status(400).send(result.error.details[0].message)
        return;
    }

    const course = {
        id: courses.length + 1,
        name: req.body.name
    };
    courses.push(course)
    res.send(course)
})

//GET BY ID
app.get('/api/courses/:id', (req, res) => {
    const course = courses.find(c => c.id === parseInt(req.params.id))
    if (!course) return res.status(404).send('The course is not found')
    res.send(course)
})

//UPDATE BY ID
app.put('/api/courses/:id', (req, res) => {
    //look up the course
    // if not existing, return 404
    const course = courses.find(c => c.id === parseInt(req.params.id))
    if (!course) {
        res.status(404).send('The course is not found')
        return;
    }
    // or 
    // if (!course) return res.status(404).send('The course is not found')

    //validate
    //if invalid, return 400 - bad request
    const { error } = validateCourse(req.body)

    if (error) {
        //400 bad request
        return res.status(400).send(result.error.details[0].message)
    }

    //update course
    course.name = req.body.name;
    //return the updated course
    res.send(course)
})

//DELETE
app.delete('/api/courses/:id', (req, res) => {
    //look up the course
    //not existing, return 404
    const course = courses.find(c => c.id === parseInt(req.params.id))
    if (!course) return res.status(404).send('The course is not found')

    //delete
    const index = courses.indexOf(course)
    courses.splice(index, 1)

    //return the same course
    res.send(course)
})

const port = process.env.PORT || 3000;
app.listen(3000, () => console.log(`We are listening ${port}...`))

function validateCourse(course) {
    const schema = {
        name: Joi.string().min(3).required()
    }

    return Joi.validate(course, schema)
}
```