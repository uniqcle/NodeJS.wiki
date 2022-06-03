> ```process``` глобально доступный объект

```
process.pid //номер процесса
process.env //переменные окружения, по-умолч. 
process.env.PORT

> при запуске передавать переменные нужен пакет ```cross-env```

```js
"scripts": {
    "start": "cross-env PORT=5000 NODE_ENV=production node ./lessons/process.js"
},
```

> либо через файл ```.env```. Чтоб его читать нужен пакет ```dotenv``

> ```.env```

```
PORT=6000
NODE_ENV=development
```

> ```process.js```
```js
const dotenv = require('dotenv')
dotenv.config(); 

console.log(process.env.PORT) //получаем данные уже из .env
console.log(process.env.NODE_ENV)
```