Welcome to the wallet_wiki wiki!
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
