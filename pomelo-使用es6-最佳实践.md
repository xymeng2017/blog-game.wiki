## 背景

使用es6+是趋势，并且使用es6+将极大提高代码的可读性/可维护性。但受限于v8和node对es6+支持还不完全，我们暂时只能被迫使用es5。当然，也可以使用es6+，但是需要通过babel或者typescript编译，其后果是代码运行出错时难以查找错误在哪一行、哪一个变量。产品上线后，快速修复错误的压力便倍增了。

个人不喜欢typescript这种不能落地的假静态语言。而babel有好几种用法（包括babel-loader、babel-node、babel-register），经过实践，发现下面这种是最好用的，可以告诉错误是由（编译前的）哪句话产生的。

截至2017年9月，es6+的常用语法中，只有ES modules（import/export）不支持了。通过各种渠道了解，包括邮件问v8搞ES modules的人，说已经随时可以用了。v8现在在开发6.2，node也已经使用v8 6.0了，估计也就再等半年吧，node就会原生支持了。但项目不能等，因此，在支持ES modules前，暂用babel，在支持ES modules后，无需修改任何代码，直接node原生执行，这样无疑是最好的。

## 使用的工具

### [babel-preset-env](https://github.com/babel/babel-preset-env) 

可以根据node版本进行build，说是支持node 8+，但是node 8.3新增的[Object扩展运算符](http://node.green/#ESNEXT-candidate--stage-3--object-rest-spread-properties)暂不支持。

## 代码出错显示

```js
/root/WebstormProjects/sweets/game-server/app.js:142
console.log(obj5.obj6);
            ^

ReferenceError: obj5 is not defined
    at Object.<anonymous> (/root/WebstormProjects/sweets/game-server/app.js:135:13)
    at Module._compile (module.js:573:30)
    at loader (/root/WebstormProjects/sweets/game-server/node_modules/babel-register/lib/node.js:144:5)
    at Object.require.extensions.(anonymous function) [as .js] (/root/WebstormProjects/sweets/game-server/node_modules/babel-register/lib/node.js:154:7)
    at Module.load (module.js:507:32)
    at tryModuleLoad (module.js:470:12)
    at Function.Module._load (module.js:462:3)
    at Module.require (module.js:517:17)
    at require (internal/module.js:11:18)
    at Object.<anonymous> (/root/WebstormProjects/sweets/game-server/index.js:11:1)
```