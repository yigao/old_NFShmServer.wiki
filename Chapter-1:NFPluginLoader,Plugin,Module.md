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
## 函数ProcessParameter(argc, argv)：用来分析命令行传过来的参数，具体请看：
