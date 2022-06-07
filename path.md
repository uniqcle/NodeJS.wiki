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

<details>
<summary>Задача: работа с файлами</summary>

```js
// Через переменную окружения передать строку, записать в файл
// прочитать файл, посчитать кол-во слов в файле и записатьих в новый файл
// count.txt, затем удалить первый файл. 

const writeFileAsync = async (path, data) => {
    return new Promise((res, rej) => fs.writeFile(path, data, err => {
        if (err) return res(err.message);
        res();
    }));
}

const readFileAsync = async (path) => {
    return new Promise((res, rej) => fs.readFile(pathFile, { encoding: 'utf-8' }, (err, data) => {
        if (err) return rej(err.message)
        res(data)
    }));
}

const deleteFileAsync = async (path) => {
    return new Promise((res, rej) => fs.rm(path, err => {
        if (err) return rej(err.message)
        res('File is deleted...')
    }));
}

const text = process.env.TEXT || 'test asfsad fasdfsadf afsdfasf';

writeFileAsync(pathFile, text)
    .then(() => readFileAsync(pathFile))
    .then((data) => data.split(' ').length)
    .then(count => writeFileAsync(path.resolve(__dirname, 'fs_count.txt'), `Кол-во слов ${count}`))
    .then(() => deleteFileAsync(pathFile))
    .then(data => console.log(data))
```

</details>