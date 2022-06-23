### 服务器依赖库都在thirkparty，如果你使用的centos7，那么你不需要编译依赖库，都已经编译好， 执行安装下列命令即可编译:

* sudo apt-get install g++
* sudo apt-get install cmake
* sudo apt-get install automake
* sudo apt-get install zip unzip

## 支持的编译器

* GCC >= 7 (**Tested in Centos 7**)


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


#### 导入数据库，请在Install/Sql下得文件移动到有数据库的服务器机子上，并修改rebuild_db.sh, 修改数据库账号，密码: 
![TEQJ)3I~Y)DJ}MPB}RHTSQ](https://user-images.githubusercontent.com/5827943/175254538-fe471f8f-bfaf-4473-993a-066a42f0a9c3.png)

* 然后执行rebuild_db.sh
