# 共享内存的初始化
![Y{_49)4$7@WH7)T@K_)GPUA](https://user-images.githubusercontent.com/5827943/175778477-441a844b-6706-4479-83b0-fdf457636b1a.png)

## 首先调用InitShmObjectRegister, 遍历所有的NFIPlugin类，调用InitShmObjectRegister, NFIPlugin又将遍历其下面的NFIModule，调用NFIModule的InitShmObjectRegister,
   这个函数主要用来注册共享内存里的类，以及类对应实例数量，最终实现计算好共享内存需要多大的内存空间，每一类需要多大的内存空间。一般使用依据服务器配置里的mMaxOnlinePlayerNum最大玩家数变量来分配，例如下图:

![EPW4LYL}P%NRIRLY5EQ4O45](https://user-images.githubusercontent.com/5827943/175798456-86b895c5-97b6-4423-9f7b-1e9c69159267.png)
   通过REGISTER_SHM_OBJ_WITH_HASH等宏，来实现共享内存类的注册，使用类NFShmObjSegSwapCounter来记录服务器共享内存里的每一个类的信息，类实例大小，类实例数目，这个类需要的共享内存大小，类名字等等， m_nObjSegSwapCounter是NFShmObjSegSwapCounter类的vector数组，记录所有共享内存类的信息，并用数组索引作为类的唯一识别ID。
这是世界服分配所需的共享内存

* REGISTER_SHM_OBJ_WITH_HASH(NFWorldPlayer, EOT_WORLD_PLAYER_ID, maxOnlinePlayerNum); 表示给共享内存类NFWorldPlayer在位置索引EOT_WORLD_PLAYER_ID分配 
  maxOnlinePlayerNum个数目的共享内存实例。EOT_WORLD_PLAYER_ID类索引ID
* REGISTER_SHM_OBJ(NFWorldPlayerMgr, EOT_WORLD_PLAYER_MGR_ID, 1) 表示给NFWorldPlayerMgr分配一个共享内存实例, 这个类只需要一个，他是用来实现对NFWorldPlayer管理的封装。

## AllocShm() 分配共享内存, 通过linux/win上创建共享内存的函数，创建一块计算好大小的共享内存，保留头部指针, 主要实现在函数CreateShareMem中，具体详细请看:
   https://github.com/yigao/NFShmServer/wiki/Chapter-11:CreateShareMem
## InitializeAllObj() 初始化共享内存对象：
   	for (int i = 0; i < (int)m_nObjSegSwapCounter.size(); i++)
	{
        m_nObjSegSwapCounter[i].m_iObjType = i;
        m_nObjSegSwapCounter[i].m_pidRuntimeClass.m_iSelfType = i;
		if (m_nObjSegSwapCounter[i].m_nObjSize > 0 && m_nObjSegSwapCounter[i].m_iItemCount > 0)
		{
			NFShmObjSeg *pObjSeg = new NFShmObjSeg();
			NFShmObjSegSwapCounter *pObjSegSwapCounter = &m_nObjSegSwapCounter[i];
			pObjSegSwapCounter->SetObjSeg(pObjSeg);
			iRet = pObjSeg->SetAndInitObj(pObjSegSwapCounter->m_nObjSize,
				pObjSegSwapCounter->m_iItemCount,
				pObjSegSwapCounter->m_pFn, pObjSegSwapCounter->m_pidRuntimeClass.m_iUseHash,
                pObjSegSwapCounter->m_pidRuntimeClass.m_iExternalDataSize,
                pObjSegSwapCounter->m_pidRuntimeClass.m_iExternalItemCount);

			if (iRet)
			{
				NFLogInfo(NF_LOG_SYSTEMLOG, 0, "NFShmObjSeg::InitAllObj failed!");
				return iRet;
			}
			else
			{
				size_t sObjSegSize = pObjSegSwapCounter->m_nObjSize*pObjSegSwapCounter->m_iItemCount;
				if (pObjSegSwapCounter->m_pidRuntimeClass.m_iUseHash)
                {
                    sObjSegSize += NFShmObjSeg::GetHashSize(pObjSegSwapCounter->m_iItemCount);
                }
                sObjSegSize += pObjSegSwapCounter->m_pidRuntimeClass.m_iExternalDataSize;

				NFLogInfo(NF_LOG_SYSTEMLOG, 0, "{} count {}   --- ObjStart:{}, size:{}({}MB), IdxStart:{}", pObjSegSwapCounter->m_szClassName, pObjSegSwapCounter->m_iItemCount,
					(void*)pObjSeg->m_pObjs, sObjSegSize, (float)sObjSegSize / 1024.0 / 1024.0, (void*)pObjSeg->m_pIdxs);
			}
		}
	}
   轮询数组m_nObjSegSwapCounter，给注册过的索引创建一个类NFShmObjSeg(这个类不放在共享内存里，每次重启热更，需要重新创建)实例，并用类NFShmObjSeg的函数SetAndInitObj 
   获得一块共享内存，初始化或重启恢复这块共享内存里的共享内存类数据,详情记录在:https://github.com/yigao/NFShmServer/wiki/Chapter-12:SetAndInitObj
## InitShmObjectGlobal 创建一些全局性单件的共享内存对象，当使用类似REGISTER_SHM_OBJ_WITH_HASH注册共享内存类时候，如果注册实例数量只有1个，会被当成单件类，在 
   InitShmObjectGlobal直接对类实例化一个对象出来。比较重要的单件类有NFGlobalID,NFShmTimerManager,NFTransMng,NFDBObjMgr,这些类的详细介绍见：
   
## NFCDescStoreModule::Initialize 对用来加载Excel内容的(也可以来自mysql数据库的）共享内存类进行初始化。NFCDescStoreModule类详情见:
   https://github.com/yigao/NFShmServer/wiki/Chapter-14:NFCDescStoreModule