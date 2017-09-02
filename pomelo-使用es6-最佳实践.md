## 背景

使用es6+是趋势，并且使用es6+将极大提高代码的可读性/可维护性。但受限于v8和node对es6+支持还不完全，我们暂时只能被迫使用es5。当然，也可以使用es6+，但是需要通过babel或者typescript

编译，其后果是代码运行出错时难以查找错误在哪一行、哪一个变量。产品上线后，快速修复错误的压力便倍增了。

个人不喜欢typescript这种不落地的假静态语言。而babel有好几种用法（包括babel-loader、babel-node、babel-register），经过实践，发现下面这种是最好用的，可以告诉错误在哪一行、哪一个

变量。

## 使用的工具

### [babel-preset-env](https://github.com/babel/babel-preset-env) 

可以根据node版本进行build，说是支持node 8+，但是node 8.3新增的[Object扩展运算符](http://node.green/#ESNEXT-candidate--stage-3--object-rest-spread-properties)暂不支持。