```js
// Read directories
fs.readdir("dir", (err, data) => {
  data.forEach((file) => {
    console.log(path.extname(file));
    console.log(fs.statSync("dir/" + file));
  });
});
```
