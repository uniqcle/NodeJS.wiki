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