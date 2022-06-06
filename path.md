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

### Creating folders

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

### Delete folder

```js
fs.rm(path.resolve(__dirname, 'dir'), { recursive: true }, err => {
    if (err) throw err;
})

//deprecated
fs.rmdir(path.resolve(__dirname, 'dir'), err => {
    if (err) throw err;
})
```

### Creating file and writing txt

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
//Создает файл и записывает
const writeFileAsync = async (path, data) => {
    return new Promise((res, rej) => fs.writeFile(path, data, err => {
        if (err) {
            return rej(err.message)
        }
        res()
    }))
}

//writeFileAsync();

//ассинхр. ф-я дозаписи в txt-файл
const appendFileAsync = async (path, data) => {
    return new Promise((res, rej) => fs.appendFile(path, data, err => {
        if (err) {
            return rej(err.message)
        }
        res()
    }));
}
//Чтение файла
const readFileAsync = async (path) => {
    return new Promise((res, rej) => fs.readFile(path, { encoding: 'utf-8' }, (err, data) => {
        if (err) {
            return rej(err.message)
        }
        res(data)
    }))
}

//Создаем файл и дозаписываем
const fullNameFile = path.resolve(__dirname, 'file.txt');

writeFileAsync(fullNameFile, 'data...')
    .then(() => appendFileAsync(fullNameFile, 'data1...'))
    .then(() => appendFileAsync(fullNameFile, 'data2...'))
    .then(() => appendFileAsync(fullNameFile, 'data3...'))
    .then(() => readFileAsync(fullNameFile))
    .then(data => console.log(data))
    .catch(err => console.log(err))

//Удаление файла
const removeFileAsync = async (path) => {
    return new Promise((res, rej) => fs.rm(path, err => {
        if (err) return rej(err.message)
        resolve();
    }))
}

removeFileAsync(fullNameFile)
    .then(() => console.log('Файл был удален'))
```