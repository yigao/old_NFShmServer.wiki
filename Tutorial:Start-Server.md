## 启动服务器有很多种方式，我们从最基本的讲起：
### 编译好服务器后，cd Install/Bin/Dynamic_Debug目录下，会看到:

![VAO268~R{3AB5_9U}E ~9GU](https://user-images.githubusercontent.com/5827943/175262371-305ff892-a4f5-47dc-880c-3dc3edddea47.png)
### 只有一个应用程序NFPluginLoader，其余都是需要加载的so文件, 这次只加载一个测试模块:./NFPluginLoader --Server=TestServer --ID=1.1.1.1 --Config=../../Config --Plugin=../../TcpPlugin --start:

![N%0R1DAJ)0(RXPP7FL1EIK7](https://user-images.githubusercontent.com/5827943/175263899-46d285e4-1d17-4642-b783-961f8642acc5.png)

### 启动参数解析：
* --Config用来查找配置文件存放的地方，excel编译后的bin文件，游戏需要的配置

![X@7 JD}BSXZI~DYT0B`7N3C](https://user-images.githubusercontent.com/5827943/175266004-ba9556dd-7f1e-4cfc-8f81-38baeaa62085.png)

* --Plugin用来查找游戏加载so配置，加载log配置的目录， --Plugin=../../TcpPlugin, 意味着服务器会加载../../TcpPlugin目录下得所有lua文件，其中Plugin.lua是服务器加载so的配置, LogConfig.lua是加载log文件的配置，其余GameServer.lua/WorldSever.lua,是单独服务器的配置。

![3M4L24U}@ 8ZAUUGQ~35QW9](https://user-images.githubusercontent.com/5827943/175267097-bfdbca98-f52a-40da-8629-2804a71dbeed.png)

* --Server意味着将在Plugin.lua的配置文件寻找对应的模块，--Server=TestServer服务器将找到TestServer的模块，并加载填写的plugin的so文件,如下面，服务器将加载NFKernelPlugin.so, NFTestModule.so两个so文件:

![JJ_{0_UV17AS5SV(WQ1`6CX](https://user-images.githubusercontent.com/5827943/175268200-767c4929-a2fb-4515-8f04-73e4d7b46036.png)

* --ID意味着给这个进程一个唯一的类似IP地址的ID，后面会讲到这个ID的作用

* --start，以及--restart,--reload都有启动服务器的命令:
1. --start启动服务器，--ID会给这个进程一个唯一的类似IP地址的ID，如果--start的时候已经有一个相同的ID进程在运行了，那么本次启动将失败, 你可以试一试
2. --restart重启服务器，--ID会给这个进程一个唯一的类似IP地址的ID， 如果--restart的时候已经有一个相同的ID进程在运行了, 那么本次启动将杀死原来的进程，并开一个新进程，重启服务器。这个命令用来不停服热更C++服务器
3. --reload给相同的ID进程发送信号，收到信号的进程将重新加载配置文件

