```js
const EventEmitter = require('events')
const emitter = new EventEmitter();

//Register a listener 
emitter.on('messageLogged', (arg) => {
    console.log('Listener called', arg)
})

//Raise an event
emitter.emit('messageLogged', { id: 1, url: 'http://' }) //making a noise, signalling
```

```js
const Emitter = require('events')

const emitter = new Emitter();

emitter.on('message', (data, second, third) => {
    console.log('Вы прислали сообщение ' + data)
    console.log('Второй аргумент ' + second)
})

const callback = (data, second, third) => {
    console.log('Вы прислали сообщение ' + data)
    console.log('Второй аргумент ' + second)
}

emitter.once('message', callback)

emitter.emit('message')
emitter.emit('message')
emitter.emit('message')
emitter.emit('message')
emitter.emit('message')
emitter.emit('message')

emitter.removeAllListeners();
emitter.removeListener('message', callback)

const MESSAGE = process.env.message || 'dsf';

if (MESSAGE) {
    emitter.emit('message', MESSAGE, 123)
} else {
    emitter.emit('message', 'Вы не указали сообщение')
}
```