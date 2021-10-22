<details>
<summary> First Web Server </summary>

```app.js```

```js
const http = require('http')
const fs = require('fs')
const port = 3000 //8080 и 8000

const server = http.createServer(function(req, res){
    res.writeHead(200, {'Content-Type':'text/html'})
    
    fs.readFile('index.html', function(error, data){
        if(error){
            res.writeHead(404)
            res.write('Error: File Not Fount')
        } else {
            res.write(data)
        }
        res.end()
    })
    //res.write('Hello, world')
    //res.end()
}); 

// listening server
server.listen(port, function(error){
    if(error){
        console.log('Something went wront', error)
    } else {
        console.log('Server is listening port ' + port)
    }
})
```

</details>


<details>
<summary> Weather App</summary>

```index.js```
```js
 const express = require('express');
 const bodyParser = require('body-parser'); 
 const app = express(); 
 const weatherRequest = require('./requests/weather-request.js')
 
 app.set('view engine', 'ejs'); 
 app.use(express.static('public')); 
 app.use(bodyParser.urlencoded({extended: true})); 

 // openweathermap.org api key
 // c1c5bc1a0010aac72ab8915f3f423ed3

 app.get('/', (req, res)=>{
    res.render('index', {weather: null, error: null}); 
 }); 

 app.post('/', async (req, res)=> {
    const {city} = req.body; 
    
    const {weather, error} = await weatherRequest(city); 
     res.render('index', {weather, error}); 
 }); 

 app.listen(3000, () => {
    console.log('Server has started on port 3000...'); 
 });
```
```requests/weather-request.js```
```js
const requestPromise = require('request-promise'); 
module.exports = async function(city = ''){
    if(!city){
        throw new Error('Имя города не может быть пустым');
    }
    const KEY = 'c1c5bc1a0010aac72ab8915f3f423ed3'
    const uri = "http://api.openweathermap.org/data/2.5/weather?q={$city}&appid=c1c5bc1a0010aac72ab8915f3f423ed3"
    const options = {
        uri, // uri:uri
        qs: {
            appid : KEY, 
            q: city, 
            units: 'imperial'
        }, 
        json: true
    }


    try{
        const data = await requestPromise(options)
        const celsius = (data.main.temp - 32)* 5/9
         
        return {
            weather: `${data.name}: ${celsius.toFixed(0)}`, 
            error: null
        }
    } catch(error){
       // console.log(error)
        return{
            weather: null, 
            error: error.error.message
        }
    }
    
}
```
```views/index.ejs```
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>NodeJS APP</title>
    <link rel="stylesheet" href="/css/styles.css">
</head>
<body>
    <div class="app">
        <div class="app__header">
            <% if (weather) { %>
                <h1><%=weather%></h1>
            <% } %>
            <% if (error) { %>
                <p class="error"><%=error%></p>
            <% } %>
        </div>
        <form action="/" method = "POST" class = "app__content">
            <div class="input">
                <label for="city">Город</label>
                <input type="text" id = "city" placeholder = "Search city" name = "city">
                <button type = "submit" class = "btn">Показать погоду</button>
            </div>
        </form>
    </div>
</body>
</html>
```

</details>