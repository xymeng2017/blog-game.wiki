## 背景

2017.09.12 node更新v8.5.0，该版本带来一项重要更新，即开始支持ES modules（以下简称ESM）。这篇文章的核心就是让babel成为历史。

[8.5更新内容](https://github.com/nodejs/node/blob/master/doc/changelogs/CHANGELOG_V8.md#8.5.0)

[8.5 ESM官方文档](https://nodejs.org/dist/latest-v8.x/docs/api/esm.html)

[ESM详解（by阮一峰）](http://es6.ruanyifeng.com/#docs/module)

[为什么采用.mjs](http://2ality.com/2017/05/es-module-specifiers.html)

## node环境中使用ESM的注意事项

### 入口及文件要求

* 需在`.mjs`文件中使用，`.js`文件中不得出现`import`/`export`，启动命令`node --experimental-modules app.mjs`
* `./`和`../`路径不能省略，`.mjs`后缀名不能省略

### 语法限制

* 只支持`export default`，暂不支持按名导出（Named Exports）
* 不支持`as`
* 可以引用json文件，例如`import mongodbConf from './config/mongodb.json';`

但是根据[node的计划](https://github.com/nodejs/node-eps/blob/4217dca299d89c8c18ac44c878b5fe9581974ef3/002-es6-modules.md)，ECMAScript标准中的ESM语法最终应该都会支持，这里能感受到浏览器（v8 6.1）比node（v8 6.0）支持的ESM语法要全面多了，预测当node的v8版本升级到6.1以后，会更加全面地支持ESM语法。

### 全局变量的变化

原来的文件实际是一个闭包`(function (exports, require, module, __filename, __dirname) { // 源码 })(...)`，而模块不是，这也意味着`exports`, `require`, `module`, `__filename`, `__dirname`这5个变量在模块中均不存在。即模块中不能使用`require()`方法，不能使用`__dirname`, 当前目录一律为入口文件目录。

## browser环境中使用ESM的注意事项

### 入口及文件要求

* 入口文件为<script type="module" src="xxxx.js">或者<script type="module">import 'xxx'</script>
* 支持.js文件，无需使用.mjs

## npm库中使用ESM的注意事项

据权威人士讲，node_modules中可以随意使用ESM或CommonJS，自己还没有测试。
```
Referring to ES modules in node_modules:
Node.js: omit the filename extension. The the specifier works regardless of whether a module is ESM or CJS.
```

## babel，再见！

至此，前端和后端均不再需要babel系列工具。感谢babel的过渡作用。