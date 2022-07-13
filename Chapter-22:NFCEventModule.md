## NFCEventModule事件模块
 NFCEventModule事件模块，用来处理模块与模块直接的低耦合问题。
* 订阅事件:

        @brief 订阅事件
        @param nEventID	事件ID
        @param nSrcID		事件源ID，一般都是玩家，生物唯一id
        @param bySrcType	事件源类型，玩家类型，怪物类型之类的
        @param desc		事件描述，用于打印，获取信息，查看BUG之类的
        @return			订阅事件是否成功

        virtual bool Subscribe(NFEventObj* pSink, uint32_t nEventID, uint64_t nSrcID, uint32_t bySrcType, const std::string& desc) override;

* 发送事件：

         @brief 发送事件,并执行收到事件的对象的对应函数
         @param nEventID		事件ID
         @param nSrcID			事件源ID，一般都是玩家，生物唯一id
         @param bySrcType		事件源类型，玩家类型，怪物类型之类的
         @param pEventContext	事件传输的数据
         @return				执行是否成功

        virtual void FireExecute(uint32_t nEventID, uint64_t nSrcID, uint32_t bySrcType, const google::protobuf::Message& message) override;