# Welcome to the wallet_wiki wiki!

## Swagger API
<pre>
http://ip:port/swagger-ui.html#/
</pre>

### 1.获得token： /admin
参数：
<pre>
{
  "imageCode": "",
  "password": "admin",
  "username": "admin"
}
</pre>
获得token，token定时刷新（default:15 minutes）,用于其他接口的验证。

### 2.刷新Token： /admin/refresh (可选)
使用**获得token**接口中的refreshToken来刷新token。其中，refreshToken也会定时刷新（default 2 weeks）。

### 3.批量获取地址：/token/{type}/account/{number}
参数：
* Authorization: Token
* type: 币种（i.e. ETH）
* number: 数量

### 4.提现：/token/{type}/transaction
参数：
<pre>
{
  "to": "0x3aA1b05Cb42f0b63d23570E1Aa574e4008A7f1ac",
  "transactionId": "order-9527",
  "value": 0
}
</pre>

## Websocket
### host: 服务器地址
### tokenType: 币种类型，如ETH,BTC， 不区分大小写

* 监听币种消息
  ws://{host}/websocket/{tokenType}
* 监听钱包消息（钱包数据暂未区分币种）
  ws://{host}/websocket/wallet

websocket连接后发送令牌后才能获取信息， 连接后需要发送间隔小于1分钟的消息作为心跳连接， 内容自定， 越小越好
收到消息后需要发送回执用以停止消息的继续推送， 格式如下
* ` {"id":交易id（非transactionId， 直接取id字段即可）, "depth":确认数} `

对于不属于自己的消息也需要发送回执， 如果发送过来的确认数小于已有数据的确认数，则应以确认数高的为准
## 消息内容格式如下：
{"type":"token/message/heart", "content":"字符串或json字符串"} 例如
* `{"type":"heart", "content":"some heart message"}`
* `{"type":"message", "content":"{\"id\":1, \"depth\":12,\"oprType\":\"withdraw\"}"} `
* 6.26新增回执字段 oprType,由于内部地址转账只靠深度和id无法区分， 因此添加该字段

令牌错误时返回信息为 "token error". 这里考虑换成和接收端格式统一， 考虑改动是否过大

## 附录：测试网络及测试币获取地址
### 以太坊&以太坊代币
* 区块链浏览器： https://rinkeby.etherscan.io/
* 测试币获取： https://faucet.rinkeby.io/

### 比特币
* 区块链浏览器： https://testnet.blockexplorer.com/
* 测试币获取： https://testnet.coinfaucet.eu/en/

### 比特现金
* 区块链浏览器： https://www.blocktrail.com/tBCC
* 测试币获取： https://testnet.manu.backend.hamburg/bitcoin-cash-faucet

### 恒星币
* 区块链浏览器： http://testnet.stellarchain.io/
* 测试币获取： https://friendbot.stellar.org/?addr={publicKey}

### USDT
* 区块链浏览器： 暂缺
* 测试币获取： 较为麻烦
方式1： 联系开发人员
方式2： 
1. 下载钱包: http://www.omnilayer.org/download.html
2. 右键启动图标， 设置网络如"D:\Program Files\Omni Core\omnicore-qt.exe" -txindex -testnet
3. 同步区块结束后， 生成一个地址， 并在https://testnet.coinfaucet.eu/en/ 将比特币汇入到生成的地址
4. 在钱包中将比特币发送到 moneyqMan7uh8FqdCA2BV5yZ8qVrc9ikLP, 等待确认后该账户即可收到测试usdt
5. 参考 https://github.com/OmniLayer/omnicore/issues/529