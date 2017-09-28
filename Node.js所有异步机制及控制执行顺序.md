## 背景

Node.js中有好几种异步API，比如EventEmitter、callback、Promise、setTimeout系列、process.nextTick等。当我们开发app的时候，会使用多种库，遇到多种异步方式，有时候很难组合起来。熟练掌握异步机制，才能正确控制执行顺序，避免出错。

### EventEmitter

EventEmitter最常用的场景是网络通信中，如stream、websocket、http等。emit()和on()是两个最常用的API。

### callback

callback是ES5中最常用的异步机制，会导致毁掉地狱，现在历史上很多优良的库依然使用这种或者兼容这种方式，导致文档和代码阅读困难。

### Promise

Promise是最有前景的异步机制，结合async/await能够构建良好的开发和阅读体验，很多有良心维护给力的库都支持这种方式。可惜时间太短，加上历史遗留，还是不可避免地大量接触callback。

### setTimeout系列

setTimeout系列主要有setTimeout、setInterval和setImmediate。

### process.nextTick

有的没良心的库内部用了这个，导致执行顺序并不是看上去那样。