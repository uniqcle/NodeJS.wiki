### live reload

```
npm i -g supervisor
supervisor server.js

npm i -g nodemon
nodemon index.js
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

> ```bunyan```

```js
const bunyan = require('bunyan')
var RotatingFileStream = require('bunyan-rotating-file-stream');

const log = bunyan.createLogger({
    name: 'myApp',
    host: 'myHost',
    streams: [
        {
            stream: process.stdout, //вывод в консоль
            level: 'error'
        },
        {
            level: 'debug',
            stream: new RotatingFileStream({
                path: './bunyan.log',
                period: '1d',          // daily rotation
                //totalFiles: 10,        // keep 10 back copies
                rotateExisting: true,  // Give ourselves a clean file when we start up, based on period
                threshold: '10m',      // Rotate log files larger than 10 megabytes
                // totalSize: '20m',      // Don't keep more than 20mb of archived log files
                gzip: true             // Compress the archive log files to save space
            })
        }
    ]
})

log.info('info message')
log.debug('debug message')
log.error('error message')
```
> ```winston```

```js
const winston = require('winston');
const winstonDailyRotatingFile = require('winston-daily-rotate-file');

const log = winston.createLogger({
    format: winston.format.json(),
    transports: [
        new winston.transports.Console({
            level: 'error'
        }),
        new winstonDailyRotatingFile({
            filename: 'winston-%DATE%.log',
            datePattern: 'YYYY-MM-DD-HH',
            zippedArchive: true,
            maxSize: '20m',
            maxFiles: '14d',
            level: 'debug'
        })
    ]
})


log.info('info message')
log.debug('debug message')
log.error('error message')
```