## 架构设计思想

#### strangeIoC框架的信号使用

* 一个信号用于操作一个组件的变化，而不是处理一个用户动作。
* 一个信号通常只被一个组件接收，被多个动作发射。而不是被一个动作发射，多个组件接收。

例如：买一个东西后会执行6，7个信号（更新货币，更新商品显示等），而不是一个“购买成功”信号。

#### 数据初始化

建立专门设置数据的函数SetDataBeforeXXX，用来弥补通过Instantiate()函数，或者通过SetActive()函数调用时无法传入数据的情况。

对于一次性组件，通过Instantiate()函数调用，执行顺序为:
```
Awake()
OnEnable()
SetDataBeforeStart()
Start()
```

对于初始隐藏的组件，通过SetActive()函数调用，执行顺序为: 
```
Awake() 

SetDataBeforeOnEnable() 
OnEnable() 
Start() 
...
OnDisable() 
...
SetDataBeforeOnEnable() 
OnEnable() 
...
OnDisable() 
...
SetDataBeforeOnEnable() 
OnEnable()
```

#### 数据与显示分离

数据只有一份，可用静态或单例实现。界面获取数据时，通过查询数据的指定属性。若数据为Array、List、Dictionary，界面中只保存数据的索引。

#### 页面跳转

由子页面到父页面逐级设置跳转。

例如，游戏结果页面跳转到大厅页面的组队子页面时，先设置大厅页面跳转到其组队子页面，再设置跳转到大厅页面。

#### 指示器

参考(但不完全认同)Werewolf Studio的作品。

指示器的实现原理是利用Unity的Projecter组件。

指示器(Indicator)类型：

* **范围指示器(Range Indicator)** 位于角色四周，代表边界
* **状态指示器(Status Indicator)** 位于角色下方
* **符咒指示器(Spell Indicator)** 从角色下方到边界

符咒指示器(Spell Indicator)类型：

* **点指示器（Point Indicator）** 指定某个目标，参数（点）
* **线指示器（Line Indicator）** 指定某个方向，有宽度，参数（方向、宽度）
* **圆形指示器（Circle Indicator）** 指定某个圆形范围，参数（中心点，半径）
* **扇形指示器（Fan Indicator）** 指定某个方向范围，参数（方向、角度）

#### 坐标系

游戏有3种坐标系。

在基于unity左手坐标系的基础上，moba游戏的坐标系可分为:

* **操作坐标系** xy平面，unity中用Vector2表示点，单位是像素
* **逻辑坐标系** xz平面，unity中用TSVector2表示点，单位是米
* **显示坐标系** xyz坐标系，unity中用Vector3表示点，单位是米

因此设计了点在不同坐标系下快捷的转换函数。

#### 网络帧与物理帧

网络帧 是指一次网络数据推送

物理帧 是指物理引擎中的一步

网络帧间隔为40ms，物理帧间隔为20ms。顺序为：网络帧->物理帧->物理帧->网络帧->物理帧->物理帧...如此循环。

初始时默认所有物体静止。因此可快速跳过空网络帧及对应的物理帧。

#### 角色状态

* 空闲&移动
* 转身去攻击 转身到攻击方向的正负11度（dota数据）内，其目的是为了效果逼真。
* 攻击前摇 攻击的抬手动作，其目的是为了效果逼真。
* 攻击中 需要持续施法的攻击动作具有，如冲撞，闪烁。
* 攻击后摇 攻击完成后的收手动作，其目的是为了效果逼真。
* 被攻击中 受到持续攻击的技能具有，如缠绕。
* 被攻击后 击退一段距离。
* 死亡
* 胜利
* 失败

#### 语义命名

* **相对位置和绝对位置** 沿用unity的localPositon与position
* **方向与旋转** 主要有两个单词：rotation和direction，类型是Quatertion的命名rotation，类型是Vector的命名direction。 