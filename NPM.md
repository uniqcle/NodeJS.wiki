```
npm init                          //генерация package.json npm init --yes
npm adduser                      //добавить user. Лог и пасс
npm login 
npm publish                     //публикация на npm
npm version major/minor/patch  // апгрейд версии для публикации
npm search supermodule         //поиск 
npm i supermodule             //установка 
npm up                        // обновление
npm r supermodule             // удаление
npm uninstall supermodule     // удаление
npm start                     // запуск
npm list                      //просмотр зависимостей 
npm list --depth=0 
npm outdated                 //просмотр устаревших версий
npm update                   // обновление минорн. версии
npm i jshint --save-dev      //пакеты для разработки
```
```js
//package.json
...
  "scripts": {
    "start": "node ./lessons/process.js"
  },
...
```
### Semantic Version

```
Break.Feature.BugFix
"mongoose": "^6.3.8" // 6.x
"mongoose": "~6.3.8" // 6.3.x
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
