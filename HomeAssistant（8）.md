# 如何控制空调？  
## 实验材料  
### 小米红外万能遥控器，米家互联网空调  
提到米家互联网空调，吐槽：homeassistant居然没有控制组件，小米红外外能遥控也没有该设备的库，只好用学习功能，郁闷！  
空调采用[MQTT HAV](https://www.home-assistant.io/components/climate.mqtt/)和小米[IR remote](https://www.home-assistant.io/components/remote.xiaomi_miio/)进行控制:  
### 1，研究小米ir remote  
1）用input_boolean制作一个布尔开关  
<pre>input_boolean:
  airconditioner1:
    name: AC1
    initial: off
</pre>  
2) 用remote学习和制作红外控制码  
<pre>remote:
  - platform: xiaomi_miio
    name: &quot;主卧遥控器&quot;
    host: 192.168.x.xx
    token: 1xxxa9c3ea7xx23dbeexxxxxfc79xxx3
    slot: 1
    timeout: 30
    hidden: false
    commands:
      activate_power_on_dehumidification:
        command:
          - raw:Z6XzAO8BAABRAgAAIAYAABEQAADnIAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA$
      activate_power_off_dehumidification:
        command:
          - raw:Z6XzANQBAAD+AQAAQQIAABYGAAA/BgAAMhAAAMogAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA$


</pre>  

    
### 2，研究MQTT HAV  
  

