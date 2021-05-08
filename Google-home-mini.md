nest mini相对于Google home mini结构上最大的进步就是极易拆解，只要一把螺丝刀即可完全拆开。

nest mini系统重置的方法：关闭麦克风，轻轻长按顶部，过一会以后nest mini灯会依次亮起橙色四个小点，语音会提示即将重置，继续轻轻长按顶部，系统就开始重置。

重置完成，nest mini系统完全重新启动以后，会有语音提示。用pc的wifi搜寻一个有后缀随机数字编码的wifi热点，接入即可。

如果是苹果电脑直接打开terminal ssh登陆这个热点，输入：

ssh root@nest_mini_ip_addr

但是这个连接只能维持5分钟左右，需要用命令行把nest mini接入无线路由器建立稳定连接后继续研究。

如何建立稳定的连接呢？

`# wpa_cli remove_network all`

`Using interface 'mlan0'`

`OK`

`# wpa_cli add_network`

`Using interface 'mlan0'`

`0`

`# wpa_cli set_network 0 ssid '"Xiaomi_wifi"'`

`Using interface 'mlan0'`

`OK`

`# wpa_cli set_network 0 key_mgmt WPA-PSK`

`Using interface 'mlan0'`

`OK`

`# wpa_cli set_network 0 psk '"your_wifi_password"'`

`Using interface 'mlan0'`

`OK`

`# wpa_cli enable_network 0`

`Using interface 'mlan0'`

`OK`

`# wpa_cli save_config`

`Using interface 'mlan0'`

`OK`

`# wpa_cli quit`

`Using interface 'mlan0'`

`#`

以上设置就把nest mini接入到了家里的wifi，之后就可以ssh稳定链接nest mini慢慢研究它！虽然不能访问Google但可以在家里局域网内配置为蓝牙小音箱使用了。

当然在国内我还是更偏爱苹果的HomePod，毕竟可以连接到苹果的服务器。如果居住在国外，感觉云端的服务苹果就比Google差一些了，Google可以支持中英文分别使用，苹果Siri一次只能选择一种语言设置，还有价格差异巨大，最终有可能会考虑两种设备都使用。