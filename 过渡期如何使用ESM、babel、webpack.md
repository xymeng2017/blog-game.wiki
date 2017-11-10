## 背景

2017.11 这几个月，chrome浏览器支持ESM模块，node也提供了ESM相关用法。如今ESM并不成熟，pm2不支持.mjs，这让ESM在node端无法在生产环境中使用。

## 服务端

服务端依然需要使用require。不再使用import/export，不使用.mjs文件。

## 浏览器客户端

对于浏览器客户端，需要webpack，使用import/export，因为chrome原生支持，不加babel。

## node客户端

对于node客户端，不使用import/export，需要webpack及uglifyjs-webpack-plugin插件，不需要babel。

## lib

不使用import/export，使用module.exports

## 总结

babel不再需要，再见babel。