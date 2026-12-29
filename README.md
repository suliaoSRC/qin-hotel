# 秦朝酒店 · 请转旧址

广州黄埔，深夜十一点四十七分。酒店展柜里一部拆了线的电话响了。

[两个人开始游戏](https://suliaosrc.github.io/qin-hotel/)

一人点「建立房间」并把「邀请搭档」里的链接发给对方。请各自保留自己的页面，分选两个身份，同时准备。建议用手机浏览器，面对面或另开语音，两个人各看自己的屏幕。按约 30 分钟的首玩节奏设计，无倒计时。游戏内有三级提示，通关攻略未放在本站。

## 关于取材

故事人物、楼层、街铺布置与异象纯属虚构，游戏可远程完成，无须实地探访。现实中[南岗街曾在秦朝酒店组织记忆展](https://huacheng.gz-cmc.com/pages/2022/04/27/439e809d2de1493ebd5f719e9c26d465.html)。[融德里](https://www.hp.gov.cn/xwzx/zwyw/tpyw/content/post_8396994.html)位于广州黄埔沙步。美术中的建筑、雨夜和室内皆为艺术演绎。

## 连接和存档

这是一款 GitHub Pages 静态双人游戏。独立的两张房卡共享随机房间密钥，邀请信息在网址片段内。游戏用 Web Crypto 加密状态并经公共 MQTT 测试中继传送。房卡持有人能查看并更改该局，请仅发给搭档。中继可以看到网络地址与通信元数据。游戏不需登录，不采集语音，音效均从本站播放。

进度自动保存在浏览器，回到首页可继续上一局。重新打开同一张房卡也可续玩。两边都清空浏览器数据后无法恢复。如有一方换机，请让保留进度的搭档在线并重发邀请。若网络暂时中断，请保留页面并切回前台。部分网络可能屏蔽 WebSocket，请尝试其他网络。

本版本面向两人小范围试玩，使用 [Mosquitto](https://test.mosquitto.org/)、[EMQX](https://www.emqx.com/zh/mqtt/public-mqtt5-broker) 和 [IoT Bhai](https://iotbhai.io/free-public-mqtt-broker/) 的公共测试中继，不保证可用性。长期运营应替换为自有中继。

## 制作

原创互动故事与美术。插画由 OpenAI 图像生成工具制作，环境音效使用 OpenAI Sound 制作。标题使用马善政、朱雀仿宋的字形子集，授权随字库附上。二维码使用 Kazuhiko Arase 的 QR Code Generator，授权见 THIRD_PARTY.txt。
