Welcome to the moac-faucet wiki!
# Linux服务器配置墨客水龙头说明
## 1 vnode节点启动
Root登录后，先安装moac的vnode节点，并与测试网同步，之后输入以下命令启动moac，以下命令代表启动测试网及rpcapi

`````Cd vnode/nuwa1.0.2`````

`````Nohup ./moac --testnet --rpc --rpcaddr "0.0.0.0" --rpcapi="db,mc,net,chain3,personal,debug" &`````

之后启动moac attach
`./moac attach $HOME/.moac/testnet/moac.ipc`
### 第一次需要创建一个账号，之后就不用了
在attach terminal输入

`> personal.newAccount("123456")`

`"0x352ca150adb52840b2023918aff58f2ff2d7ce47"`

如果账号创建好了，直接启动挖矿程序即可

`> miner.start(1)`
## 2 moac-faucet水龙头启动
先安装moac-faucet
输入

`[root@iZj6ceitqsarn67wx7rprfZ ~]# mkdir moac-faucet`
`[root@iZj6ceitqsarn67wx7rprfZ ~]# cd moac-faucet/`
`[root@iZj6ceitqsarn67wx7rprfZ moac-faucet]# npm install moac-faucet `

Npm推荐用最新版本v10,太老的版本升级一下
安装好了以后，

`[root@iZj6ceitqsarn67wx7rprfZ moac-faucet]# cd node_modules/moac-faucet`

根据当前环境配置config.json,通常修改vnodeDatadir(vnode节点的挖矿存储目录)和fromAddress(上面生成的地址)即可，maxSend为每次发送的墨客上限，PORT为网站对外的服务器端口

*  `{`
*    `"vnodeDatadir": "/home/ubuntu/.moac/testnet/",`
*    `"vnodeRpcAddr": "http://localhost:8545",`
*    `"testnetExplorerUrl": "http://testnet.moac.io:3000/tx/",`
*   `"PORT": 3000,`
*   `"fromAddress": "0x49a19e74f4716eee92464ad4603f325c26140a5b",`
* `"password": "123456",`
*  `"maxSend": 10`
* `}`

之后执行以下命令即可，日志在running.log文件里面

`nohup node app.js >> running.log 2>&1 &`

之后打开http://localhost:3000或对应的地址查看是否成功
