# 共享内存的初始化
![Y{_49)4$7@WH7)T@K_)GPUA](https://user-images.githubusercontent.com/5827943/175778477-441a844b-6706-4479-83b0-fdf457636b1a.png)

## 首先调用InitShmObjectRegister, 遍历所有的NFIPlugin类，调用InitShmObjectRegister, NFIPlugin又将遍历其下面的NFIModule，调用NFIModule的InitShmObjectRegister,
   这个函数主要用来注册共享内存里的类，以及类对应实例数量，最终实现计算好共享内存需要多大的内存空间，每一类需要多大的内存空间。一般使用依据服务器配置里的mMaxOnlinePlayerNum最大玩家数变量来分配，例如下图:

![EPW4LYL}P%NRIRLY5EQ4O45](https://user-images.githubusercontent.com/5827943/175798456-86b895c5-97b6-4423-9f7b-1e9c69159267.png)
这是世界服分配所需的共享内存

* REGISTER_SHM_OBJ_WITH_HASH(NFWorldPlayer, EOT_WORLD_PLAYER_ID, maxOnlinePlayerNum); 表示给共享内存类NFWorldPlayer在位置索引EOT_WORLD_PLAYER_ID, 分配 
  maxOnlinePlayerNum个数目的共享内存实例。EOT_WORLD_PLAYER_ID类索引ID
* REGISTER_SHM_OBJ(NFWorldPlayerMgr, EOT_WORLD_PLAYER_MGR_ID, 1) 表示给NFWorldPlayerMgr分配一个共享内存实例, 这个类只需要一个，他是用来实现对NFWorldPlayer管理的封装。

## AllocShm() 分配共享内存, 通过linux/win上创建共享内存的函数，创建一块计算好大小的共享内存，保留头部指针, 主要实现在函数CreateShareMem中，具体详细请看:
   https://github.com/yigao/NFShmServer/wiki/Chapter-11:CreateShareMem
##  