## NFCTimerModule定时器模块
   NFCTimerModule封装了一个时间轴定时器，精度为毫秒级别。为了方便使用，使用 NFTimerMgr对NFCTimerModule进行了简单封装，使用NFTimerObj又对NFTimerMgr进行了简单封装。
   如果你要使用定时器，只需要继承NFTimerObj即可， 然后定义定时器的ID，用来区分这个类里不同的定时器， 实现OnTimer函数，OnTimer函数用来处理定时器定时调用：

![4)E7S@7VLUVVKV7}3BWOAWD](https://user-images.githubusercontent.com/5827943/176578005-801ad2c3-2744-438e-ae36-940dfec48c10.png)

![IQAK5C5HV965`C_ZVZOK X5](https://user-images.githubusercontent.com/5827943/176578039-1af08ba5-de0d-441e-8b3d-2040b888f316.png)

* 首先继承NFTimerObj，如：
  
![6K$K{TU%0IFP)IDXQQ``}`U](https://user-images.githubusercontent.com/5827943/176578537-7c7f4e12-10aa-47bc-8f52-dc2984811470.png)

* 一个就是定一个定时器的ID，这个只需要在继承NFTimerObj的类内部唯一即可，你可以用宏，可以使用enum， 比如：

        #define TEST_MODULE_TEST_1 1

* 实现OnTimer函数:

        void NFCTestModule::OnTimer(uint32_t nTimerID)
        {
        }

* 使用定时器SetTimer, 如:第一个参数为定时器ID=TEST_MODULE_TEST_1 ， 第二个函数间隔时间，但是毫秒，1000也就是1秒，第三个参数为执行此时，5就是执行五次，每次间隔1秒。

        bool NFCTestModule::Init()
        {
            SetTimer(TEST_MODULE_TEST_1, 1000, 5);
            return true;
        }

       void NFCTestModule::OnTimer(uint32_t nTimerID)
       {
          static int countTime = 0;
          if (nTimerID == TEST_MODULE_TEST_1)
          {
               countTime++;
               NFLogInfo(NF_LOG_SYSTEMLOG, 0, "the timer count {}", countTime);
           }
       }
  编译执行结果:

![$IDAT{}BJC%N(%6 DLZNOEG](https://user-images.githubusercontent.com/5827943/176579558-12629fee-f2b2-4c34-a2f8-410cb095edd0.png)
  你会发现，每一次执行的间隔时间并不是1000毫秒，而是查几毫米，由于服务器采用的是33毫秒固定频率，所以定时器会有一个33毫秒的误差。