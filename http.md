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
let url = require('url')

let server = new http.Server((req, res) => {

    console.log(req.headers)

    let urlParsed = url.parse(req.url, true)

    if (urlParsed.pathname == '/echo' && urlParsed.query.message) {
        //res.writeHead(200, "OK", { 'Cache-control': 'no-cache' })
        res.setHeader('Cache-control', 'no-cache');
        res.end(urlParsed.query.message)
    } else {
        res.statusCode = 404;
        res.end("Page not Found")
    }

})

server.listen(1337, '127.0.0.1')
```