## 1, floorplan  
纪念一下当前的界面  
![](https://github.com/HelloMorningStar/add_pic/blob/master/Screenshot%20from%202019-04-16%2021-22-26.png)  
  
准备花点时间改变一下，画出房型图    

## 2, 吸尘器充电检测以及定时关闭电源保护电池  
Whirlpool WVC-L1496Y说明书要求充电4小时拔下充电器，我考虑利用智能插座根据功率的变化自动定时切断电源。  
利用automation  
(trigger)    if socket get power is not zero, will trigger for 4 hours   
(condition)  ?:   
(action)     Turn off the socket after 4 hours       
  
<pre><font color="#06989A">#xiaomi_socket get power</font>
  - alias: xiaomi_socket_get_power
    initial_state: true
    trigger:
      platform: numeric_state
      entity_id: switch.plug_158d000153de1f
<font color="#06989A">      # Optional</font>
      value_template: &apos;{{ state.attributes.load_power }}&apos;
<font color="#06989A">      # At least one of the following required</font>
      above: 10
<font color="#06989A">#      below: 25</font>
      for:
<font color="#06989A">#        seconds: 5</font>
        hours: 4
    condition:
    action:
      service: homeassistant.turn_off
      entity_id:
        - switch.plug_158d000153de1f
</pre>  

以上实现充电4小时自动关闭电源，但是没有实现插上充电器自动开启电源（好像关闭socket后可以检测的参数不够）  
attributes中只有这些参数返回，如果自动关闭电源后in_use和load_power就为0了，也就是说插上充电器时没有可以检测的参数返回？  
in_use: 1  
load_power: 13.96  
power_consumed: 1019928  
battery_level: 100   
friendly_name: 充电插座  
icon: mdi:power-socket  
充满后状态值的变化，说明吸尘器自己的充电管理可以断电，无需用插头开关控制（说明书的描述并不妥当）  
in_use: 0  
load_power: 0  
power_consumed: 1019959  
battery_level: 100  
friendly_name: 充电插座  
icon: mdi:power-socket    
本次充电用了0.031KW/h  
以上白忙活了，那么就联动一下网关灯改变颜色表示充满电了吧（目前我还不会设置网关灯的颜色，这里暂时用开关代替）  
<pre>  - alias: xiaomi_socket_in_use
    initial_state: true
    hide_entity: true
    trigger:
      platform: numeric_state
      entity_id: switch.plug_158d000153de1f
      value_template: &apos;{{ state.attributes.in_use }}&apos;
      above: 0
    condition:
    action:
      service: homeassistant.turn_on
      entity_id: light.gateway_light_286c0788b4c4  #网关灯

  - alias: xiaomi_socket_not_in_use
    initial_state: true
    hide_entity: true
    trigger:
      platform: numeric_state
      entity_id: switch.plug_158d000153de1f
      value_template: &apos;{{ state.attributes.in_use }}&apos;
      below: 1
    condition:
    action:
      service: homeassistant.turn_off
      entity_id: light.gateway_light_286c0788b4c4  #网关灯
</pre>  
  
后续判断改为load_power比in_use好一些，吸尘器充满电后，对后续的涓流充电（功率在3W以下，这里阀值设为5）我并不关心。  
改进后：  
<pre><font color="#06989A">#xiaomi_socket in_use</font>
  - alias: xiaomi_socket_in_use
    initial_state: true
    hide_entity: true
    trigger:
      platform: numeric_state
      entity_id: switch.plug_158d000153de1f
<font color="#06989A">#      value_template: &apos;{{ state.attributes.in_use }}&apos;</font>
      value_template: &apos;{{ state.attributes.load_power }}&apos;
<font color="#06989A">#      above: 0    </font>
      above: 5
    condition:
    action:
      service: homeassistant.turn_on
      data_template:
        entity_id: light.gateway_light_286c0788b4c4  #网关灯
        brightness: 25
<font color="#06989A">#        color_name: red</font>
        rgb_color: [255,0,255]
  - alias: xiaomi_socket_not_in_use
    initial_state: true
    hide_entity: true
    trigger:
      platform: numeric_state
      entity_id: switch.plug_158d000153de1f
<font color="#06989A">#      value_template: &apos;{{ state.attributes.in_use }}&apos;</font>
      value_template: &apos;{{ state.attributes.load_power }}&apos;
<font color="#06989A">#      below: 1    </font>
      below: 5
    condition:
    action:
      service: homeassistant.turn_on
      data_template:
        entity_id: light.gateway_light_286c0788b4c4  #网关灯
        brightness: 25
        color_name: green

</pre>
