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

如果你要使用事件系统，只需要继承NFEventObj即可， 然后定义全局的事件ID，用来区分不同的事件， 实现OnEvent函数，OnEvent函数用来处理接受到的事件：

![66(U%GSUTXZ$_5%$@18Z EF](https://user-images.githubusercontent.com/5827943/178636708-338a6dc7-cd36-4f69-93be-bfce84f988ac.png)

使用方法，一般在Awake函数里，首先订阅事件:

![O_1 OK4_9BJOEH{Q_ROC$75](https://user-images.githubusercontent.com/5827943/178638129-81e9e6cc-6598-48f4-90d5-878185af63aa.png)

事件proto_ff::NF_EVENT_SERVER_APP_FINISH_INITED定义在proto_kernel.proto里，是服务器完成初始化事件。

然后再函数OnEvent里事件处理这个事件:

![91XQ 9{P8CDRMX Q4J) E M](https://user-images.githubusercontent.com/5827943/178638532-f0ba8b1f-50ab-4e32-8ef5-c7edb42d9f85.png)

最后在需要的地方发送事件，比如这个事件实在`NFCPluginManager::ReadyExecute`里发送的，当服务器完成初始化了，就发送这个事件，在服务器别的地方你可以订阅处理这个事件，以低耦合的方式来处理服务器初始化后续的问题:

![C}0O9YG%RT)JGMEZN6}U7GE](https://user-images.githubusercontent.com/5827943/178638811-cf840e69-4c2f-4737-90c7-ae915e2162a3.png)
