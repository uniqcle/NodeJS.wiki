
```js
node -v
npm -v
npm install npm -g  //Установка, обновление npm
npm search hook.io  // Поиск пакета
npm view hook.io    // Просмотр информации о пакете
npm install http-server //Установка пакета
```
```js
//To create a project, using npx, run:
npx create-app-template my-project

//To install in your system, using npm, run:
npm install create-app-template

//For a global instalation, using npm, run:
npm install -g create-app-template

//If installed globally, run:
cat my-project or create-app-template my-project
```

### Global variables

– Объект для работы с консолью — ```console```

– Глобальная область видимости — ```global```

– Информация о текущем модуле — ```module```

– Информация о текущем процессе — ```process```

– Вспомогательные объекты: ```require```, ```__dirname```, ```__filename```, ```exports```

– Прочее ```Buffer```


## NPM/Packages
```js
// Инициализация и запуск
npm -v                    // какая версия у инструмента
npm init                  // инициализация
npm i                     // устанавливает все зависимости из package.json (если нет папки modules)
npm install               // аналог
npm update                // обновить все пакеты, описанные в package.json
npm update express        // Обновление конкретного модуля
npm uninstall express     // Для удаления пакет из зависимостей вашего проекта
npm uninstall express --save // Если вы хотите также удалить его из package.json
npm run start             // запуск скриптов из package.json
npm run prod 

// Установка пакетов
npm i express --save      // установка пакета с сохранением зависимостей
npm i nodemon --save-dev // --save-dev OR -D отвечает за инфраструктуру приложения 
npm i nodemon -g         // установка глобально пакета для разработки.
npm i ejs                // пакет помогающий шаблонизировать html
npm i body-parser 
npm i request --save  // работа с request на сторонние ресурсы
npm i request-promise 
```

### NVM

```
nvm list available   //список доступных версий node на серваке
nvm list             //installed versions
nvm install 14.17.0  // install node
nvm use 14.17.0
```

<details>
<summary> Работа с модулями </summary>

```js
const data = `
    Hello, World!
    I'm NodeJs
`
const fs = require('fs'); 
fs.writeFileSync('nodejs.txt', data); 
const result = fs.readFileSync('nodejs.txt', 
                {encoding: 'utf-8'}
                ); 
console.log(result); 
```

```js
// web server
 const http = require('http')

 http
    .createServer(function(req, res){
        res.writeHead(200, { 'Content-Type' : 'text/plain'}); 
        res.end('Hello, world!')
    })
    .listen(3000); 

console.log('Server is running on localhost:3000')    
```

</summary>