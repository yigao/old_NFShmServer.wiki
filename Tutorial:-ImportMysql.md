#### 导入数据库，
* 请把Install/Sql下得文件移动到有数据库的服务器机子上:

![QR1R)TKG}0S~)ZYM{`Q~IFY](https://user-images.githubusercontent.com/5827943/175258383-a8edfb5d-1dfa-4010-8a39-6430e0b66a9a.png)

* 并修改rebuild_db.sh, 修改数据库账号，密码: 

![TEQJ)3I~Y)DJ}MPB}RHTSQ](https://user-images.githubusercontent.com/5827943/175254538-fe471f8f-bfaf-4473-993a-066a42f0a9c3.png)

* 然后执行rebuild_db.sh

* 修改StoreServer的配置文件Install/TcpPlugin(BusPlugin,TcpPlugin_Zookpeer,BusPlugin_Zookpeer)/StoreServer.lua的数据库配置:

![DVRX5144(I{I}A}3UUQ~FNS](https://user-images.githubusercontent.com/5827943/175257951-efc329aa-2e75-423e-84c2-26c3a4a903b3.png)
