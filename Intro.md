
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