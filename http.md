> simple ```http```

```js
const http = require('http');

const server = http.createServer((req, res) => {
    if (req.url === '/') {
        res.write('hello world')
        res.end();
    }
    if (req.url === '/api/course') {
        res.write(JSON.stringify([1, 2, 3]))
        res.end();
    }
})


server.listen(3000);

console.log('listening on port 3000...')
```
> alternative 

```js
let http = require('http')

let server = http.Server(); //eventEmitter

server.listen(1337, '127.0.0.1')

let counter = 0;

server.on('request', (req, res) => {
    res.end('Hello, world' + ++counter)
})
```