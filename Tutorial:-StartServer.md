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

### 服务器的启动分两种模式，AllServer模式和分布式启动模式
* AllServer模式
1. 在plugin.lua里有一个AllServer模式，本模式在服务器代码里特殊处理，他将一次性把整个分布式服务器全部启动到同一个主进程主线程里，但是服务器仍然是分布式的，服务器之间的通讯执行和分布式部署没有区别，仍然是通过tcp或bus通讯。主要是方面平时的开发工作：

![YL7}RX6Q YKY_67O4WEQQFP](https://user-images.githubusercontent.com/5827943/175272937-5d5634cd-e798-4a22-963e-32c9ac5fe887.png)

2. 启动命令：./NFPluginLoader --Server=AllServer --ID=1.1.1.1 --Config=../../Config --Plugin=../../TcpPlugin --start 注意:--Server一定要是AllServer, --ID随意, 更多的AllServer模式下情况，只能自己去看看代码了。

![7E 0NUKXLFG 8@9G4FI53VD](https://user-images.githubusercontent.com/5827943/175274079-bdb42e4e-3dc9-4e0b-b888-fdd1a06cd2ec.png)

* 分布式启动模式
1. 单独启动一个服务器进程，比如启动LoginServer:./NFPluginLoader --Server=LoginServer --ID=15.100.2.1 --Config=../../Config --Plugin=../../TcpPlugin --start, > --Server=LoginServer意味着将加载TcpPlugin里的Plugin.lua里的LoginServer模块:

![%53$LJV`$N8W33U 7@SUPJI](https://user-images.githubusercontent.com/5827943/175275373-40c8f496-d705-4769-a785-e29a2aa9fed9.png)

> --ID=15.100.2.1意味着将使用TcpPlugin里的LoginServer.lua里的ServerId为15.100.2.1的服务器配置：

![}PBU~E%RP2 JW(RDT60H810](https://user-images.githubusercontent.com/5827943/175275954-1c078d94-1a1d-4617-aa8c-2465415f1865.png)

> --Server,--ID, --Config, --Plugin任何一个配错，服务器都会启动失败，或启动了错误的服务器。

2. 为了分布式启动的方便，创建了若干脚本，比如CreateScripts.sh， 用来创建分布式启动脚本, 一般只修改红圈里的脚本代码即可:

![8PJTN OFIXI`EV290DVU935](https://user-images.githubusercontent.com/5827943/175276530-cc908dde-c847-4258-bfb6-35663ba0152e.png)

> 执行CreateScripts.sh脚本，将创建几个重要的脚本Start.sh, Stop.sh, ReStart.sh，Alllog.sh, Clear.sh， Start.sh将一次性启动分布式服务器，Stop.sh将关闭所有服务器，ReStart.sh将重启所有服务器，Alllog.sh查看当前所有服务器打印的最近日志, Clear.sh把刚刚生成的所有脚本全部删除。看看Start.sh的内容，其实就是一个个单独的服务器启动命令:

![UIU1T%0M9J)BBQN6@J QABW](https://user-images.githubusercontent.com/5827943/175277934-71d633a0-da3d-41cc-a7b6-2e1f5bcac3ea.png)

> CreateScripts.sh脚本 还讲根据类似do_work LoginServer 15.100.2.1 ../../Config ../../TcpPlugin命令，为每一个单独的服务器生成几个脚本，比如:
LoginServer_15.100.2.1_bin, LoginServer_15.100.2.1_log.sh, LoginServer_15.100.2.1_run.sh, 其中LoginServer_15.100.2.1_bin只是对NFPluginLoader的简单引用，LoginServer_15.100.2.1_log.sh用来单独输出这个服务器最近的日志，LoginServer_15.100.2.1_run.sh用来启动，停止，重启服务器，比如:LoginServer_15.100.2.1_run.sh start启动这个服务器, 更多详细只能自己试一试，然后看看里面的代码了:

![1 MJ7Y0NF KYW%Q~EJGEA%E](https://user-images.githubusercontent.com/5827943/175278820-c45e5535-d96b-4083-82a9-d6e302611968.png)
