## 背景

2017.09.12 node更新v8.5.0，该版本带来一项重要更新，即开始支持ES modules（以下简称ESM）。

[8.5更新内容](https://github.com/nodejs/node/blob/master/doc/changelogs/CHANGELOG_V8.md#8.5.0)

[8.5 ESM官方文档](https://nodejs.org/dist/latest-v8.x/docs/api/esm.html)

[ESM详解（by阮一峰）](http://es6.ruanyifeng.com/#docs/module)

[为什么采用.mjs](http://2ality.com/2017/05/es-module-specifiers.html)

## node环境中使用ESM

需在.mjs文件中使用，启动命令`node --experimental-modules app.mjs`

不再有`__dirname`, 当前目录一律为入口文件目录。