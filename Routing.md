### simple routing

```js
const http = require('http'); 
const url = require('url'); 

http.createServer((req, res) => {
	let urlParts = url.parse(req.url); 
	//console.log(urlParts)
	
	if (req.method == 'GET') {
		switch (urlParts.pathname) {
			case "/":
				homepage(req, res);
				break;
			case "/about":
				about(req, res);
				break;
			
			default:
				page404(req, res);
				break;
		}
			
	} else if (req.method == 'POST') {
		
	  switch (urlParts.pathname) {
		case "/about":
			aboutPost(req, res);
		break;

		default:
			page404(req, res);
		break;
	  }
 
	} else {
		page404(req, res);
	}

}).listen(3000); 

console.log('server is running localhost:3000'); 

function homepage(req, res) {
	res.end("homepage"); 
}

function about(req, res) {
  res.end("about");
}

function page404(req, res) {
  res.end("404");
}

function aboutPost(req, res) {
  res.end("about post");
}
```
