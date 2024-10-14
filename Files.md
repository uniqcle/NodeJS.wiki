```js
const fs = require('fs');
const path = require('path');

// Read Async
fs.readFile('t1.txt', 'utf-8', (err, data) => {
	console.log(data);
});


// Read Sync
const data = fs.readFileSync('t1.txt', 'utf-8');
console.log(data);

// Write File
fs.writeFile('newFile.txt', 'goooooooooooooooooooooo', (err) => {
	if(err) console.log(err)
})
```