# SONOFF 
## 1,MQTT  
在Linux上安装MQTT broker [参考](https://www.wingsquare.com/blog/setting-up-mqtt-mosquitto-broker-in-ubuntu-linux/)  
<pre>sudo service mosquitto status
<font color="#8AE234"><b>●</b></font> mosquitto.service - LSB: mosquitto MQTT v3.1 message broker
   Loaded: loaded (/etc/init.d/mosquitto; generated)
   Active: <font color="#8AE234"><b>active (running)</b></font> since Mon 2019-05-06 14:40:03 CST; 1min 1s ago
     Docs: man:systemd-sysv-generator(8)
    Tasks: 1 (limit: 4915)
   CGroup: /system.slice/mosquitto.service
           └─26379 /usr/sbin/mosquitto -c /etc/mosquitto/mosquitto.conf

May 06 14:40:03 cat_cat systemd[1]: Starting LSB: mosquitto MQTT v3.1 message broker...
May 06 14:40:03 cat_cat mosquitto[26371]:  * Starting network daemon: mosquitto
May 06 14:40:03 cat_cat mosquitto[26371]:    ...done.
May 06 14:40:03 cat_cat systemd[1]: Started LSB: mosquitto MQTT v3.1 message broker.
</pre>
  
测试：  
发送消息：  
`mosquitto_pub -h 127.0.0.1 -t home-assistant/switch/1/on -m "Switch is ON"`   
或者在GUI发送消息：  
![](https://github.com/HelloMorningStar/add_pic/blob/master/Screenshot%20from%202019-05-06%2022-29-12.png)  
![](https://github.com/HelloMorningStar/add_pic/blob/master/Screenshot%20from%202019-05-06%2022-40-00.png)  
  
接收消息：  
`mosquitto_sub -h 127.0.0.1 -v -t "home-assistant/#"`      
<pre>home-assistant/switch/1/on Switch is ON
home-assistant/switch/1/on test
home-assistant/switch/1/on gui test
home-assistant/switch/1/on hello mosquitto
</pre>   

启用自动发现，参考[MQTT自动发现](https://github.com/arendst/Sonoff-Tasmota/wiki/Home-Assistant) 
On each Tasmota device which should be automatically discovered by Hass, enter the following commands in the web console:
`SetOption19 1` - Enables MQTT discovery\  
进入设备控制台输入以上命令： http://192.168.2.173/cs?  
更多命令参考：https://github.com/arendst/Sonoff-Tasmota/wiki/Commands  
开关上电状态可以设置为`PowerOnState 1`这样就可以与物理开关状态一致（但是，物理开关关闭后sonoff在homeassistant就显示为不可用了），否则需要考虑增加射频开关（怎样增加射频开关？）
  
### 总结：
1) 刷tasmota firmware；  
2) 配置wifi，配置MQTT host ip，开关的名字Topic别忘记取；  
3) 控制台启用自动发现`SetOption19 1`，物理开关状态设置 `PowerOnState 1`   

### 添加温度和湿度传感器  
![](https://github.com/HelloMorningStar/add_pic/blob/master/Screenshot%20from%202019-05-20%2019-06-53.png)     
![](https://github.com/HelloMorningStar/add_pic/blob/master/68747470733a2f2f63646e2e696e73747275637461626c65732e636f6d2f4638512f305538392f4a315745514b374a2f463851305538394a315745514b374a2e4d454449554d2e6a7067.jpeg)  
AM2301 + out -分别对应连接Sonoff 3.3V GPIO14 GND  
Tasmota配置如下图  
![](https://github.com/HelloMorningStar/add_pic/blob/master/Screenshot%20from%202019-05-20%2019-17-58.png)  
  
### 添加人体传感器  

  
## 2,IFTTT  
Sonoff用IFTTT不好玩，反应比较慢。