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
  
`#xiaomi_socket get power  `  
  `- alias: xiaomi_socket_get_power  `  
    `initial_state: true  `  
    `trigger:  `  
      `platform: numeric_state  `  
      `entity_id: switch.plug_158d000153de1f  `  
      `#Optional  `  
      `value_template: '{{ state.attributes.load_power }}'  `  
      `#At least one of the following required  `  
      `above: 0  `  
`#below: 25  `  
      `for:  `  
`#seconds: 5  `  
        `hours: 4  `  
    `condition:   `  
    `action:  `  
      `service: homeassistant.turn_off  `  
      `entity_id:   `  
        `- switch.plug_158d000153de1f  `  
  

  

