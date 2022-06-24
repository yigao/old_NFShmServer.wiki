## 服务器依赖库都在thirkparty
### 如果你使用的centos7，那么你不需要编译依赖库，都已经编译好， 执行安装下列命令即可编译:

* sudo apt-get install g++
* sudo apt-get install cmake
* sudo apt-get install automake
* sudo apt-get install zip unzip

### 如果是windows, 只在win10测试过，安装好vs2017后， 打开工程，直接编译即可，第三库都编译好了。

## 支持的编译器

* GCC >= 7 (**Tested in Centos 7**)
* vs >= 2017 (**Tested in win 10**)

## 编译和安装

### linux用户(UBUNTU, CENTOS) ---- 请使用超级管理员账号 administrator(or sudo) 执行如下命令:
1. Git pull all source
2. Run **build_dynamic_debug.sh** to build Debug of NFShmServer
3. Run **build_dynamic_release.sh** to build Release of NFShmServer
4. Run the server， 分几种情况执行:
    - 根据使用master服务器来做分布式还是使用zookpeer，需要先配置好zookpeer，分几种种执行方式：
    -  如果你想把所有的分布式进程放到一个进程一个线程里执行的话，只要是方便调试:
    -    内网使用TCP通信,master服务器来做分布式:./NFPluginLoader --Server=AllServer --ID=1.1.1.1 --Config=../../Config --Plugin=../../TcpPlugin --restart
    -    内网使用Bus通信,master服务器来做分布式:./NFPluginLoader --Server=AllServer --ID=1.1.1.1 --Config=../../Config --Plugin=../../BusPlugin --restart
    -    内网使用TCP通信,zookpeer服务器来做分布式:./NFPluginLoader --Server=AllServer --ID=1.1.1.1 --Config=../../Config --Plugin=../../TcpPlugin_Zookpeer --restart
    -    内网使用Bus通信,zookpeer服务器来做分布式:./NFPluginLoader --Server=AllServer --ID=1.1.1.1 --Config=../../Config --Plugin=../../BusPlugin_Zookpeer --restart
    - 如果你想分布式执行:
    -    内网使用TCP通信,master服务器来做分布式:执行脚本CreateScript.sh或CreateScript_TcpPlugin.sh，会生成Start.sh,Stop.sh,ReStart.sh,Alllog.sh等脚本，执行Start.sh，会一个一个启动服务器，执行Alllog.sh可以查看所有服务器的日志。
    -    内网使用Bus通信,master服务器来做分布式:执行脚本CreateScript_BusPlugin.sh，会生成Start.sh,Stop.sh,ReStart.sh,Alllog.sh等脚本，执行Start.sh，会一个一个启动服务器，执行Alllog.sh可以查看所有服务器的日志。
    -    内网使用TCP通信,zookpeer服务器来做分布式:执行脚本CreateScript_TcpPlugin_Zookpeer.sh，会生成Start.sh,Stop.sh,ReStart.sh,Alllog.sh等脚本，执行Start.sh，会一个一个启动服务器，执行Alllog.sh可以查看所有服务器的日志。
    -    内网使用Bus通信,zookpeer服务器来做分布式:执行脚本CreateScript_BusPlugin_Zookpeer.sh，会生成Start.sh,Stop.sh,ReStart.sh,Alllog.sh等脚本，执行Start.sh，会一个一个启动服务器，执行Alllog.sh可以查看所有服务器的日志。

### windows用户(win10) ---- 请使用超级管理员账号 administrator执行如下命令:
1.拉去代码，安装vs2017
2.使用vs2017打开工程，直接编译
3.在vs2017上，直接按F5，将以参数--Server=AllServer --ID=1.1.1.1 --Config=../../Config --Plugin=../../TcpPlugin执行服务器，修改参数如下图：

![U4GQG7ZAXQU5H 6 BTDYY2B](https://user-images.githubusercontent.com/5827943/175560568-ca4deee3-8a13-4e19-ab6f-268d8fb0f896.png)

当然你也可以，执行Install/Bin/Debug/rund_allserver.bat命令，来运行服务器。

4.在windows上使用的静态编译，会有所有的plugin编译到NFPluginLoader.exe文件里，而不是编译一个个dll文件。windows上更多的是方面写代码。

5.在windows上--Plugin只能使用TcpPlugin,BusPlugin,目前不支持zk, 只能是使用master服务器作为命名服务器。且由于权限问题，在windows上共享内存不能停服后还保存，
相关共享内存的功能最好还是到linux上测试

