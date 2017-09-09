## 背景

一个手游服务器项目一般都是由多个工程（Project）组成，这些工程可能用到相同的代码，为了保持同步更新、只需维护一份，最好的方式就是独立出来制作为npm包（package），传入npm仓库中。公开包是免费的，私有包是$7/month不限量。

另一方面，由于兼容性需求，一般npm包都是转换为es5，ts编写的包最多配上一个d.ts文件，导致阅读包源码时无法良好阅读，体验很差。本人实践了如何制作及使用es6包。Demo在[这里](https://www.npmjs.com/package/ps-utils)，这是一个简单的将随机、验证、展示功能抽取出来制作为npm es6包的例子。

## 步骤

### 创建github工程

需要注意的是，取工程名字时，要先查看npm仓库中是否已经存在同名的包了，存在的话是无法发布的。

创建后，用webstorm下载到本地。将你想要做成npm包的源码文件复制到该工程中。保存工程时，以前push到github即可，现在同时要发布到npm。

### 发布到npm中

主要是熟悉npm相关命令的使用。

* **npm init**  初始化创建package.json
* **npm adduser** 登陆用户，如果用户不存在，会自动创建用户
* **npm publish** 发布包，如果包不存在，会自动创建包并发布成功
* **npm owner ls <package_name>** 查看包的拥有者

使用npm时，能感受到js语言无需定义之美。

## 使用

### 在web中使用

我使用的是vue框架，自然是需要webpack来build的，主要讲下webpack和babel的配置。

webpack配置中有一点特殊的就是：如果使用了UglifyJsPlugin插件，需使用1.0.0-beta.2版本，该版本支持es6，而默认安装的为0.4.6版本，可能导致build错误。我当时是箭头函数（=>）出错。

babel不用特殊配置。

### 在node环境中使用

暂时还没用。

### 未来使用

未来将不用babel。

在web中使用时，webpack将不用配置babel。

在node中可直接使用。