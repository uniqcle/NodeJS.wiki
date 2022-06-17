- [```process```](https://github.com/uniqcle/NodeJS/wiki/in-build-modules#process)
- [```path```](https://github.com/uniqcle/NodeJS/wiki/in-build-modules#path)
- [```URL```](https://github.com/uniqcle/NodeJS/wiki/in-build-modules#url)
- [```fs```](https://github.com/uniqcle/NodeJS/wiki/in-build-modules#fs)
  * [```fs.mkdirSync/fs.mkdir```](https://github.com/uniqcle/NodeJS/wiki/in-build-modules#fsmkdirsyncfsmkdir-creating-folders)
  * [```fs.readdirSync/fs.readdir```](https://github.com/uniqcle/NodeJS/wiki/in-build-modules#fsreaddirsyncfsreaddir-read-directory)
  * [```fs.rm```](https://github.com/uniqcle/NodeJS/wiki/in-build-modules#fsrm-delete-folder)
  * [```fs.writeFile/fs.appendFile```](https://github.com/uniqcle/NodeJS/wiki/in-build-modules#fswritefilefsappendfile-creating-file-and-writing-txt)
  * [using ```Promises```](https://github.com/uniqcle/NodeJS/wiki/in-build-modules#using-promises)
- [```os```](https://github.com/uniqcle/NodeJS/wiki/in-build-modules#os)

## ```process```

> ```process``` глобально доступный объект

```
process.pid //номер процесса
process.env //переменные окружения, по-умолч. 
process.env.PORT
```

### custom env variables

**Через скрипт start.** Нужен пакет ```cross-env```

```js
"scripts": {
    "start": "cross-env PORT=5000 NODE_ENV=production node ./lessons/process.js"
},
```

**Через файл** ```.env```. Нужен пакет ```dotenv```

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

### custom arguments

```
npm start sdf asdf
```

```js
process.argv //отображение команд в массиве
```

## ```path```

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

## ```URL```

```js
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

## ```fs```

### ```fs.mkdirSync/fs.mkdir``` creating folders

```js
const fs = require('fs')
const path = require('path')

//Sync
fs.mkdirSync(path.resolve(__dirname, 'dir', 'dir2', 'dir3'), { recursive: true }) //создание вложен. папок

//Assync
fs.mkdir(path.resolve(__dirname, 'dir'), (err) => {   // Ассинхронно
    if (err) {
        console.log(err)
        return;
    }
    console.log('Папка создана')
})
```

### ```fs.readdirSync/fs.readdir``` read directory 

```js
const files = fs.readdirSync('./')

fs.readdir('./', (err, filesInDir) => {
    if (err) console.log('Error', err)
    console.log(filesInDir);
})
```

### ```fs.rm``` delete folder

```js
fs.rm(path.resolve(__dirname, 'dir'), { recursive: true }, err => {
    if (err) throw err;
})

//deprecated
fs.rmdir(path.resolve(__dirname, 'dir'), err => {
    if (err) throw err;
})
```

### ```fs.writeFile/fs.appendFile``` creating file and writing txt

```js
fs.writeFile(path.resolve(__dirname, 'test.txt'), 'string to write', err => {
    if (err) throw err;
    console.log('Файл записан')
})

//дозапись
fs.appendFile(path.resolve(__dirname, 'test.txt'), 'addition txt', err => {
    if (err) throw err;
    console.log('Файл записан')
})
```

> creating file and finish writing txt. Callbacks!

```js
fs.writeFile(path.resolve(__dirname, 'test.txt'), 'string to write', err => {
    if (err) throw err;

    fs.appendFile(path.resolve(__dirname, 'test.txt'), 'addition txt', err => {
        if (err) throw err;
        console.log('Файл записан')
    })
})
```

### using ```Promises```

<details> 
<summary>fsPromise</summary>

```js
fsPromise.mkdir('/').then().catch()
fsPromise.readFile('/').then().catch()
fsPromise.writeFile('/').then().catch()
fsPromise.appendFile('/').then().catch()
fsPromise.rm('/').then().catch()
fsPromise.rmdir('/').then().catch()
```

</details>

```js
const fs = require('fs')
const path = require('path')
const fileName = path.resolve(__dirname, 'fs.txt');

//Создание и запись в файл
const writeFileAsync = async (path, data) => {
    return new Promise((res, rej) => fs.writeFile(path, data, err => {
        if (err) return rej(err.message)
        res();
    }));
}
//Дозапись
const appendFileAsync = async (path, data) => {
    return new Promise((res, rej) => fs.appendFile(path, data, e => {
        if (e) return rej(e.message)
        res();
    }));
}
//Чтение
const readFileAsync = async (path) => {
    return new Promise((res, rej) => fs.readFile(path, { encoding: 'utf-8' }, (err, data) => {
        if (err) return rej(err.message)
        res(data)
    }))
}
//Удаление
const deleteFileAsync = async (path) => {
    return new Promise((res, rej) => fs.rm(path, err => {
        if (err) throw err;
        console.log('File is deleted...')
    }));
}

writeFileAsync(fileName, '234234')
    .then(() => appendFileAsync(fileName, 'qweqweqw qweqweqwe asdfadsf'))
    .then(() => readFileAsync(fileName))
    .then(data => console.log(data))
    .then(() => deleteFileAsync(fileName))
```
## ```os```

```js
const os = require('os')
const cluster = require('cluster')


os.platform()
os.arch()              //архитектура процессора
os.cpus()             //массив с данными ядра процессора
os.cpus().length      //кол-во ядер


//cluster чтобы однопоточному nodejs приложению использовать все возможности многоядерных систем.
if (cluster.isMaster) { //если процесс главный
    for (let i = 0; i < os.cpus().length - 1; i++) {
        cluster.fork() //если процесс главный, запускаем дочерние процессы для каждого ядра. 
    }
} else {
    console.log(`Воркер с pid=${process.pid} запущен`)

    setInterval(() => {
        console.log(`Воркер с pid=${process.pid} еще работает`)
    }, 5000);
}
``` 

### ```util```, ```console```

```js
util.inspect(obj) //вывод объекта { a: 5, b: 6 }
util.format("My %s %d %j", "string", 123, { test: "obj" }) //My string 123 {"test":"obj"}
console.log("My %s %d %j", "string", 123, { test: "obj" }) //аналогично в консоли
```