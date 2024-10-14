### Global variables

– Объект для работы с консолью — ```console```

– Глобальная область видимости — ```global```

– Информация о текущем модуле — ```module```

– Информация о текущем процессе — ```process```

```js
const port = process.env.PORT || 3000;
```

```js
const args = process.argv; 
console.log(args)
[
  'C:\\Program Files\\nodejs\\node.exe',
  'C:\\uniqcleNode\\app2',
  '2',
  'df',
  'gsa'
]
```

> in Windows

```
set PORT=5000
```

– Вспомогательные объекты: ```require```, ```__dirname```, ```__filename```, ```exports```

– Прочее ```Buffer```

```
setTimeout(); 
clearTimeout(); 

setInterval(); 
clearInterval(); 
```

