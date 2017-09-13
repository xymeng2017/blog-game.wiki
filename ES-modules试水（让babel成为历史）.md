## 背景

2017.09.12 node更新v8.5.0，该版本带来一项重要更新，即开始支持ES modules（以下简称ESM）。这篇文章的核心就是让babel成为历史。

[8.5更新内容](https://github.com/nodejs/node/blob/master/doc/changelogs/CHANGELOG_V8.md#8.5.0)

[8.5 ESM官方文档](https://nodejs.org/dist/latest-v8.x/docs/api/esm.html)

[ESM详解（by阮一峰）](http://es6.ruanyifeng.com/#docs/module)

[为什么采用.mjs](http://2ality.com/2017/05/es-module-specifiers.html)

## node环境中使用ESM

需注意如下几点：
* 需在.mjs文件中使用，启动命令`node --experimental-modules app.mjs`
* 不再有`__dirname`, 当前目录一律为入口文件目录。
* 只支持`export default`，不支持按名导出（Named Exports）
* 不支持`as`
* 模块中不能使用`require()`方法
* 可以引用json文件，例如`import mongodbConf from './config/mongodb.json';`

## browser环境中使用ESM

需注意如下几点：
* 入口文件为<script type="module" src="xxxx.js">或者<script type="module">import 'xxx'</script>
* 支持.js文件，无需使用.mjs

## npm库中使用ESM

## 拜拜，babel

至此，前端和后端均不再需要babel系列工具。感谢babel的过渡作用。