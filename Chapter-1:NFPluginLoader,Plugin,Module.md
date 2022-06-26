# 整个服务器最主要的进程文件就是NFPluginLoader，以及各种各样的so文件，NFPluginLoader通过so文件的加载，实现NFCPluginManager引擎管理类对plugin类，module类的管理，查询。服务器最重要的三个类分别是:NFCPluginManager, NFIPlugin, NFIModule:
## NFCPluginManager通过对类NFIPlugin,NFIModule的管理，来实现对整个服务器调度。
1. NFCPluginManager存有所有的NFIPlugin,NFIModule的指针， 通过FindModule<NFIModule>()函数随时查找NFIModule实例，实现对全局业务的调度,比如:
   FindModule<NFILogModule>()->InitLogSystem()
   FindModule<NFIConfigModule>()->LoadConfig()
2. NFCPluginManager的Begin函数负责服务器启动，End函数负责正规退出服务器，Execute负责服务器死循环执行，并通过每一次运行的时间控制，来实现服务器的帧频

## NFIPlugin负责对一个编译成so文件的库进行组织， 每一个so文件都必须有一个类继承NFIPlugin

## NFIModule是业务类的基础抽象，要想实现具体业务，就必须定义一个或几个类来继承NFIModule， 并注册到NFIPlugin类的实例中，来挂钩上NFCPluginManager系统


# NFPluginLoader的启动流程，NFPluginLoader.cpp有一个main函数:

	`ProcessParameter(argc, argv);`

	`NFCPluginManager::GetSingletonPtr()->Begin();`

	`bool bExitApp = false;`
	`while (!bExitApp)`
	`{`
		`while (true)`
		`{`
			`if (bExitApp)`
			`{`
				`break;`
			`}`

			`NFCPluginManager::GetSingletonPtr()->Execute();`

			`bExitApp = NFCPluginManager::GetSingletonPtr()->GetExitApp();`
		`}`
	`}`

	`NFCPluginManager::GetSingletonPtr()->End();`

	`return 0;`
## 函数ProcessParameter(argc, argv)：用来分析命令行传过来的参数，具体请看：https://github.com/yigao/NFShmServer/wiki/Chapter-10:ProcessParameter

## NFCPluginManager::GetSingletonPtr()->Begin() 负责服务器的启动,NFCPluginManager是服务器的加载程序NFPluginLoader只主要的类，负责对在so文件里的plugin进行加载，
最终时间对plugin里的负责逻辑信息的module的加载，管理，查询, 下面是Begin函数的内容，也是服务器的启动流程:

    `LoadAllPlugin();`

    加载所有引擎后，Awake前，完成对一些特殊类的初始化。 先调用NFIPlugin里的AfterLoadAllPlugin，然后调用NFIPlugin里的NFIModule的AfterLoadAllPlugin
    `AfterLoadAllPlugin();`

    Awake，先调用NFIPlugin里的Awake，然后调用NFIPlugin里的NFIModule的Awake
    `Awake();`

    Init，先调用NFIPlugin里的Init，然后调用NFIPlugin里的NFIModule的Init
    `Init();`

    CheckConfig，先调用NFIPlugin里的CheckConfig，然后调用NFIPlugin里的NFIModule的CheckConfig
    `CheckConfig();`

    ReadyExecute，先调用NFIPlugin里的ReadyExecute，然后调用NFIPlugin里的NFIModule的ReadyExecute
    `ReadyExecute();`


### LoadAllPlugin()函数负责加载so文件，plugin/module类。实现对module模块的管理，查询:
 * LoadAllPlugin()函数首先执行LoadKernelPlugin()函数， 加载kernelplugin, 这个引擎负责整个服务器基础服务，所以第一个加载， LoadKernelPlugin()函数内容:

  1. 首先加载日志系统，方便日志输出，由于还没有加载日志的配置，这个时候只能输出NF_LOG_SYSTEMLOG系统日志，别的引擎日志不能输出
     ((NFIPluginManager*)this)->FindModule<NFILogModule>()->InitLogSystem();

  2. 加载服务器配置，包过加载plugin.lua系统引擎so文件配置，LogConfig.lua日志系统配置，具体的服务器类似GameServer.lua的配置
     ((NFIPluginManager*)this)->FindModule<NFIConfigModule>()->LoadConfig();

  3. 根据加载的日志系统的配置，完成日志系统的初始化
     ((NFIPluginManager*)this)->FindModule<NFILogModule>()->SetDefaultLogConfig();

  4. 根据服务器配置，初始化系统的actor多线程系统，配置线程数量
     NFServerConfig* pConfig = NFConfigMgr::Instance()->GetAppConfig(NF_ST_NONE);
     NF_ASSERT(pConfig);
     ((NFIPluginManager*)this)->FindModule<NFITaskModule>()->InitActorThread(pConfig->mWorkThreadNum);
    
 * 加载完kernelplugin后根据plugin.lua里的引擎配置, 通过函数LoadPluginLibrary(*it)加载所有其他so文件，导入他们的plugin/module到NFCPluginManager引擎管理类中
###  AfterLoadAllPlugin，加载所有引擎后，业务Awake前，完成对一些特殊类的初始化。 一般普通业务都不会用到这个类。目前只有共享内存NFCSharedMemModule的初始化用到了这个：
     ![Y{_49)4$7@WH7)T@K_)GPUA](https://user-images.githubusercontent.com/5827943/175778477-441a844b-6706-4479-83b0-fdf457636b1a.png)
     详情参考共享内存的初始化:https://github.com/yigao/NFShmServer/wiki/Chapter-9:Shm-Init
### Awake(),Init(),CheckConfig(),ReadyExecute() 均是在服务器进入循环前，对服务器的业务初始化检查。均是先调用NFIPlugin里的函数，然后调用NFIPlugin里的NFIModule的函 
    数。执行循序Awake()->Init()->CheckConfig()->ReadyExecute()。 Awake主要用来注册业务协议对应的实现函数，Init,CheckConfig,ReadyExecute等功能需要程序员自定义，
    根据需要来
## NFCPluginManager::GetSingletonPtr()->Execute() 服务器将死循环执行该函数， 负责服务器的主逻辑
## NFCPluginManager::GetSingletonPtr()->End() 负责服务器的正常退出
