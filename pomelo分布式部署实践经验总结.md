## 背景

按照[Pomelo的分布式部署方法](https://github.com/NetEase/pomelo/wiki/Pomelo%E7%9A%84%E5%88%86%E5%B8%83%E5%BC%8F%E9%83%A8%E7%BD%B2%E6%96%B9%E6%B3%95)发现有问题，经过研究解决了问题，在此记录一下。

## 主要问题

### ssh免密远程执行命令

按照官方教程讲述的方法并不能免密远程执行命令，应该在master上生成公私钥，copy到其它server上即可，只需要两条命令：
```
ssh-keygen
ssh-copy-id -i ~/.ssh/id_rsa.pub <host>
```

可以使用`ssh <host> ifconfig`测试是否免密。

### ssh远程执行命令时的环境变量

当执行pomelo start时（底层是通过ssh远程执行命令），发现js脚本中输出process.env.NODE_ENV是undefined，原理不是非常清楚，所有主机均已设置NODE_ENV=production。这就要求我们必须通过app.loadConfig()来读取配置，自动选择环境，而不能通过process.env.NODE_ENV。

### development和production的区别

pomelo在development中可以通过ctrl+c结束所有进程，而在production不可以，因为production中进程被detach，执行ctrl+c只能结束master进程，可以用pomelo kill --force