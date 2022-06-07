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