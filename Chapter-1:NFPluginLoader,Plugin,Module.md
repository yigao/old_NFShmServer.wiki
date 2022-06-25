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
## NFCPluginManager::GetSingletonPtr()->Begin() 负责服务器的启动
### 
## NFCPluginManager::GetSingletonPtr()->Execute() 服务器将死循环执行该函数， 负责服务器的主逻辑
## NFCPluginManager::GetSingletonPtr()->End() 负责服务器的正常退出