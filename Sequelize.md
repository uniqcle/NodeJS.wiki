> Описываем модель ```db/Car.js```

```js
const Sequelize = require("sequelize");

// созданная модель
module.exports = function (sequelize) {
  return sequelize.define(
    "Car",
    {
      id: {
        type: Sequelize.INTEGER,
        autoIncrement: true,
        primaryKey: true,
        allowNull: false,
      },
      vin: {
        type: Sequelize.STRING(30),
        allowNull: false,
      },
      mark: {
        type: Sequelize.STRING(30),
        allowNull: false,
      },
      model: {
        type: Sequelize.STRING(30),
        allowNull: false,
      },
      year: {
        type: Sequelize.INTEGER,
        allowNull: false,
      },
      cost: {
        type: Sequelize.INTEGER.UNSIGNED,
        allowNull: false,
      },
      color: {
        type: Sequelize.STRING(30),
        allowNull: false,
      },
      miles: {
        type: Sequelize.INTEGER.UNSIGNED,
        allowNull: true,
      },
    },
    {
      timestamps: false,
      tableName: "cars",
    }
  );
};
```

> Формируем подключение к БД ```db/index.js```

```js
const Sequelize = require("sequelize");

// подключение sequelize к БД
const sequelize = new Sequelize("node", "root", "1234", {
	dialect: "mysql", 
	host: '127.0.0.1', 
	port: 3307, 
	logging: false
}); 

// импортируем модель Cars и передаем подключение sequelize 
const Cars = require('./Car')(sequelize)

module.exports = {
	sequelize: sequelize, 
	cars: Cars
}
```

> реализация

```js
const Sequelize = require("sequelize");

const db = require('./db'); 
const Cars = db.cars; 

/*
// синхронная ф-ия
function getCars() {
	
	Cars.findAll()
		.then(res => {
			// массивоподоный объект
			//console.log(res)
			
			res.forEach(item => {
				console.log(item.vin)
			})
		})
}

getCars(); 
*/

/// findAll()
// ассинхронная ф-ия
async function getAllCars() {
	const result = await Cars.findAll(); 
	console.log(result[3].vin)
}

getAllCars(); 

// select * from cars where model = S7
async function getAllCarsS7() {
	// если получаем все модели
	let result = await Cars.findAll({
		where: { model: 'S7' }
	}); 

	console.log(result); 
}

getAllCarsS7(); 

// findOne()
async function getOneCarS7() {
		let result = await Cars.findOne({
			where: { model: "S7" },
			attributes: ['model', 'year', 'cost']
    });

    console.log(result); 
}

getOneCarS7();
```
