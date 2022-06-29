# NFKernelPlugin作为一个使用服务器必须加载启动的类，提供了服务器大部分基础服务。这里使用NFCTestModule写部分代码，来介绍NFKernelPlugin
       class NFCTestModule : public NFIModule
       {
       public:
           explicit NFCTestModule(NFIPluginManager* p);
           virtual ~NFCTestModule();
           virtual bool Awake() override;
           virtual bool Init() override;
	   virtual bool Execute() override;
           virtual bool BeforeShut() override;
           virtual bool Shut() override;
       };

       NFCTestModule::NFCTestModule(NFIPluginManager* p):NFIModule(p)
       {
       }

       NFCTestModule::~NFCTestModule()
       {
       }

       bool NFCTestModule::Awake()
       {
           return true;
       }

       bool NFCTestModule::Init()
       {
          return true;
       }

       bool NFCTestModule::Execute()
       {
           return true;
       }

       bool NFCTestModule::BeforeShut()
       {
          return true;
       }

       bool NFCTestModule::Shut()
       {
          return true;
       }

## NFCLogModule模块
   作为服务器的日志系统，里面封装spdlog日志，并且在服务器加载完NFKernelPlugin.so文件，就立马完成了初始化，可以在所有module在构建函数，awake函数里面直接打印日志, 直接使用方法, 在NFCTestModule加入函数testLog, 放在Awake里执行:

       bool NFCTestModule::Awake()
       {
          testLog();
          return true;
       }

       void NFCTestModule::testLog()
       {
          FindModule<NFILogModule>()->Log(NLL_TRACE_NORMAL, NFSourceLoc{ NFLOG_FILE_BASENAME(__FILE__), __LINE__, NF_MACRO_FUNCTION }, NF_LOG_SYSTEMLOG, 0, "hello world {}", "logmodule");
       }
  编译好后执行，参数为--Server=TestServer --ID=1.1.1.1 --Config=../../Config --Plugin=../../TcpPlugin --start, 执行结果:
![6}JL5@7E{U4%T3X)`MUB9NV](https://user-images.githubusercontent.com/5827943/176366410-215714f0-9093-42cd-a809-9f6397700d75.png)
  但是这样使用不怎么方便，所以使用类NFLogMgr对`FindModule<NFILogModule>()`做了封装，又使用宏NFLogTrace,NFLogDebug...等进行了封装，实际使用的时候可以在任何地方使用，使用方法：

       void NFCTestModule::testLog()
       {
           NFLogTrace(NF_LOG_SYSTEMLOG, 0, "hello world {}", "logmodule");
       }
  其中NFLogTrace是日志出书级别，日志系统输出级别，共分为5个大的级别：NFLogTrace，NFLogDebug, NFLogInfo, NFLogError,NFLogFatal
  NF_LOG_SYSTEMLOG是日志的输出的小等级：

![H(P_{4FAMHHRI{F0_FK_QL4](https://user-images.githubusercontent.com/5827943/176368853-72d14991-39bd-4183-9c89-8bea682b9c45.png)

          
  根据plugin来区分的小的级别, 日志的配置在LogConfig.lua里，可以在里面修改输出日志的行为.

![61VB$3 V H1QJMTVCHW}6Y4](https://user-images.githubusercontent.com/5827943/176369519-5f85086a-9c46-4794-872f-0e7a0a0df158.png)

![SV`VMFRKIS6~_1OO0TE4DIT](https://user-images.githubusercontent.com/5827943/176369677-d74e0796-8f6d-473e-b33d-1746fdfb881f.png)

你可以单独修改每个引擎plugin的日志输出，可以通过guid=？,来只打印一个玩家或一群玩家的日志