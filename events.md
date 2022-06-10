```js
const EventEmitter = require('events')
const emitter = new EventEmitter();

//Register a listener 
emitter.on('messageLogged', (arg) => {
    console.log('Listener called', arg)
})

//Raise an event
emitter.emit('messageLogged', { id: 1, url: 'http://' }) //making a noise, signalling

//Register once eventListener
const callback = (data, second) => {
    console.log('Вы прислали сообщение ' + data)
    console.log('Второй аргумент ' + second)
}

emitter.once('message', callback)

emitter.emit('message', 1, 2)
emitter.emit('message', 3, 4)

//Removing Listeners
emitter.removeAllListeners();
emitter.removeListener('message', callback)
```

### Extending EventEmitter

