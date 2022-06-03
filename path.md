### ```path```

```js
const path = require('path');

path.join(__dirname, 'first', 'second')           //склеивает несколько участков пути first\second
path.join(__dirname, '..')                       //поднимаемся выше
const full = path.resolve('first', 'second.js') //возвращает абсолют. путь
path.parse(full)                               //разбивака пути
path.sep                                      //разделитель в ОС
path.isAbsolute(full)
path.basename(full)                        //second
path.extname(full)                        //.js
```

### ```URL```

```js
//--------------------------------------------//
const siteUrl = "http://localhost:8080/users?id=2345"
const url = new URL(siteUrl)
```
```
URL {
  href: 'http://localhost:8080/users?id=2345',
  origin: 'http://localhost:8080',
  protocol: 'http:',
  username: '',
  password: '',
  host: 'localhost:8080',
  hostname: 'localhost',
  port: '8080',
  pathname: '/users',
  search: '?id=2345',
  searchParams: URLSearchParams { 'id' => '2345' },
  hash: ''
}
```

### ```fs```
