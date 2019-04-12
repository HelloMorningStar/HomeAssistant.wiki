嘿嘿！  
### 1，需要在sensor栏显示的内容配置举例：     
如果需要显示小米空气净化器的一些数据，例如空气质量，温度，湿度等。需要打开states，去entity找到小米空气净化器fan.kong_qi_jing_hua_qi 这个后面会用到。仔细研究以下例子，今后需要在sensor显示的内容都是这样调用的。
<pre>sensor:   

  - platform: darksky
    api_key: dccedf7c6933a6776bce175a14f75ccd
<font color="#06989A">    # 监测内容，可选</font>
    monitored_conditions:
      - summary
      - temperature
      - apparent_temperature

  - platform: template
    sensors:
      airpurifier_aqi:
        friendly_name: 客厅空气质量
        value_template: &apos;{{ states.fan.kong_qi_jing_hua_qi.attributes.aqi }}&apos;
        unit_of_measurement: &apos;idx&apos;
      airpurifier_temp:
        friendly_name: 客厅温度
        value_template: &apos;{{ states.fan.kong_qi_jing_hua_qi.attributes.temperature }}&apos;
        unit_of_measurement: &apos;C&apos;
      airpurifier_humidity:
        friendly_name: 客厅湿度
        value_template: &apos;{{ states.fan.kong_qi_jing_hua_qi.attributes.humidity }}&apos;
        unit_of_measurement: &apos;%&apos;
</pre>    
  
### 2，得加快学习进度了，自动化配置学习：      
[automation](https://www.home-assistant.io/getting-started/automation-2/)
安例子配置很简单，但是自动化马上有一个问题要学习，如何对设备进行分组？特别是像小米网关下面的设备，比如switch在configuration.yaml中没有（自动发现的设备），怎么设置分组呢？  
按照以下实例：  
<pre>group:
  living_room_lights:
    name: 客厅Lights
<font color="#06989A">#    view: yes</font>
    entities:
      - light.gateway_light_286c0788b4c4  #网关灯
      - switch.wall_switch_158d00013f83df #走廊灯
      - switch.wall_switch_158d00013f845e #水晶灯
      - switch.wall_switch_158d00013e6b4f #吊灯
      - switch.plug_158d000153de1f #鱼缸灯
  living_room_sockets:
    name: 客厅Sockets
    entities:
      - switch.yin_xiang_dian_yuan #音响电源
      - switch.shu_zhuo_dian_yuan #书桌电源
  living_room_climates:
    name: 客厅Climates
    entities:
      - fan.kong_qi_jing_hua_qi #空气净化器
  master_bedroom:
    name: 主卧Lights
    entities:
      - light.tai_deng #台灯
  north_balcony_socket:
    name: 北阳台Sockets
    entities:
      - switch.bei_yang_tai_qu_nuan_qi #北阳台取暖器
  kitchen_sockets:
    name: 厨房Sockets
    entities:
      - switch.chou_you_yan_ji #油烟机

automation:
  alias: Turn on the lights when the sun sets
  hide_entity: false
  trigger:
    platform: sun
    event: sunset
<font color="#06989A">#    offset: &quot;-01:00:00&quot;</font>
  condition:
    condition: state
    entity_id: group.all_devices
    state: &apos;home&apos;
  action:
    service: homeassistant.turn_on
    entity_id:
      - group.living_room_lights
      - group.master_bedroom
</pre>  
   
### 3，homekite加入未自动显示的entities   
这里以小米空气净化器为例子：  
通过 xiaomi_miio加入的空气净化器只有开关，其它参数的显示非常不方便，而且也不能够显示在homekit里。这里需要用到几个途径来实现：   
1）sensor  
废话不说，直接看代码：   
<pre>sensor:    
  - platform: template
    sensors:

      xiaomi_ap_aqi:
        friendly_name: 客厅空气质量
        value_template: &quot;{{ states.fan.kong_qi_jing_hua_qi.attributes.aqi }}&quot;
        unit_of_measurement: &apos;AQI&apos;

      xiaomi_ap_temp:
        friendly_name: 客厅温度
        value_template: &quot;{{ states.fan.kong_qi_jing_hua_qi.attributes.temperature }}&quot;
        unit_of_measurement: &apos;°C&apos;

      xiaomi_ap_humid:
        friendly_name: 客厅湿度
        value_template: &quot;{{ states.fan.kong_qi_jing_hua_qi.attributes.humidity }}&quot;
        unit_of_measurement: &apos;%&apos;
</pre>
 

