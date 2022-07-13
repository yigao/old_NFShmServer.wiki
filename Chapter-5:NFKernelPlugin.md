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
编译好后执行，参数为--Server=TestServer --ID=1.1.1.1 --Config=../../Config --Plugin=../../TcpPlugin --start
* [**NFCLogModule模块: 日志系统**](https://github.com/yigao/NFShmServer/wiki/Chapter-20:NFCLogModule)
* [**NFCConfigModule模块: 加载配置系统**](https://github.com/yigao/NFShmServer/wiki/Chapter-21:NFCConfigModule)
* [**NFCTimerModule模块: 定时器系统**](https://github.com/yigao/NFShmServer/wiki/Chapter-22:NFCTimerModule)
* [**NFCEventModule模块: 事件系统**](https://github.com/yigao/NFShmServer/wiki/Chapter-23:NFCEventModule)
