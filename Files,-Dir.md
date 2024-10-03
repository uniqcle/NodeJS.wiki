```js
const fs = require('fs'); 
const path = require('path'); 

fs.readFile('t1.txt', 'utf-8', (err, data) => {
	console.log(data); 
}); 

const data = fs.readFileSync('t1.txt', 'utf-8'); 
console.log(data); 


fs.writeFile('newFile.txt', 'goooooooooooooooooooooo', (err) => {
	if(err) console.log(err)
})


fs.readdir("dir", (err, data) => {
  data.forEach((file) => {
    console.log(path.extname(file));
    console.log(fs.statSync("dir/" + file));
  });
}); 
```