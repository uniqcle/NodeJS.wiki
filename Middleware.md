 * [Custom Middleware](https://github.com/uniqcle/NodeJS/wiki/Middleware#custom-middleware)
 * [Middleware in Order](https://github.com/uniqcle/NodeJS/wiki/Middleware#middleware-in-order)
 * [Built-in Middleware](https://github.com/uniqcle/NodeJS/wiki/Middleware#built-in-middleware)
 * [Third-party Middleware](https://github.com/uniqcle/NodeJS/wiki/Middleware#third-party-middleware)

### Custom Middleware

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

### Middleware in Order
```js
const express = require('express')
const app = express();
const log = require('./custom/loggingMiddleware')

const logInfo = (req, res, next) => {
    console.log('info logging...')
    next()
}

////////////////////////////////////////////////
//1 вар. Глобально для всех маршрутов. Вызов до
////////////////////////////////////////////////
app.use(log)

app.get('/', (req, res) => {
    res.send('Home page')
})

////////////////////////////////////////////////
//2 вар. В качестве параметра для одного маршрута. Во время
////////////////////////////////////////////////
app.get('/users', auth, (req, res) => {
    res.send('Users page')
})

function auth(req, res, next) {
    if (req.query.admin === 'true') {
        next()
    }

    res.send('ERROR: You must be an admin')
    next()
}
////////////////////////////////////////////////
//3 вар. В конце обработки маршрута. После
////////////////////////////////////////////////
app.get('/info', (req, res, next) => {
    res.send('info page get')
    next()
})

app.use(logInfo)

app.listen(3000, () => console.log('server is running...'))
```
```
Middleware Three
Middleware One
Middleware Two
Middleware Four
```

### Built-in Middleware

```js
app.use(express.json())
app.use(express.urlencoded({ extended: true }))
app.use(express.static('public'))                 //static files
```

### Third-party Middleware

```js
app.use(helmet())             //security
app.use(morgan())             //logging
```