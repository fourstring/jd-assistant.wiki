本程序支持Telegram通知功能，可在下单成功后通过Telegram发起通知，以便尽快付款

使用方法：

1. 到https://my.telegram.org 申请一个app，得到`app_id`与`app_hash`
2. 向@BotFather 请求创建一个新Bot，得到`bot_token`
3. 在config.ini中，将[notification].enabled改为True，配置[pyrogram]下的三项设置，非路由器翻墙用户配置[proxy]设置
4. 新建一个群组，将刚刚建立的Bot拉入群中
5. 先启动程序，在群组中发送/jd命令得到本群id
6. 在config.ini中，设置[notification].target_chat为上面得到的群id，并重启程序