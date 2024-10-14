```js
const http = require('http'); 
const url = require('url'); 
const { parse } = require('querystring'); 

// Get
http.createServer((req, res) => {
	//console.log('server work');

	if (req.method == 'GET') {

		let urlReq = url.parse(req.url, true);
		console.log(urlReq.query.test);
		res.end("goo");

	} else if (req.method == 'POST') {
		
		let body = ''; 
		req.on('data', chunk => {
			body += chunk.toString(); 
		}); 

		req.on('end', () => {
			console.log(body); 
			let params = parse(body); 
			
			console.log(params)
			console.log(params.aaa); 
			res.end('ok')
		})
		

	} else {}

}).listen(3000);
```