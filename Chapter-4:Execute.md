# 服务通过死循环执行NFCPluginManager的Execute来更新所有的主逻辑,类似代码:
    while(true) {
      NFCPluginManager::GetSingletonPtr()->Execute()
    }
# NFCPluginManager的Execute函数的内容主要分两部分:

## 第一部分代码类似如下，一次调用所有plugin的Execute， 然后再Plugin的Execute函数里调用其下面的module类的Execute函数，来更新整个服务器
        for (auto it = m_nPluginInstanceMap.begin(); it != m_nPluginInstanceMap.end(); ++it)
        {
            it->second->Execute();
        }
## 第二部分代码如下，m_bFixedFrame代表是否采用固定帧频，固定帧频采用30fps，即一秒30帧，一帧大概33毫秒，如果业务消耗一帧不到33毫秒，其余时间sleep，用来节约cpu。
   如果不采用固定针，服务器每运行一次Execute，处理好这一次所有业务后，sleep一段时间m_idleSleepUs，m_idleSleepUs来自服务器配置
	//采用固定帧率
	endTime = NFTime::Tick();
	uint32_t cost = static_cast<uint32_t>(endTime > startTime ? (endTime - startTime) : 0);
	if (m_bFixedFrame)
    {
        uint32_t sleepTime = m_nFrameTime > cost ? (m_nFrameTime - cost) : 0;
        if (sleepTime > 0)
        {
            NFSLEEP(sleepTime*1000);
        }
        else
        {
            if (cost >= 40 && cost <= 200)
            {
                if (!IsLoadAllServer())
                {
                    NFLogWarning(NF_LOG_PLUGIN_MANAGER, 0, "mainthread:{} frame timeout:{}", NFCommon::tostr(std::this_thread::get_id()), cost);

                }
            }
            else if (cost > 200)
            {
                if (!IsLoadAllServer())
                {
                    NFLogError(NF_LOG_PLUGIN_MANAGER, 0, "mainthread:{} frame timeout:{}, something wrong", NFCommon::tostr(std::this_thread::get_id()), cost);
                    //PrintProfiler();
                }
            }
            else
            {
                NFSLEEP(1000);
            }
        }
    }
    else
    {
        if (cost >= 40 && cost <= 200)
        {
            if (!IsLoadAllServer())
            {
                NFLogWarning(NF_LOG_PLUGIN_MANAGER, 0, "mainthread:{} frame timeout:{}", NFCommon::tostr(std::this_thread::get_id()), cost);
            }
        }
        else if (cost > 200)
        {
            if (!IsLoadAllServer())
            {
                NFLogError(NF_LOG_PLUGIN_MANAGER, 0, "mainthread:{} frame timeout:{}, something wrong", NFCommon::tostr(std::this_thread::get_id()), cost);
                //PrintProfiler();
            }
        }
        else
        {
            if (IsLoadAllServer())
            {
                NFSLEEP(1000);
            }
            else
            {
                NFSLEEP(m_idleSleepUs);
            }
        }
    }