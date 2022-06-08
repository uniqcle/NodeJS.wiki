### Global variables

– Объект для работы с консолью — ```console```

– Глобальная область видимости — ```global```

– Информация о текущем модуле — ```module```

– Информация о текущем процессе — ```process```

– Вспомогательные объекты: ```require```, ```__dirname```, ```__filename```, ```exports```

– Прочее ```Buffer```

### Custom module

> ```app.js```

```js
const server = require('./server')

server.run(); 
```