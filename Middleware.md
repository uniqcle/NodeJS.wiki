

```js
const express = require('express')
const app = express();
const loggingMiddleware = require('./custom/loggingMiddleware')

//1 вар. для всех маршрутов
app.use(loggingMiddleware)

app.get('/', (req, res) => {
    res.send('Home page')
})

//2 вар. В качестве параметра для одного маршрута
app.get('/users', authorizeUsersAccess, (req, res) => {
    res.send('Users page')
})

function authorizeUsersAccess(req, res, next) {
    if (req.query.admin === 'true') {
        next()
    }

    res.send('ERROR: You must be an admin')
    next()
}

app.listen(3000, () => console.log('server is running...'))
```
> ```custom/loggingMiddleware.js```
```js
const loggingMiddleware = (req, res, next) => {
    console.log(`${new Date().toISOString()}: ${req.originalUrl}`)
    next();
}

module.exports = loggingMiddleware; 
```

### Middleware Will Execute In Order
```js
const express = require('express')
const app = express()

app.use(middlewareThree)
app.use(middlewareOne)

app.get('/', middlewareTwo, middlewareFour, (req, res) => {
  console.log('Inside Home Page')
  res.send('Home Page')
})

function middlewareOne(req, res, next) {
  console.log('Middleware One')
  next()
}

function middlewareTwo(req, res, next) {
  console.log('Middleware Two')
  next()
}

function middlewareThree(req, res, next) {
  console.log('Middleware Three')
  next()
}

function middlewareFour(req, res, next) {
  console.log('Middleware Four')
  next()
}

app.listen(3000, () => console.log('Server Started'))
```
```
Middleware Three
Middleware One
Middleware Two
Middleware Four
```