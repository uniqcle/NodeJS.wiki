```js
const os = require('os')
const cluster = require('cluster')


os.platform()
os.arch()              //архитектура процессора
os.cpus()             //массив с данными ядра процессора
os.cpus().length      //кол-во ядер


//cluster чтобы однопоточному nodejs приложению использовать все возможности многоядерных систем.
if (cluster.isMaster) { //если процесс главный
    for (let i = 0; i < os.cpus().length - 1; i++) {
        cluster.fork() //если процесс главный, запускаем дочерние процессы для каждого ядра. 
    }
} else {
    console.log(`Воркер с pid=${process.pid} запущен`)

    setInterval(() => {
        console.log(`Воркер с pid=${process.pid} еще работает`)
    }, 5000);
}
```