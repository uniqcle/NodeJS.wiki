```js
const fs = require('fs');
const path = require('path');
const student = require("./one.json"); 
const csv = require('csv-parser'); 

/**
 * Read Async
 */
fs.readFile('t1.txt', 'utf-8', (err, data) => {
	console.log(data);
});

/**
 * Read Sync
 */
const data = fs.readFileSync('t1.txt', 'utf-8');
console.log(data);

/**
 * Write File
 */
fs.writeFile('newFile.txt', 'goooooooooooooooooooooo', (err) => {
	if(err) console.log(err)
})

/**
 * Read directories
 */
fs.readdir("dir", (err, data) => {
  data.forEach((file) => {
    console.log(path.extname(file));
    console.log(fs.statSync("dir/" + file));
  });
});


/**
 * Write JSON
 */

const man = {
	name: 'Alex', 
	age: 25, 
	depart: 'Tech', 
	auto: 'BMW'
}

fs.writeFile('./one.json', JSON.stringify(man), err => {
	if (err) console.log(err)
})

/**
 * Read Json file. Достаточно подключить через require
 */
console.log(student); 


/**
 * Read CSV file
 * install csv-parser
 */
const results = [];

fs.createReadStream("./addresses.csv")
  .pipe(csv(','))
  .on("data", (data) => results.push(data))
  .on("end", () => {
    console.log(results);
    // [
    //   { NAME: 'Daffy Duck', AGE: '24' },
    //   { NAME: 'Bugs Bunny', AGE: '22' }
    // ]
  });


/**
 * Wreite CSV File csv-writer
 */
const createCsvWriter = require("csv-writer").createObjectCsvWriter;
const csvWriter = createCsvWriter({
  path: "write-csv.csv",
  header: [
    { id: "name", title: "NAME" },
    { id: "lang", title: "LANGUAGE" },
  ],
});

const records = [
  { name: "Bob", lang: "French, English" },
  { name: "Mary", lang: "English" },
];

csvWriter
  .writeRecords(records) // returns a promise
  .then(() => {
    console.log("...Done");
  });
```