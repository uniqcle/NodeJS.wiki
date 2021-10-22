### Global variables

– Объект для работы с консолью — ```console```

– Глобальная область видимости — ```global```

– Информация о текущем модуле — ```module```

– Информация о текущем процессе — ```process```

– Вспомогательные объекты: ```require```, ```__dirname```, ```__filename```, ```exports```

– Прочее ```Buffer```

```js
// Глобальная переменная
console.log(__dirname);  // Путь до текущ. дир.
console.log(__filename); // Путь до текущ. файла 
```

### ESLing
 
>  Настройки VSCode
```
Ctrl+Shift+P 
settings.json                          //Настройки VSCode
```

> Установленные модули
```js
npm i --save-dev eslint
npm i --save-dev eslint-config-standard
npm i --save-dev eslint-config-airbnb // Style guide по JS
eslint-config-prettier   // Для правильной работы prettier и eslint
eslint-plugin-html       // Чтобы видеть ошибки html в теге script
eslint-plugin-import     // Предотвращает ошибки имен, путей к файлам. 
eslint-plugin-prettier 
prettier
``` 

> ```.eslintrc``` Создаем файл
```js
{
    "extends": ["standard", "airbnb/base"], //конфигурация
    "rules": {
     "no-extra-semi": "error",
     "semi": [2, "always"]
    }
}
```

> ```.eslintignore``` Исключаем файлы, которые не должны проверяться

```js
node_modules
/.vscode
/.git
```

> ```packages.json```

```js
  "scripts": {
    ...
    "lint": "eslint ./src", 
    "lint:fix": "eslint ./src --fix"
  },
```

```js
node -v        // версия node js
node index.js // start node
node          // REPL
```
