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
## 2,IFTTT