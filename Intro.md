### Global variables

– Объект для работы с консолью — ```console```

– Глобальная область видимости — ```global```

– Информация о текущем модуле — ```module```

– Информация о текущем процессе — ```process```

– Вспомогательные объекты: ```require```, ```__dirname```, ```__filename```, ```exports```

– Прочее ```Buffer```

```
setTimeout(); 
clearTimeout(); 

setInterval(); 
clearInterval(); 
```

### Custom module

> ```app.js```

```js
const server = require('./server')

server.run(); 
```

> ```server.js```

```js
var log = require('logger')(module) //подключение и передача параметров
var db = require('db')
db.connect();

var User = require('./user')

function run() {
    var vasya = new User("Вася")
    var petya = new User("Петя")

    vasya.hello(petya)
    log(db.getPhrase("Run successful"))
}


if (module.parent) {
    exports.run = run;
} else {
    run()
}
```

> ```user/index.js```

```js
var db = require('db')
var log = require('logger')(module) //подключение и передача параметров

function User(name) {
    this.name = name;
}

User.prototype.hello = function (who) {
    log(db.getPhrase("Hello") + ", " + who.name)
}

module.exports = User;
```

> ```node_modules/db/index.js```

```js
var phrases;

exports.connect = function () {
    phrases = require('db/ru')
}

exports.getPhrase = function (name) {
    if (!phrases[name]) {
        throw new Error("Нет такой фразы " + name)
    }
    return phrases[name]
}
```

> ```node_modules/db/ru.json```

```
{
    "Hello": "Привет", 
    "Run successful": "Запущен успешно"
}
```

> ```node_modules/logger/index.js```

```js
//var log = require('logger')(module)
module.exports = function (module) {

    return function () {
        var args = [module.filename].concat([].slice.call(arguments))
        console.log.apply(console, args)
    }
}
```