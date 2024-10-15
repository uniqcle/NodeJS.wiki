### Подключение к БД

<details>
<summary> docker-compose.yml </summary> 

```
services:
  db:
   image: mysql:latest
   restart: always
   ports:
    - "3307:3306"
   environment:
    MYSQL_ROOT_PASSWORD: 1234
    MYSQL_DATABASE: node
    MYSQL_USER: uniqcle
    MYSQL_PASSWORD: 1234

  phpmyadmin:
   image: phpmyadmin/phpmyadmin:latest
   restart: always
   ports:
    - "8080:80"
   environment:
    PMA_HOST: db
    MYSQL_ROOT_PASSWORD: 1234
# https://habr.com/ru/articles/802671/
```

</details>

```js
// npm install mysql2
const mysql = require("mysql2");

//конфигурация пакета
const conn = mysql.createConnection({
  host: "127.0.0.1",
  user: "root",
  database: "node",
  password: "1234",
  port: "3307"
}); 

// проверка соединения с БД
conn.connect(err => {
	if (err) {
		console.log(err); 
		return err; 
	} else {
		console.log("database ok!");
	}

}); 

let query = "SELECT * FROM user";

conn.query(query, (err, result, fields) => {
	console.log(err); 
	console.log(result); 
	//console.log(fields); 
}); 

// Желательно закрыват но ассинхронно
// conn.end(() => {
// 	if (err) {
//     console.log(err);
//     return err;
//   } else {
//     console.log("database close!");
//   }
// }); 
```

```js
module.exports = {
  host: "127.0.0.1",
  user: "root",
  database: "node",
  password: "1234",
  port: "3307",
};
```

```js
const mysql = require('mysql2/promise'); 
const config = require('./config.js'); 

async function main() {
	const conn = await mysql.createConnection(config); 
	const [rows, fields] = await conn.execute('SELECT * FROM user'); 
	//console.log(rows);

	await conn.execute(`UPDATE user set name="Alex" WHERE ID=1`); 
	conn.end; 
	return rows; 
}

main(); 
```