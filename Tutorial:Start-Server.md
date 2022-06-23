## 启动服务器有很多种方式，我们从最基本的讲起：
### 编译好服务器后，cd Install/Bin/Dynamic_Debug目录下，会看到:

![VAO268~R{3AB5_9U}E ~9GU](https://user-images.githubusercontent.com/5827943/175262371-305ff892-a4f5-47dc-880c-3dc3edddea47.png)
### 只有一个应用程序NFPluginLoader，其余都是需要加载的so文件, 这次只加载一个测试模块:./NFPluginLoader --Server=TestServer --ID=1.1.1.1 --Config=../../Config --Plugin=../../TcpPlugin --start:

![N%0R1DAJ)0(RXPP7FL1EIK7](https://user-images.githubusercontent.com/5827943/175263899-46d285e4-1d17-4642-b783-961f8642acc5.png)

### 启动参数解析：
* --Config用来查找配置文件存放的地方，excel编译后的bin文件，游戏需要的配置

* 
