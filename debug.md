### live reload

```
npm i -g supervisor
supervisor server.js
```

### ```debugger```

```
node --inspect-brk index.js

set breakpoints

view -> attach to node process

refresh page 
```

### logging

> ```log4js```

```js
var log4js = require('log4js'); // include log4js

log4js.configure({
    appenders: {
        consoleLog: {
            type: 'console'
        },
        fileLog: {
            type: 'file',
            filename: './logs/testlog.log',
            maxLogSize: 10000, //кб
            pattern: '.yyyy-MM-dd-hh-mm'
        }
    },
    categories: {
        default: { appenders: ['consoleLog'], level: 'error' },
        fileDebug: { appenders: ['fileLog'], level: 'debug' }
    }
})

var loggerE = log4js.getLogger('default');
var loggerD = log4js.getLogger('fileDebug');

loggerE.debug("Debug messages");
loggerE.info('Info message')
loggerE.error("Error message")

loggerD.debug("Debug messages");
loggerD.info('Info message')
loggerD.error("Error message")
```