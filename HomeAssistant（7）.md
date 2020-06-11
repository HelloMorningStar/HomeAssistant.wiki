# SONOFF(反复开关墙壁火线开关4次，可以复位Sonoff Tasmota)  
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
也可以参考[Sonoff按钮总结](https://bbs.hassbian.com/thread-1358-1-1.html)
  
### 总结：
1) 刷tasmota firmware；  
2) 配置wifi，配置MQTT host ip，开关的名字Topic别忘记取；  
3) 控制台启用自动发现`SetOption19 1`，物理开关状态设置 `PowerOnState 1`   
4) Use `Backlog LedPower 0; SetOption31 1` to disable LED even when Wi-Fi or MQTT is not connected  


### 添加温度和湿度传感器   
[DHT22](https://tasmota.github.io/docs/AM2301/)   
*确认配置和硬件连接正常情况下，遇到温湿度没有读数时，用墙壁开关断开再闭合
![](https://github.com/HelloMorningStar/add_pic/blob/master/Screenshot%20from%202019-05-20%2019-06-53.png)     
![](https://github.com/HelloMorningStar/add_pic/blob/master/68747470733a2f2f63646e2e696e73747275637461626c65732e636f6d2f4638512f305538392f4a315745514b374a2f463851305538394a315745514b374a2e4d454449554d2e6a7067.jpeg)  
AM2301 + out -分别对应连接Sonoff 3.3V GPIO14 GND  
Tasmota配置如下图  
![](https://github.com/HelloMorningStar/add_pic/blob/master/Screenshot%20from%202019-05-20%2019-17-58.png)  
![](https://github.com/HelloMorningStar/add_pic/blob/master/Screen%20Shot%202019-11-27%20at%2010.00.22%20AM.png)  
### 添加人体传感器  
硬件连接如图，其中电源和GND分别连接Sonoff电影输出和GND，HC-SR501中间的out连接Sonoff GPIO14，JUMPER选择重复触发  
执行“SwitchMode2 1”  
# 注：如果放置在厨房，误触发可能电磁炉总电源未关闭导致（尤其在天黑以后比较明显，夜间如果不关闭电磁炉总电源容易误触发）
![](https://github.com/HelloMorningStar/add_pic/blob/master/DC733388-EBCF-40DD-B1EA-D682E36758CC.jpg)
![](https://github.com/HelloMorningStar/add_pic/blob/master/1148745220_motion-sensor-hookup.jpg)    
![](https://github.com/HelloMorningStar/add_pic/blob/master/Screenshot%20from%202019-05-25%2023-58-04.png)  
1.感应模块通电后有一分钟左右的初始化时间，在此期间模块会间隔地输出0-3 次，一分钟后进入待机状态。  
2.应尽量避免灯光等干扰源近距离直射模块表面的透镜，以免引进干扰信号产生误动作；使用环境尽量避免流动的风，风也会对感应器造成干扰。  
3.感应模块采用双元探头，探头的窗口为长方形，双元（A元B元）位于较长方向的两端，当人体从左到右或从右到左走过时,红外光谱到达双元的时间、距离有差值，差值越大，感应越灵敏，当人体从正面走向探头或从上到下或从下到上方向走过时，双元检测不到红外光谱距离的变化，无差值，因此感应不灵敏或不工作；所以安装感应器时应使探头双元的方向与人体活动最多的方向尽量相平行，保证人体经过时先后被探头双元所感应。为了增加感应角度范围，本模块采用圆形透镜，也使得探头四面都感应，但左右两侧仍然比上下两个方向感应范围大、灵敏度强，安装时仍须尽量按以上要求。  
Sonoff配置
![](https://github.com/HelloMorningStar/add_pic/blob/master/Screenshot%20from%202019-05-22%2023-31-09.png)  
出现两个开关，其中一个作为开关正常使用，另外一个作为人体传感器ON/OFF状态显示
![](https://github.com/HelloMorningStar/add_pic/blob/master/Screenshot%20from%202019-05-22%2023-31-41.png)  
configurational.yaml配置如下：  
<pre>binary_sensor:
  - platform: mqtt
    name: &quot;PIR&quot;
    qos: 1
    state_topic: &quot;sonoff_MasterRoom_Lamp2/stat/POWER2&quot;
    payload_on: &quot;ON&quot;
    payload_off: &quot;OFF&quot;
    device_class: motion
</pre>  
<pre>  - alias: turn on the lamp when human body sensor detect somebody in kitchen #
    initial_state: true
    hide_entity: true
    trigger:
      - platform: state
        entity_id: binary_sensor.pir
        to: &apos;on&apos;
<font color="#06989A">#    condition:</font>
<font color="#06989A">#      condition: or</font>
<font color="#06989A">#      conditions:</font>
<font color="#06989A">#      - condition: state</font>
<font color="#06989A">#        entity_id: script.timer_off1</font>
<font color="#06989A">#        state: &apos;on&apos;</font>
    action:
      - service: homeassistant.turn_on
        entity_id: script.timed_switch1
</pre>
scripts.yaml配置如下：  
<pre><font color="#06989A">#PIR </font>
timed_switch1:
  sequence:
<font color="#06989A">    # Cancel ev. old timers</font>
    - service: script.turn_off
      entity_id: script.timer_off1
<font color="#06989A">    # Set new timer</font>
    - service: script.turn_on
      entity_id: script.timer_off1
<font color="#06989A">#    - condition: state</font>
<font color="#06989A">#      entity_id: switch.wall_switch_left_158d0002234aaf</font>
<font color="#06989A">#      state: &apos;off&apos;</font>
    - service: homeassistant.turn_on
      entity_id:
        - switch.wall_switch_left_158d0002234aaf
        - switch.chou_you_yan_ji #油烟机

timer_off1:
  sequence:
    - delay: &apos;00:00:55&apos;
    - service: homeassistant.turn_off
      entity_id:
        - switch.wall_switch_left_158d0002234aaf
        - switch.chou_you_yan_ji #油烟机

</pre>  
以上设置可以保证在人体传感器能够检测到人的情况下，不会因反复触发而开关电气，这里设置55秒内只要检测有人就会保持工作台灯和抽油烟机开启，人离开以后55秒内会关闭灯以及抽油烟机。  
关于HC-SR501[这篇文章写得很清楚了](https://www.qutaojiao.com/8569.html)   

### 我的焊接水平 —— 超级烂！！！ GPIO14被我焊没了，改用GPIO3还是可以用的，不过只能用3.3V供电了，上220V SONOFF就不能正常工作。汲取的教训，后续Sonoff的焊接还可以，没有出现以上故障。
  
## 2,IFTTT  
Sonoff用IFTTT不好玩，反应比较慢。    
    
## 修改IP     
root@ubuntu:~# vim /etc/netplan/50-cloud-init.yaml   
   
network:   
    ethernets:   
        eth0:   
            addresses:   
            - 192.168.15.72/20  
            gateway4: 192.168.12.2   
            nameservers:   
                addresses:   
                - 223.5.5.5   
                search: []   
            optional: true   
    version: 2   
执行命令 使配置生效   

root@ubuntu:~# netplan apply   
