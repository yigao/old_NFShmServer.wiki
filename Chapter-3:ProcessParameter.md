### ProcessParameter(argc, argv)：用来分析命令行传过来的参数，共有这些选项
		cmdParser.Add<std::string>("Server", 0, "Server Name", false, "AllServer");
		cmdParser.Add<std::string>("ID", 0, "Server ID", false, "1.1.1.1");
		cmdParser.Add<std::string>("Config", 0, "Config Path", false, "../../Config");
		cmdParser.Add<std::string>("Path", 0, "Config Path", false, "../../Config");
		cmdParser.Add<std::string>("Plugin", 0, "Config Path", false, "../../Plugin");
		cmdParser.Add<std::string>("LogPath", 0, "Log Path", false, "logs");
		cmdParser.Add<std::string>("LuaScript", 0, "Lua Script Path", false, "../ScriptModule");
		cmdParser.Add("XButton", 'x', "Close the 'X' button, only on windows");
		cmdParser.Add("Daemon", 'd', "Run it as daemon mode, only on linux");
		cmdParser.Add("Stop", 0, "Stop the run server, only on linux");
		cmdParser.Add("Reload", 0, "Reload the run server, only on linux");
		cmdParser.Add("Quit", 0, "Quit the run server, only on linux");
		cmdParser.Add("Restart", 0, "close the run server, restart new proc, only on linux");
		cmdParser.Add("Start", 0, "Start the run server, only on linux");
		cmdParser.Add("Init", 0, "change shm mode to init, only on linux");
		cmdParser.Add("Kill", 0, "kill the run server, only on linux");
                cmdParser.Add<std::string>("Param", 0, "Temp Param, You love to use it", false, "Param");
* --Server=(NFProxyServer,NFGameServer...) 选择执行哪个服务器，若--Server=AllServer意味着将多个分布式服务器，放置在同一个进程的同一个线程里执行
* --ID 给这个进程一个类似网络IP地址(12.32.44.11)的唯一ID，在分布式服务器系统里，只需要知道一个服务器的ID，就可以实现相互通讯。
* --Config/--Path 进程要加载的配置文件的目录地址
* --Plugin 表示进程要加载的lua配置目录,主要有三种lua配置要加载:
    1. plugin.lua 加载程序需要的so文件
    2. LogConfig.lua 日志模块的配置
    3. 类似GameServer.lua,ProxyServer.lua...， 需要加载的服务器的配置
* --LuaScript NFLuaScrptPlugin加载lua脚本程序的目录
* --XButton/-x 只在windows系统上可用，--XButton表示服务器启动后的win窗口没有x关闭按钮
* --Daemon/-d 只在linux系统上可用, 表示进程将以守护进程的方式运行
* --Stop 表示关闭唯一ID等于--ID那个正在运行的服务器, 将走服务器的正规退出流程
* --Reload 表示唯一ID等于--ID那个正在运行的服务器将重新加载配置
* --Restart 杀掉唯一ID等于--ID那个正在运行的服务器, 这个杀掉进程相当于--kill， 他没有走正规的服务器关闭流程，而是直接杀掉服务器， 然后重启一个新的--ID的进程， 相当于先执行--kill，然后执行--Start。 主要用于C++的热更
* --Start 开启一个进程，如果存在一个唯一ID等于--ID的服务器正在运行，那么启动将失败
* --Kill 杀掉唯一ID等于--ID那个正在运行的服务器， 他与Stop的区别在于，Stop会走停服流程, --kill直接杀掉进程。